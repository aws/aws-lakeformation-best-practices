# The Allocation Query

This is the query that turns the join described in [Cost Allocation for Lake Formation](overview.md) into a priceable fact table: one row per usage date, principal, bucket, and operation class, with an operation count you join against your own rate card.

## Before you run this

Edit four things before running the query against your own account.

1. **The two table names.** The query reads from `cloudtrail.cloudtrail_s3_data_events` (S3 data events) and `cloudtrail.cloudtrail_mgmt_events` (KMS and Lake Formation management events). Substitute the names of your own Athena tables over these event categories — see the prerequisites in [Cost Allocation for Lake Formation](overview.md) for how those tables need to be shaped.
2. **The date window.** Every block marked `-- PRUNE` filters `concat(year,'-',month,'-',day)` to a specific range. Set it to the period you're allocating cost for.
3. **The region.** Also set inside every `-- PRUNE` block, alongside the date window.
4. **The Lake Formation lookback date.** The `lf_sessions` CTE scans **one day earlier** than the date window you set for the S3 and KMS fact data. Set it to the window start minus one day.

That lookback matters more than it looks. A query engine can request Lake Formation credentials shortly before your reporting window opens and keep using them inside it — the `GetDataAccess` event that named the real consumer was logged *before* the window, but the S3 and KMS calls it authorized land *inside* the window. If the `lf_sessions` CTE only scans the window itself, those sessions never resolve: the join misses, and the cost they generated stays attributed to `AWSServiceRoleForLakeFormationDataAccess` instead of the principal that caused it. Scanning one extra day back catches those carried-over sessions without widening the window you're actually billing for.

The `-- PRUNE` markers do double duty. They flag every place you need to edit the date window and region, and they're also a standing reminder: never filter `eventtime` with a function (such as wrapping it in a date-cast) to select a range. The reason is a partition-pruning pitfall covered later on this page — for now, treat every `-- PRUNE` block as off-limits to that pattern.

## The query

```sql
WITH lf_sessions AS (
    SELECT
          json_extract_scalar(additionaleventdata,'$.lakeFormationRoleSessionName') AS lf_session_name
        -- Present same-account; ABSENT cross-account unless the consumer has
        -- opted in via TrustedResourceOwners. See the cross-account section of
        -- Interpreting and Allocating Cost (interpreting-results.md).
        , arbitrary(json_extract_scalar(additionaleventdata,'$.lakeFormationPrincipal')) AS consumer_role_arn
        , arbitrary(json_extract_scalar(additionaleventdata,'$.callType'))          AS call_type
        , arbitrary(json_extract_scalar(additionaleventdata,'$.requesterService'))  AS requester_service
        -- Consumer account, parsed out of the session name. Anchored regexp, so
        -- a format change yields NULL (surfaces as UNRESOLVED) not a wrong id.
        , arbitrary(regexp_extract(
              json_extract_scalar(additionaleventdata,'$.lakeFormationRoleSessionName')
            , '^AWSLF-[0-9]+-[A-Z]+-([0-9]{12})-', 1))                              AS session_account
        -- Tags Multi-Dialect View traffic rather than dropping it; this path
        -- is untested.
        , bool_or(lower(COALESCE(requestparameters,'')) LIKE '%dialect%'
               OR lower(COALESCE(additionaleventdata,'')) LIKE '%dialect%')         AS is_mdv
    FROM cloudtrail.cloudtrail_mgmt_events
    WHERE
        -- PRUNE -- note the start bound is one day EARLIER on purpose
            region = 'us-east-1'
        AND concat(year,'-',month,'-',day) BETWEEN '2026-11-10' AND '2026-11-11'
        AND eventsource = 'lakeformation.amazonaws.com'
        AND eventname   = 'GetDataAccess'
        AND errorcode IS NULL
        AND json_extract_scalar(additionaleventdata,'$.lakeFormationRoleSessionName') IS NOT NULL
    GROUP BY 1
)

-- Both cost sources normalised into one shape so they share the identity
-- resolution below and cannot drift apart.
, events AS (

    -- ---- S3 object operations, from the data-event trail ----
    SELECT
          from_iso8601_timestamp(eventtime)                   AS event_ts
        , eventid
        , errorcode
        , useridentity.arn                                    AS caller_arn
        , useridentity.accountid                              AS caller_account_raw
        , useridentity.accesskeyid                            AS access_key_id
        , useridentity.invokedby                              AS invoked_by
        , useridentity.type                                   AS caller_type
        , useridentity.sessioncontext.sessionissuer.arn       AS session_issuer_arn
        , useridentity.sessioncontext.sessionissuer.accountid AS session_issuer_account
        , recipientaccountid                                  AS resource_account
        , element_at(split(useridentity.arn,'/'),3)           AS session_name
        -- Bucket by resource TYPE, never array position.
        , COALESCE(
              json_extract_scalar(requestparameters,'$.bucketName')
            , regexp_replace(element_at(filter(resources, r -> r.type='AWS::S3::Bucket'),1).arn,
                             '^arn:aws:s3:::','')
          )                                                   AS bucket_name
        , CASE
            -- Tier 1: PUT, COPY, POST, LIST
            WHEN eventname IN ('PutObject','CopyObject','PostObject',
                               'CreateMultipartUpload','UploadPart','UploadPartCopy',
                               'CompleteMultipartUpload',
                               'ListObjects','ListObjectsV2','ListObjectVersions',
                               'ListMultipartUploads','ListParts',
                               'PutObjectAcl','PutObjectTagging',
                               'PutObjectLegalHold','PutObjectRetention')
                 THEN 'S3_TIER1_PUT_COPY_POST_LIST'
            -- Tier 2: GET, SELECT, HEAD and all other requests
            WHEN eventname IN ('GetObject','HeadObject','HeadBucket','SelectObjectContent',
                               'GetObjectAcl','GetObjectTagging','GetObjectVersion',
                               'GetObjectVersionAcl','GetObjectAttributes',
                               'GetObjectLegalHold','GetObjectRetention')
                 THEN 'S3_TIER2_GET_SELECT_OTHER'
            -- No per-request charge
            WHEN eventname IN ('DeleteObject','DeleteObjects','DeleteObjectTagging',
                               'AbortMultipartUpload')
                 THEN 'S3_DELETE_FREE'
            -- Restores are billed as Requests-Tier3/Tier5/Tier6 depending on
            -- retrieval speed, NOT as Tier1. Kept in a class of its own so a
            -- restore can never be priced as a PUT; this page prices neither.
            WHEN eventname = 'RestoreObject'
                 THEN 'S3_RESTORE_UNPRICED'
            ELSE 'S3_UNCLASSIFIED'
          END                                                 AS op_class
    FROM cloudtrail.cloudtrail_s3_data_events
    WHERE
        -- PRUNE
            region = 'us-east-1'
        AND concat(year,'-',month,'-',day) BETWEEN '2026-11-11' AND '2026-11-11'
        AND eventsource = 's3.amazonaws.com'
        -- REQUIRED, not optional. S3 bucket-level MANAGEMENT calls such as
        -- GetBucketLocation share this eventsource; without this filter they
        -- land in op_class = S3_UNCLASSIFIED on a named role, and E6 can never
        -- reach zero because they have no per-request price to map them to.
        AND eventcategory = 'Data'

    UNION ALL

    -- ---- KMS Decrypt backing those reads, from the management trail ----
    -- Bucket comes from the encryption context, not requestParameters. Bracket
    -- JSONPath is REQUIRED -- see the SQL pitfalls section later on this page.
    SELECT
          from_iso8601_timestamp(eventtime)                   AS event_ts
        , eventid
        , errorcode
        , useridentity.arn                                    AS caller_arn
        , useridentity.accountid                              AS caller_account_raw
        , useridentity.accesskeyid                            AS access_key_id
        , useridentity.invokedby                              AS invoked_by
        , useridentity.type                                   AS caller_type
        , useridentity.sessioncontext.sessionissuer.arn       AS session_issuer_arn
        , useridentity.sessioncontext.sessionissuer.accountid AS session_issuer_account
        , recipientaccountid                                  AS resource_account
        , element_at(split(useridentity.arn,'/'),3)           AS session_name
        , element_at(split(regexp_replace(
              json_extract_scalar(requestparameters,'$["encryptionContext"]["aws:s3:arn"]'),
              '^arn:aws:s3:::',''),'/'),1)                    AS bucket_name
        , 'KMS_DECRYPT'                                       AS op_class
    FROM cloudtrail.cloudtrail_mgmt_events
    WHERE
        -- PRUNE
            region = 'us-east-1'
        AND concat(year,'-',month,'-',day) BETWEEN '2026-11-11' AND '2026-11-11'
        AND eventsource = 'kms.amazonaws.com'
        AND eventname   = 'Decrypt'
        -- Without this the result may also include KMS calls from Glue catalog encryption or other actions,
        -- which is not via S3 cost at all.
        AND json_extract_scalar(requestparameters,'$["encryptionContext"]["aws:s3:arn"]') IS NOT NULL
)

, attributed AS (
    SELECT
          date(e.event_ts)                                    AS usage_date
        , e.eventid
        , e.session_name
        , e.bucket_name
        , e.op_class
        -- Who pays. Lake Formation vended -> the GetDataAccess caller, not the
        -- Lake Formation service role.
        , COALESCE(
              s.consumer_role_arn
            , CASE WHEN s.session_account IS NOT NULL THEN 'account:' || s.session_account END
            -- A session matched but resolved to neither a role nor an account.
            -- This MUST NOT fall through to session_issuer_arn: on an AWSLF-*
            -- call that is the Lake Formation service role itself, which would
            -- look like successful role-level attribution and silently bill the
            -- service role -- the exact failure this query exists to fix. Flag
            -- it instead, and keep it in lock-step with principal_grain below.
            , CASE WHEN s.lf_session_name IS NOT NULL
                   THEN 'UNRESOLVED:' || s.lf_session_name END
            , e.session_issuer_arn
            , CASE WHEN e.caller_type='IAMUser'    THEN e.caller_arn END
            , CASE WHEN e.caller_type='AWSService' THEN e.invoked_by END
            , e.caller_arn
            , 'UNATTRIBUTED'
          )                                                   AS principal
        -- What `principal` actually is, so a chargeback consumer never guesses.
        , CASE WHEN s.consumer_role_arn IS NOT NULL   THEN 'ROLE'
               WHEN s.session_account   IS NOT NULL   THEN 'ACCOUNT'
               WHEN s.lf_session_name   IS NOT NULL   THEN 'UNRESOLVED'
               WHEN e.session_issuer_arn IS NOT NULL  THEN 'ROLE'
               WHEN e.caller_type = 'IAMUser'         THEN 'USER'
               WHEN e.caller_type = 'AWSService'      THEN 'SERVICE'
               WHEN e.caller_arn IS NOT NULL          THEN 'ROLE'
               ELSE 'UNKNOWN' END                             AS principal_grain
        , COALESCE(s.session_account, e.session_issuer_account, e.caller_account_raw) AS caller_account
        , e.resource_account
        , CASE WHEN s.call_type = 'EXTERNAL'      THEN 'LAKE_FORMATION_VENDED_EXTERNAL'
               WHEN s.lf_session_name IS NOT NULL THEN 'LAKE_FORMATION_VENDED'
               ELSE 'DIRECT' END                              AS attribution_path
        , COALESCE(s.requester_service,'n/a')                 AS requester_service
        -- Lets a re-attributed row be traced back to the vending role.
        , CASE WHEN s.lf_session_name IS NOT NULL THEN e.session_issuer_arn END AS vending_identity_arn
        , COALESCE(s.is_mdv, FALSE)                           AS is_mdv
        , e.errorcode
        , e.access_key_id
    FROM events e
    -- Only rows carrying an AWSLF-* session can match, so non-Lake-Formation
    -- traffic is never re-attributed.
    LEFT JOIN lf_sessions s
           ON e.session_name = s.lf_session_name
)

SELECT
      usage_date
    , principal
    , principal_grain
    , bucket_name
    , op_class
    , caller_account
    , resource_account
    -- Both sides must look like account ids: accountid can be 'anonymous'.
    , (     regexp_like(COALESCE(caller_account,  ''), '^[0-9]{12}$')
        AND regexp_like(COALESCE(resource_account,''), '^[0-9]{12}$')
        AND caller_account <> resource_account )             AS is_cross_account
    , attribution_path
    , requester_service
    , is_mdv
    -- count(DISTINCT eventid), not count(*): CloudTrail is at-least-once.
    , count(DISTINCT eventid)                                AS ops
    , count(DISTINCT CASE WHEN errorcode IS NOT NULL THEN eventid END) AS error_ops
    -- Counts VENDED SESSIONS, via session name. Do NOT use accesskeyid here:
    -- S3 re-derives a credential per KMS request, so on KMS rows that would
    -- count close to one per call rather than one per session, making the
    -- column meaningless.
    -- 0 for IAM users and service principals, which have no session.
    , count(DISTINCT COALESCE(session_name, access_key_id))  AS distinct_sessions
    , arbitrary(vending_identity_arn)                        AS sample_vending_identity_arn
FROM attributed
GROUP BY 1,2,3,4,5,6,7,8,9,10,11
ORDER BY ops DESC
;
```

!!! warning "This is a sample query, not a validated invoice generator"

    This query was exercised by its author against several accounts, covering both same-account and cross-account cases, before this guide was written. No artifact of that exercise ships with this repository, so treat it as provenance rather than as evidence you can check. It has certainly **not** been validated against your data. Before anyone bills from its output, run it against your own CloudTrail data and confirm the numbers — the health checks on [Interpreting and Allocating Cost](interpreting-results.md) are the mechanism for that confirmation, and they must pass before you treat a run as trustworthy.

    [What this supports and what it doesn't](#what-this-supports-and-what-it-doesnt) below sets out which paths are confirmed, which you need to verify yourself, and what is deliberately out of scope.

## Output reference

15 columns, in output order. Columns 1–11 form the grain — the `GROUP BY` list above. Columns 12–13 (`ops`, `error_ops`) are additive measures you can safely `SUM`. Column 14 (`distinct_sessions`) is **not** additive: it is a distinct count computed within each row's grain, so summing it across `bucket_name` or `op_class` rows double counts every session that touched more than one bucket or generated both S3 and KMS activity. Column 15 is a sample value carried along for audit purposes, not something you aggregate.

| # | Column | Type | Meaning |
|---|---|---|---|
| 1 | `usage_date` | `date` | The UTC day the operations occurred. |
| 2 | `principal` | `varchar` | Who to bill: a full role or user ARN, the `account:<id>` form when only the account is known, a service hostname, the `UNRESOLVED:<session-name>` form when a Lake Formation session matched but yielded neither, or the literal `UNATTRIBUTED`. |
| 3 | `principal_grain` | `varchar` | What `principal` actually resolved to — see [The `principal_grain` values](#the-principal_grain-values). |
| 4 | `bucket_name` | `varchar` | The bucket the cost belongs to. |
| 5 | `op_class` | `varchar` | The priced class this row belongs to — see [The `op_class` values](#the-op_class-values). One row per class. |
| 6 | `caller_account` | `varchar` | The account the access actually came from. |
| 7 | `resource_account` | `varchar` | The account that owns the bucket. |
| 8 | `is_cross_account` | `boolean` | `true` only when both `caller_account` and `resource_account` are real 12-digit account IDs and they differ. |
| 9 | `attribution_path` | `varchar` | `DIRECT`, `LAKE_FORMATION_VENDED`, or `LAKE_FORMATION_VENDED_EXTERNAL`. |
| 10 | `requester_service` | `varchar` | The engine that drove the access, taken from `additionalEventData.requesterService` — `n/a` when the access wasn't Lake Formation–vended. Not populated for every engine; see the [`GetDataAccess` field reference](../auditing/lake-formation-cloudtrail.md) for the values and the cases where it is `UNKNOWN`. |
| 11 | `is_mdv` | `boolean` | Whether this row is Multi-Dialect View traffic. Tagged, never dropped. |
| 12 | `ops` | `bigint` | The billable count for this row, deduplicated by `eventid`. |
| 13 | `error_ops` | `bigint` | Of those `ops`, how many carried an error code. Already included in `ops`. This counts calls that **errored**, not calls that went **unbilled**: per the [S3 billing reference](https://docs.aws.amazon.com/AmazonS3/latest/userguide/aws-usage-report-understand.html), "bucket owners are billed for requests with HTTP `200 OK` successful responses and HTTP `4XX` client error responses" and are not billed for `5XX`. CloudTrail's `errorcode` doesn't distinguish the two, so subtract this only if your own chargeback policy excludes failed calls, and don't expect the result to reconcile to AWS's billing treatment. |
| 14 | `distinct_sessions` | `bigint` | Distinct vended sessions within this row's grain, counted by session name and falling back to the access key ID where there is no session name. A useful per-row sanity check on Lake Formation–vended rows: it should track the number of queries or jobs actually run. Not summable across rows — see the note above the table. `0` only where neither is present, such as service principals. |
| 15 | `sample_vending_identity_arn` | `varchar` | For a re-attributed row, one example of the Lake Formation role the call was actually made by. An audit trail, not an aggregate. |

!!! note "`usage_date` is a UTC day, and it is not the day you filtered on"

    Two distinct day-boundary effects, worth keeping apart:

    - If you bill on local calendar days, expect an off-by-one — a call made late in the evening local time can land on the next UTC day.
    - `usage_date` is derived from the event's own `eventtime`, but the `-- PRUNE` blocks filter on `year`/`month`/`day`, which in a standard CloudTrail table is the **delivery** partition, not the event time. CloudTrail delivery lags behind the event, so a call made just before midnight UTC can be written into the next day's partition folder. Pad your window on both ends if a single day's figure has to be exact, and treat the first and last hour of a window as approximate.

## The `op_class` values

| Value | Covers |
|---|---|
| `S3_TIER1_PUT_COPY_POST_LIST` | PUT, COPY, POST, LIST, multipart operations, and ACL/tagging writes. |
| `S3_TIER2_GET_SELECT_OTHER` | GET, SELECT, HEAD, and other read-shaped requests. |
| `S3_DELETE_FREE` | DELETE and multipart abort. No per-request charge. |
| `S3_RESTORE_UNPRICED` | `RestoreObject`. Billed as `Requests-Tier3`, `Tier5`, or `Tier6` depending on retrieval speed — a different rate from Tier 1, and one this guide does not price. Counted and kept visible rather than folded into a class it doesn't belong to. |
| `KMS_DECRYPT` | KMS `Decrypt` calls backing SSE-KMS reads. |
| `S3_UNCLASSIFIED` | An S3 API this query doesn't yet map to a priced class. |

`op_class` is **exhaustive**: every S3 and KMS event the query processes lands in exactly one of these six classes, and each priced class maps to a single rate. That makes `SUM(ops) GROUP BY op_class` a complete, non-overlapping basis for an invoice — nothing is missing from that total, and nothing in it is counted twice.

`S3_UNCLASSIFIED` exists on purpose, and it's worth understanding why rather than treating it as an afterthought. Without it, an S3 API the `CASE` expression doesn't recognize would fall into whichever branch the `ELSE` happened to land on and get priced as something it isn't — a new *write* API silently priced as a cheap read, for instance. Routing unrecognized APIs to their own unpriced class instead converts that silent mispricing into a visible check: `S3_UNCLASSIFIED` should always be zero. If it isn't, a health check on [Interpreting and Allocating Cost](interpreting-results.md) tells you which API went unmapped, so you can add it to the right branch of the `CASE` expression.

## The `principal_grain` values

| Value | Meaning |
|---|---|
| `ROLE` | Full attribution to an IAM role. |
| `ACCOUNT` | No role available, but the consumer account was recovered from the session name. `principal` takes the `account:<id>` form. |
| `USER` | An IAM user. |
| `SERVICE` | An AWS service principal, taken from `invokedBy`. |
| `UNRESOLVED` | A Lake Formation session was found, but neither a role nor an account could be parsed out of it. `principal` takes the `UNRESOLVED:<session-name>` form — deliberately not a real ARN, so it can never be mistaken for attribution that worked. `E1b` is the gate for this state. |
| `UNKNOWN` | Nothing resolved. `principal` is the literal `UNATTRIBUTED`. |

`ACCOUNT` is a deliberate degradation, not a failure. You don't get a role to bill, but account-level chargeback is still actionable — you can invoice the account and let it sort out the role internally. Only `UNKNOWN` represents cost you cannot assign to anyone.

## Example output

The table below is a representative slice of a larger result, with account IDs and bucket names replaced by this guide's placeholders. `bucket_name` is omitted for width. `principal` is emitted verbatim as the query produces it — a full ARN for roles and users, the `account:<id>` form when only the account is known, a service hostname for service principals, or the literal `UNATTRIBUTED` — so it joins directly against your own IAM inventory or tagging data without any massaging on your side.

| principal | grain | op_class | caller | owner | x-acct | attribution_path | engine | ops | err |
|---|---|---|---|---|---|---|---|---|---|
| `arn:aws:iam::111122223333:role/DataEngineer` | ROLE | `S3_TIER2_GET_SELECT_OTHER` | 111122223333 | 111122223333 | false | `LAKE_FORMATION_VENDED` | ATHENA | 122 | 0 |
| `arn:aws:iam::111122223333:role/DataEngineer` | ROLE | `KMS_DECRYPT` | 111122223333 | 111122223333 | false | `LAKE_FORMATION_VENDED` | ATHENA | 40 | 0 |
| `arn:aws:iam::444455556666:role/DataAnalyst` | ROLE | `S3_TIER2_GET_SELECT_OTHER` | 444455556666 | 111122223333 | **true** | `LAKE_FORMATION_VENDED_EXTERNAL` | ATHENA | 180 | 0 |
| `account:444455556666` | ACCOUNT | `S3_TIER2_GET_SELECT_OTHER` | 444455556666 | 111122223333 | **true** | `LAKE_FORMATION_VENDED_EXTERNAL` | ATHENA | 108 | 0 |
| `glue.amazonaws.com` | SERVICE | `S3_TIER2_GET_SELECT_OTHER` | *(null)* | 111122223333 | false | `DIRECT` | n/a | 32 | 32 |
| `arn:aws:iam::111122223333:role/aws-service-role/macie.amazonaws.com/AWSServiceRoleForAmazonMacie` | ROLE | `KMS_DECRYPT` | 111122223333 | 111122223333 | false | `DIRECT` | n/a | 92 | 0 |
| `UNATTRIBUTED` | UNKNOWN | `S3_TIER1_PUT_COPY_POST_LIST` | `anonymous` | 111122223333 | false | `DIRECT` | n/a | 1 | 1 |

What each row demonstrates:

1. **Rows 1–2** — a same-account Lake Formation consumer. CloudTrail recorded both the S3 reads and the KMS calls under `AWSServiceRoleForLakeFormationDataAccess`; the session-name join moved them to `DataEngineer`. Note that S3 and KMS appear as separate `op_class` rows for the same principal, not as separate columns.
2. **Row 3** — a cross-account consumer in `444455556666` reading a bucket owned by `111122223333`, resolved all the way to the actual role because that account opted in via `TrustedResourceOwners`.
3. **Row 4** — the same consumer account before opting in. No role is available, so the row degrades to `account:444455556666` at `ACCOUNT` grain rather than being dropped. Both rows carry the same `caller_account`, which is what you reconcile on across an opt-in rollout.
4. **Row 5** — a service principal, where every one of its 32 operations failed (`ops` equals `error_ops`, both 32). `ops` includes failures, and so does your S3 bill for most of them — see the `error_ops` row in the [Output reference](#output-reference) before you subtract it.
5. **Row 6** — KMS activity on a bucket with no S3 data events at all: correct attribution, but not reconcilable against S3 counts for that bucket.
6. **Row 7** — an unauthenticated request. `caller_account` is the literal string `anonymous`, which is exactly why `is_cross_account` requires both sides to look like real account IDs before comparing them.

### The invoice basis

Roll the same result up by `op_class` and you get a complete, non-overlapping set of priced line items, each mapping to exactly one rate:

```
S3_TIER2_GET_SELECT_OTHER     523
KMS_DECRYPT                   321
S3_TIER1_PUT_COPY_POST_LIST    32
                              ---
TOTAL                         876
```

## Why one row per principal, bucket, and operation class

The output is deliberately long and narrow — one row per `usage_date x principal x bucket x op_class` — rather than one wide row per principal with a fixed column for each pricing tier.

That wide shape is tempting, but it's a lossy projection, and that's exactly why it was rejected. Any operation that falls outside the named tier columns — `HeadBucket`, for instance — still counts toward a row's total but belongs to none of the priced columns, so invoicing straight from that shape silently under-bills. Pivot to invoice shape in your BI tool or data warehouse instead, after the fact. That way there's one definition of the grain, here, and nothing to drift between it and whatever wide view you build on top of it.

## What this supports and what it doesn't

**Exercised against real CloudTrail data** — these paths were confirmed by this guide's author, in their own accounts, with no artifact of that confirmation shipped here. Your own run of the health checks is the evidence you can actually act on:

- Same-account Lake Formation attribution, with the session-name join resolving the vending role back to the real consumer.
- Cross-account attribution, in both grains: `ACCOUNT` by default, and `ROLE` after the consumer opts in via `TrustedResourceOwners`.
- `DIRECT` (non–Lake Formation) access.
- Anonymous and other non-numeric account IDs, including the `anonymous` literal that unauthenticated requests carry.
- Duplicate-delivery deduplication, via `count(DISTINCT eventid)`.

**Verify before relying on it** — these paths exist in the query but have not been exercised against real traffic. Confirm each one against your own data before you bill from it:

- **The KMS half of the query.** Only the S3 half appears in the list above. That `Decrypt` calls made under a vended session carry the session name in `userIdentity.arn`, and therefore resolve through the same join, is reasoned from how the credential is used — not something this guide has confirmed against a KMS event from a Lake Formation session. Check one such event before you bill KMS cost per principal.
- **Multi-day reporting windows, and the lookback boundary.** The one-day lookback for `lf_sessions` is reasoned from how Lake Formation vends credentials, not confirmed against a multi-day run. Check that sessions spanning your window boundary resolve correctly.
- **Operation classes beyond the common read paths.** The delete, multipart, and `SelectObjectContent` branches of the `op_class` `CASE` expression are written against the documented API shapes but have not seen live traffic. Confirm they land in the class you expect.
- **Multi-Dialect View traffic.** The `is_mdv` flag tags it rather than dropping it, so it stays visible and you can filter it downstream with `WHERE NOT is_mdv`. Set your expectations low: the heuristic is a string match for the word `dialect` in the event body, and no documented `GetDataAccess` shape contains that word — a view read authorizes against the definer's grant on the base table and produces an ordinary FGAC-shaped event with no view-specific vocabulary in it. Assume `is_mdv` is `false` on traffic that really is MDV until you have confirmed otherwise in your own data, and do not read a `false` as evidence that no view traffic is present.
- **Protected and Multi-Dialect View reads may bill to the view's definer, not its reader.** A protected view runs with the permissions of the role that created it (see [Masking with views](../advanced-access-control-patterns/data-masking/masking-view.md)), so `lakeFormationPrincipal` on the authorizing event can name the **definer** rather than the principal that ran the query. Where that happens, this query bills the definer, and `is_mdv` will not flag it. If protected views are a material share of your reads, confirm which principal the event names before you bill from the output.
- **Engines other than Athena.** The query's identity resolution doesn't depend on which engine made the call, but it has only been exercised with `requesterService = ATHENA`. The engine codes in the session name are the part to check: this guide's own [`GetDataAccess` field reference](../auditing/lake-formation-cloudtrail.md) shows `AWSLF-00-NA` on an **AWS Glue ETL** event as well as on EMR Serverless and EMR on EC2, which does not match the `GL`-for-Glue mapping given in [Cost Allocation for Lake Formation](overview.md#how-the-attribution-works). The two have not been reconciled. Parse the codes you actually see rather than the ones either page predicts, and don't build per-engine reporting on the mapping until you've confirmed it against your own traffic.

**Deliberately out of scope** — two scoping decisions worth making consciously rather than discovering later:

- **Only `Decrypt` is counted.** `GenerateDataKey`, the write path, is excluded entirely. It bills at the same rate as `Decrypt` and can be substantially more numerous, so if you need write-path KMS cost, you must add it to the query deliberately — it will not show up on its own.
- **Only S3-context `Decrypt` calls are counted.** The KMS half of the query filters on `encryptionContext."aws:s3:arn"` being present. Without that filter, the result is dominated by unrelated KMS traffic — AWS Glue Data Catalog encryption, for instance — which has nothing to do with S3 access cost and would badly distort an invoice if left in.

## SQL pitfalls

Each of these cost real debugging time. The query above already works around all five; this section is here so you understand why, and so you don't reintroduce the problem if you modify it.

**1. Athena rejects the obvious JSONPath for the encryption context.** The key contains colons, which the dotted path form cannot express — use bracket notation instead:

```sql
-- FAILS: INVALID_FUNCTION_ARGUMENT: Invalid JSON path
json_extract_scalar(requestparameters, '$.encryptionContext."aws:s3:arn"')
-- WORKS
json_extract_scalar(requestparameters, '$["encryptionContext"]["aws:s3:arn"]')
```

**2. `userIdentity.accountid` is not always an account ID.** It can be the literal string `anonymous` on unauthenticated requests. A naive `caller_account <> resource_account` comparison then reports those rows as cross-account, which is wrong — there's no real account on the caller side to compare. Every account comparison in the query requires both sides to match `^[0-9]{12}$` before comparing them; that's why `is_cross_account` is built the way it is.

**3. CloudTrail delivery is at-least-once.** The same event can be delivered more than once with the same `eventID`. Every count in the query uses `count(DISTINCT eventid)`, never `count(*)` — switching to `count(*)` would silently inflate every total by the duplicate rate. [Interpreting and Allocating Cost](interpreting-results.md) has a health check that reports that raw duplicate rate for your trail.

**4. The `resources` array order is not guaranteed.** S3 data events carry both an `AWS::S3::Bucket` entry and an `AWS::S3::Object` entry in the `resources` array, but the order between them is not a documented contract. Taking index 1 blindly returns `bucket/key` instead of `bucket` whenever the order flips for a given event. The query selects by resource **type** instead — `filter(resources, r -> r.type='AWS::S3::Bucket')` — so it's correct regardless of array order.

**5. Partition pruning is mandatory — for cost *and* for correctness.** Always filter on the partition columns (`year`, `month`, `day`, `region`); never wrap `eventtime` in a function to select a range:

```sql
-- prunes
concat(year,'-',month,'-',day) BETWEEN '2026-11-01' AND '2026-11-07'
-- scans everything
date(from_iso8601_timestamp(eventtime)) BETWEEN ...
```

The cost argument is the obvious one: pruned queries scan dramatically less data and run far faster than the equivalent full scan. The correctness argument matters more and is less obvious: if your trail bucket has a lifecycle expiration rule, a long unpruned scan races that rule and the query can die outright —

```
HIVE_CURSOR_ERROR ... NoSuchKey (404)
Key: AWSLogs/.../2025/11/10/....json.gz
```

Athena listed the object, the lifecycle rule deleted it before Athena could read it, and the read failed. A full scan of these tables is flaky by construction, not merely slow — every `-- PRUNE` marker in the query above is there specifically to keep you out of this failure mode.
