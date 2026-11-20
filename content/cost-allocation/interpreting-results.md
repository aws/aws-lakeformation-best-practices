# Interpreting and Allocating Cost

Before you bill from the [allocation query](allocation-query.md)'s output, validate it. This page covers the health checks that confirm the output is trustworthy, the cross-account attribution grain those checks partly depend on, the limits of KMS attribution under S3 Bucket Keys, and finally how to turn a validated operation count into an actual dollar figure.

## Health checks

The allocation query can run to completion and still produce wrong numbers — a narrow lookback window, a drifted date range between tables, or an unmapped S3 API all produce output that looks plausible but isn't. The health checks below exist to catch those failure modes. Run all of them, every time you run the allocation query.

There are **seven** checks: `E1`, `E1b`, `E4`, and `E6` are **gates** — each must return zero rows before you trust the output. `E2`, `E3`, and `E5` are **informational** — they always return rows, and what you do with them is read the numbers, not clear them to zero.

| | Check | Non-zero result means |
|---|---|---|
| **Gate — must be zero** | **E1** | `AWSLF-*` sessions appear in the S3 events with no matching `GetDataAccess`. That cost is being billed to the Lake Formation service role instead of the real consumer. Usually the lookback window is too narrow, or the two tables cover different date ranges. |
| **Gate — must be zero** | **E1b** | A `GetDataAccess` **session** resolves to neither a role nor an account. `E1` does not catch these — the session name matches, so the join in the allocation query succeeds, but there is nothing to attribute the cost to, and those rows come out at `UNRESOLVED` grain. Check whether your session names still match `AWSLF-<version>-<engine>-<account>-<suffix>`. Judged per session, not per event, for the reasons in the query comment. |
| **Gate — must be zero** | **E4** | One session name maps to two different principals, so some of that cost is attributed to the wrong one. Most likely on an organization trail that aggregates many member accounts into one session-name space. |
| **Gate — must be zero** | **E6** | An S3 API the allocation query doesn't map to a priced class. Those operations land in `op_class = S3_UNCLASSIFIED` and are missing from your invoice. Fix it by adding the event name to the right branch of the `op_class` `CASE` expression in the allocation query. |
| **Informational** | **E2** | Reports the account-wide ratio of KMS `Decrypt` calls to `GetObject` calls, which tells you whether S3 Bucket Keys are in effect for the workload you're measuring. There's no pass/fail value here — just read the ratio. |
| **Informational** | **E3** | Reports how much volume falls into the `UNATTRIBUTED` bucket. A large `UNATTRIBUTED` share means the chargeback is materially incomplete, even though nothing failed. Its identity fallback deliberately mirrors the allocation query's own, so the two agree on what `UNATTRIBUTED` means; a disagreement between them is itself a finding, not noise. |
| **Informational** | **E5** | Reports the raw CloudTrail duplicate-delivery rate. The allocation query already deduplicates by `eventid`, so this is a sanity figure, not something that needs to be zero. |

The date window, lookback date, region, and table names in these checks must match the ones in the allocation query exactly, or the checks validate a different slice of data than the one you're billing.

??? note "Health check queries"

    ```sql
    -- E1. AWSLF-* sessions in the S3 events with no matching GetDataAccess.
    --     Non-zero => that cost is being billed to the LF service role.
    SELECT element_at(split(useridentity.arn,'/'),2) AS role_name
         , element_at(split(useridentity.arn,'/'),3) AS session_name
         , count(*) AS ops
    FROM cloudtrail.cloudtrail_s3_data_events
    WHERE region='us-east-1'
      AND concat(year,'-',month,'-',day) BETWEEN '2026-11-11' AND '2026-11-11'
      AND eventsource='s3.amazonaws.com'
      AND eventcategory='Data'
      AND element_at(split(useridentity.arn,'/'),3) LIKE 'AWSLF-%'
      AND element_at(split(useridentity.arn,'/'),3) NOT IN (
          SELECT json_extract_scalar(additionaleventdata,'$.lakeFormationRoleSessionName')
          FROM cloudtrail.cloudtrail_mgmt_events
          WHERE region='us-east-1'
            AND concat(year,'-',month,'-',day) BETWEEN '2026-11-10' AND '2026-11-11'
            AND eventsource='lakeformation.amazonaws.com' AND eventname='GetDataAccess'
            AND json_extract_scalar(additionaleventdata,'$.lakeFormationRoleSessionName') IS NOT NULL
      )
    GROUP BY 1,2 ORDER BY ops DESC
    ;

    -- E1b. GetDataAccess SESSIONS resolving to NEITHER a role NOR an account.
    --      E1 does NOT catch these -- the session matches but there is nothing to
    --      attribute to, so the cost cannot be moved off the LF service role.
    --      Grouped and filtered to mirror the allocation query's lf_sessions CTE
    --      EXACTLY. Both details matter:
    --        * GROUP BY session name with arbitrary(), because lf_sessions
    --          resolves per session, not per event. Judging raw events instead
    --          flags a session that has one event carrying lakeFormationPrincipal
    --          and one without -- which lf_sessions resolves perfectly well.
    --        * lakeFormationRoleSessionName IS NOT NULL, because an event with no
    --          session name (access by data location, for instance) is never
    --          eligible for the join and can never mis-bill anything.
    --      Without both, this gate reports failures that are not failures and
    --      can never be driven to zero on legitimate traffic.
    SELECT json_extract_scalar(additionaleventdata,'$.lakeFormationRoleSessionName') AS lf_session_name
         , arbitrary(json_extract_scalar(additionaleventdata,'$.callType'))          AS call_type
         , arbitrary(json_extract_scalar(additionaleventdata,'$.requesterService'))  AS requester_service
         , count(*) AS gda_rows
    FROM cloudtrail.cloudtrail_mgmt_events
    WHERE region='us-east-1'
      AND concat(year,'-',month,'-',day) BETWEEN '2026-11-10' AND '2026-11-11'
      AND eventsource='lakeformation.amazonaws.com' AND eventname='GetDataAccess'
      AND errorcode IS NULL
      AND json_extract_scalar(additionaleventdata,'$.lakeFormationRoleSessionName') IS NOT NULL
    GROUP BY 1
    HAVING arbitrary(json_extract_scalar(additionaleventdata,'$.lakeFormationPrincipal')) IS NULL
       AND arbitrary(regexp_extract(json_extract_scalar(additionaleventdata,'$.lakeFormationRoleSessionName'),
                                    '^AWSLF-[0-9]+-[A-Z]+-([0-9]{12})-', 1)) IS NULL
    ORDER BY gda_rows DESC
    ;

    -- E4. Session-name collisions. One session name must map to one principal.
    SELECT json_extract_scalar(additionaleventdata,'$.lakeFormationRoleSessionName') AS lf_session_name
         , count(DISTINCT json_extract_scalar(additionaleventdata,'$.lakeFormationPrincipal')) AS principal_variants
         , array_join(array_agg(DISTINCT json_extract_scalar(additionaleventdata,'$.lakeFormationPrincipal')), ' | ') AS principals
    FROM cloudtrail.cloudtrail_mgmt_events
    WHERE region='us-east-1'
      AND concat(year,'-',month,'-',day) BETWEEN '2026-11-10' AND '2026-11-11'
      AND eventsource='lakeformation.amazonaws.com' AND eventname='GetDataAccess'
      AND json_extract_scalar(additionaleventdata,'$.lakeFormationRoleSessionName') IS NOT NULL
    GROUP BY 1
    HAVING count(DISTINCT json_extract_scalar(additionaleventdata,'$.lakeFormationPrincipal')) > 1
    ;

    -- E2. Decrypts per GET. Tells you whether S3 Bucket Keys are in effect.
    SELECT
          (SELECT count(DISTINCT eventid) FROM cloudtrail.cloudtrail_s3_data_events
           WHERE region='us-east-1' AND concat(year,'-',month,'-',day)='2026-11-11'
             AND eventsource='s3.amazonaws.com' AND eventcategory='Data'
             AND eventname='GetObject')                                               AS get_ops
        , (SELECT count(DISTINCT eventid) FROM cloudtrail.cloudtrail_mgmt_events
           WHERE region='us-east-1' AND concat(year,'-',month,'-',day)='2026-11-11'
             AND eventsource='kms.amazonaws.com' AND eventname='Decrypt'
             AND json_extract_scalar(requestparameters,'$["encryptionContext"]["aws:s3:arn"]') IS NOT NULL) AS s3_decrypt_ops
    ;

    -- E3. Unattributed share. A large UNATTRIBUTED bucket means the chargeback is
    --     incomplete. The COALESCE chain below must stay IDENTICAL to the
    --     allocation query's own, minus the Lake Formation session resolution it
    --     has no access to here -- otherwise this check reports volume as
    --     UNATTRIBUTED that the allocation query resolves perfectly well (AWS
    --     service calls via invokedBy being the common case), and the two
    --     disagree for no real reason. Computed against raw CloudTrail ON
    --     PURPOSE, not against the materialized allocation output: reading it
    --     from the output would make this check agree by construction and stop
    --     it catching a bug in that COALESCE chain, or a stale materialization.
    SELECT COALESCE(
               useridentity.sessioncontext.sessionissuer.arn
             , CASE WHEN useridentity.type='IAMUser'    THEN useridentity.arn END
             , CASE WHEN useridentity.type='AWSService' THEN useridentity.invokedby END
             , useridentity.arn
             , 'UNATTRIBUTED') AS principal
         , count(DISTINCT eventid) AS ops
    FROM cloudtrail.cloudtrail_s3_data_events
    WHERE region='us-east-1'
      AND concat(year,'-',month,'-',day) BETWEEN '2026-11-11' AND '2026-11-11'
      AND eventsource='s3.amazonaws.com'
      AND eventcategory='Data'
    GROUP BY 1 ORDER BY ops DESC
    ;

    -- E5. Raw duplicate-delivery rate. Informational: the queries already dedupe.
    SELECT 's3_data_events' AS tbl, count(*) AS total_rows, count(DISTINCT eventid) AS distinct_eventids
         , count(*) - count(DISTINCT eventid) AS duplicate_rows
    FROM cloudtrail.cloudtrail_s3_data_events
    WHERE region='us-east-1' AND concat(year,'-',month,'-',day)='2026-11-11'
      AND eventsource='s3.amazonaws.com' AND eventcategory='Data'
    UNION ALL
    SELECT 'kms_decrypt', count(*), count(DISTINCT eventid), count(*) - count(DISTINCT eventid)
    FROM cloudtrail.cloudtrail_mgmt_events
    WHERE region='us-east-1' AND concat(year,'-',month,'-',day)='2026-11-11'
      AND eventsource='kms.amazonaws.com' AND eventname='Decrypt'
    ;

    -- E6. Unmapped S3 APIs. The allocation query assigns these
    --     op_class = 'S3_UNCLASSIFIED', which has no price. Any row here is an S3
    --     operation your invoice is silently ignoring. Add the event name to the
    --     right class in the op_class CASE expression in the allocation
    --     query. Want zero rows.
    SELECT eventname, count(DISTINCT eventid) AS ops
    FROM cloudtrail.cloudtrail_s3_data_events
    WHERE region='us-east-1'
      AND concat(year,'-',month,'-',day) BETWEEN '2026-11-11' AND '2026-11-11'
      AND eventsource='s3.amazonaws.com'
      -- Same requirement as the allocation query's S3 branch: without this,
      -- bucket-level MANAGEMENT calls show up here as "unmapped APIs" and this
      -- gate can never reach zero, because they have no priced class to map to.
      AND eventcategory='Data'
      AND eventname NOT IN (
            'PutObject','CopyObject','PostObject',
            'CreateMultipartUpload','UploadPart','UploadPartCopy','CompleteMultipartUpload',
            'ListObjects','ListObjectsV2','ListObjectVersions','ListMultipartUploads','ListParts',
            'PutObjectAcl','PutObjectTagging','PutObjectLegalHold','PutObjectRetention','RestoreObject',
            'GetObject','HeadObject','HeadBucket','SelectObjectContent',
            'GetObjectAcl','GetObjectTagging','GetObjectVersion','GetObjectVersionAcl',
            'GetObjectAttributes','GetObjectLegalHold','GetObjectRetention',
            'DeleteObject','DeleteObjects','DeleteObjectTagging','AbortMultipartUpload')
    GROUP BY 1 ORDER BY ops DESC
    ;
    ```

**`E6`'s `NOT IN` list and the allocation query's `op_class` `CASE` expression are duplicate lists that must be kept in sync.** They enumerate the same set of mapped S3 API names from two different places: the `CASE` expression sorts each one into a priced class, and `E6`'s `NOT IN` list is everything the `CASE` expression already knows about, so that anything left over is, by construction, unmapped. If you add an event name to one list and forget the other, `E6` silently stops detecting the gap — it keeps returning zero rows and keeps passing, while the very problem it exists to catch goes unnoticed. This coupling isn't obvious from reading either query in isolation, which is exactly why it's worth stating here: whenever you touch the `op_class` `CASE` expression, touch `E6`'s `NOT IN` list in the same edit.

!!! warning "Zero rows is the pass condition — "it ran" is not evidence it worked"

    A broken filter returns zero rows, and Athena still reports the query as `SUCCEEDED`. For `E1`, `E1b`, `E4`, and `E6`, zero rows is also the *correct* result when everything is working — which means a query that silently matches nothing looks identical to a query that correctly found nothing. "It ran without error" tells you nothing on its own.

    Before you trust a clean run of the four gates, confirm:

    - `E3` and `E5` return non-zero volume. If they don't, your date window or table names most likely don't line up with where the data actually is, and the four gates are trivially "passing" over an empty result set.
    - The allocation query's own totals are non-zero and roughly match the volume you expect for the period. A gate check that passes against a broken allocation query hasn't validated anything.

## Before you trust this in a new account

The session-name join this whole approach depends on rests on two CloudTrail fields that Lake Formation populates, not fields you control. Before you rely on the output in an account you haven't validated against before, confirm by hand:

1. **`GetDataAccess` rows in that account carry `additionalEventData.lakeFormationRoleSessionName`.** This is the field the join starts from; if it's missing or empty, there's nothing to join on.
2. **Your S3 events carry a matching session name in `userIdentity.arn`.** The join only succeeds if the session name Lake Formation generated on the management-event side also shows up in the `userIdentity.arn` of the corresponding S3 data event.
3. **`E1b` is the check that will fire if Lake Formation ever changes those field names.** If a future change to Lake Formation's logging renames or restructures either field, `GetDataAccess` rows will start resolving to neither a role nor an account — exactly the condition `E1b` is built to catch. Treat a sudden `E1b` failure in an account that was previously clean as a signal to re-check this assumption, not just a data problem.

## Cross-account attribution grain

The health checks above validate the join itself. They don't tell you how much of a consumer you can actually see when that consumer is in a different account from the data — that's a separate, deliberate degradation the allocation query makes visible rather than hiding, and it's worth understanding on its own terms.

### What cross-account `GetDataAccess` looks like

Lake Formation's `GetDataAccess` event carries a different set of fields depending on whether the consumer is in the same account as the data or a different one. By default, the cross-account case is **missing the consumer role**:

| Field | Same-account | Cross-account (default) |
|---|---|---|
| `userIdentity.type` | `AssumedRole` | `AWSService` |
| `userIdentity.arn` | the consumer's own assumed-role session | **NULL** |
| `userIdentity.accountid` | consumer account | **NULL** |
| `sessionContext.sessionIssuer.arn` | the consumer's **own IAM role** — not a Lake Formation role | **NULL** |
| `invokedBy` | the calling engine's service principal (`athena.amazonaws.com`, `glue.amazonaws.com`, `ops.emr-serverless.amazonaws.com`, …) | `glue.amazonaws.com` |
| `lakeFormationPrincipal` | role ARN | **ABSENT** |
| `callType` | absent | `EXTERNAL` |

!!! note "`GetDataAccess` is logged as the consumer, not as Lake Formation"

    The same-account column trips people up, because it's the opposite of what the S3 event looks like. `GetDataAccess` is the consumer *asking* Lake Formation for credentials, so it is logged under the consumer's own role, with `invokedBy` naming the engine that asked on its behalf. `AWSServiceRoleForLakeFormationDataAccess` shows up only later, on the S3 and KMS events made *with* the credentials it vended. Two different events, two different identities — conflating them is what makes the session-name join look unnecessary.

    The worked examples for every engine are in [Lake Formation CloudTrail Events](../auditing/lake-formation-cloudtrail.md); treat those over this summary table if the two ever disagree.

Every field that would normally identify the consumer role is absent on the cross-account path. The allocation query's identity fallback handles this by parsing the consumer **account** out of the session name and falling back to the `account:<id>` form, with `attribution_path = LAKE_FORMATION_VENDED_EXTERNAL` and `principal_grain = ACCOUNT` (see [the `principal_grain` values](allocation-query.md#the-principal_grain-values) and [the `attribution_path` column](allocation-query.md#output-reference) on the allocation query page). The point to take away isn't the mechanics of the fallback — it's that the grain change is **explicit in the output rather than silent**. That's the entire reason `principal_grain` exists as a column: so a cross-account row that degraded to account-level billing looks visibly different from one that resolved to a role, instead of both looking like an ordinary ARN.

### Getting role-level grain: `TrustedResourceOwners`

`ACCOUNT` grain isn't a hard limit of cross-account logging — it's the default, and it's possible to get back to `ROLE` grain. Per the AWS documentation, cross-account events carry only the principal **ID** rather than the ARN unless the recipient opts in to seeing more.

The direction here is the part people get backwards: **the data consumer opts in by naming the data owner, not the other way around.** The data owner — the account whose bucket is being read — cannot enable this for itself. Only the consumer account can make the change, and it does so by naming the owner's account ID as a trusted resource owner.

You can make that change two ways:

- **Console**, in the consumer account: *Lake Formation → Settings → Data catalog settings → Default permissions for AWS CloudTrail → Resource owners*, then add the producer account ID — `111122223333` in this guide's placeholders.
- **API**, in the consumer account: `PutDataLakeSettings`, setting the `TrustedResourceOwners` field to include the producer account ID.

!!! danger "`put-data-lake-settings` replaces the entire settings object"

    This call does not merge the field you pass with what's already configured — it overwrites the whole `DataLakeSettings` object. If you call it with only `TrustedResourceOwners` set, every other setting, including your `DataLakeAdmins` list, is silently dropped.

    Always read the current settings, modify the one field you came to change, and write the whole object back:

    ```bash
    aws lakeformation get-data-lake-settings --region us-east-1 \
      --query DataLakeSettings > settings.json
    # add the producer account id to TrustedResourceOwners
    aws lakeformation put-data-lake-settings --region us-east-1 \
      --data-lake-settings file://settings.json
    ```

Once the consumer account has opted in, `lakeFormationPrincipal` starts appearing in **both** accounts' `GetDataAccess` logs, and the allocation query resolves those rows to `ROLE` grain **with no query changes** — the identity fallback already prefers a resolved role over the session-derived account, so it picks up the newly available role ARN on its own. `principal_grain` flipping from `ACCOUNT` to `ROLE` for that consumer is your signal the opt-in took effect; you don't need to inspect the raw CloudTrail event to confirm it. `callType` stays `EXTERNAL` throughout, so you keep cross-account visibility in `attribution_path` and gain role grain at the same time — one doesn't trade off against the other.

### Reconciling during rollout

While the opt-in is rolling out, expect the same consumer to show up as **two separate rows**: `account:<id>` for the traffic that happened before the change took effect, and the role ARN for traffic afterward. For any reporting window that spans the cutover, reconcile those two rows on `caller_account`, which is identical in both — not on `principal`, which is exactly the value that changed. Grouping or joining on `principal` across that boundary will double-list the consumer as two unrelated parties when they're one.

### If you can't opt in

If the consumer account can't or won't opt in via `TrustedResourceOwners`, access through a **resource link** still gives you a way to recover the consumer role, but only on the consumer side. A resource-link access logs two events in the consumer account: one for the resource-link access itself, which includes the principal ARN *even without the opt-in*, and one for the target resource, which doesn't. The resource-link event is **not** copied to the owner account — it only ever lands in the consumer's own trail.

So the determining factor isn't the opt-in at all, it's where your trails live. If you centralize consumer-side CloudTrail trails, you can recover the consumer role from the resource-link event regardless of whether `TrustedResourceOwners` is set. A setup that only has the producer's trail has no equivalent fallback and is stuck at `ACCOUNT` grain until the consumer opts in.

## KMS and S3 Bucket Keys

KMS `Decrypt` **is** attributable per principal, including when S3 Bucket Keys are enabled. Bucket Keys reduce the *number* of KMS calls a workload generates; they do not anonymize the calls that remain. The session-name join doesn't care how many `Decrypt` calls there are — each surviving call still carries the vended session, so the same join that resolves `GetObject` resolves `Decrypt` too.

Health check `E2` reports the account-wide ratio of `Decrypt` calls to `GetObject` calls, which tells you which mode you're in — run it against your own data rather than assuming a number; enabling Bucket Keys substantially reduces that ratio, but by how much depends on your access pattern. The allocation query itself doesn't emit a per-row version of that ratio; if you want one for a specific principal, divide that principal's `KMS_DECRYPT` count by its `S3_TIER2_GET_SELECT_OTHER` count on the same bucket.

The two scoping decisions behind the KMS half of the query — only `Decrypt` is counted, and only `Decrypt` calls carrying an S3 encryption context — are covered in [What this supports and what it doesn't](allocation-query.md#what-this-supports-and-what-it-doesnt) on the previous page; they're not repeated here.

### The fairness caveat

Exact attribution of KMS calls is not the same thing as proportional attribution of KMS *cost* to read volume, and the gap between those two is worth understanding before you bill from it.

With Bucket Keys on, a `Decrypt` warms a cache that later reads use for free — those later reads never call KMS at all. So the per-principal `KMS_DECRYPT` count the allocation query reports is exact as an answer to *"who called KMS, and how many times"* — but it is **not** proportional to *how much each principal actually read*. Within one principal's own reads, the first pays and the rest ride along.

!!! warning "Whether that subsidy crosses principals is unverified — and the S3 docs suggest it may not"

    It's tempting to state this as "whoever reads first subsidizes whoever reads next," across teams. Don't, until you've checked it. The [S3 Bucket Keys documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-key.html) says the bucket-level key is fetched **at least once per requester**, and that S3 treats callers as *different* requesters when they use "different roles or accounts, or the same role with different scoping policies."

    Lake Formation vends a differently scoped credential per consumer, even though the underlying role is the shared service role. If S3 counts those as distinct requesters — which that wording suggests, but which this guide has not confirmed — then each consumer pays for its own first `Decrypt`, and the cross-principal subsidy mostly doesn't exist. The caveat would shrink to "within a single principal's own reads," where it isn't a fairness problem at all, because the same principal both pays and benefits.

    Settle it in your own account before building policy on it: have two principals read the same SSE-KMS bucket with Bucket Keys on, and check whether the second one's reads generate their own `Decrypt` after the first has already warmed the cache.

Either way, this isn't a defect in the query; it's a deliberate choice about what the query reports. The query measures the calls that actually happened and nothing else — it doesn't try to guess what a "fair" allocation would have looked like if the cache didn't exist. Whether exact-but-skewed attribution is the right basis for your chargeback, or whether you need KMS cost to track read volume instead, is a policy decision you should make consciously rather than one the query should make for you.

If your chargeback policy requires KMS cost to follow read volume rather than measured calls, you can build that as a second allocation step on top of this query's output: take the per-bucket `KMS_DECRYPT` total and redistribute it across the principals that read that bucket, in proportion to each principal's share of `S3_TIER2_GET_SELECT_OTHER` on that same bucket. Two things matter if you do this:

- **Label the result modelled, not measured.** It's an estimate of what KMS cost *would* look like if it tracked read volume, not an observation of what happened. Keep that distinction visible wherever the number is displayed, so nobody downstream mistakes it for a CloudTrail-backed fact.
- **Replace the `KMS_DECRYPT` rows with the modelled ones — don't add the modelled rows alongside the measured ones.** The redistributed total and the original per-principal counts are two descriptions of the same cost. Keeping both and summing them double counts it.

### Bucket coverage is asymmetric between S3 and KMS

The KMS half of the allocation query picks up **any** bucket that appears in a KMS call's S3 encryption context, regardless of whether that bucket's own data events are logged anywhere. The S3 half only covers buckets whose data events are actually in your CloudTrail trail. Those are two different coverage boundaries, so a bucket can legitimately produce `KMS_DECRYPT` rows with no `S3_TIER2_GET_SELECT_OTHER` or other S3 rows beside them at all.

A typical shape for this: a service such as Amazon Macie scanning objects in a bucket that holds CloudTrail logs, where that bucket has no S3 data-event logging enabled. The KMS calls Macie makes to decrypt those objects still carry an S3 encryption context, so the allocation query attributes them — correctly — to Macie's service-linked role. But because the bucket has no S3 data events to join against, no corresponding S3 rows ever appear for it. That's correct attribution, not a defect; it just means you can't reconcile that bucket's KMS rows against S3 counts for the same bucket, because the S3 side was never observable to begin with.

The practical consequence is in how you scope the query. If you only want specific buckets in your output, add a bucket filter to **both** halves of the `events` CTE — the S3 branch and the KMS branch — not just one. Filtering only one half reintroduces exactly this asymmetry: you'd end up with KMS rows for buckets you meant to exclude, or S3 rows with no matching KMS rows for buckets you meant to include.

Once you've validated the operation counts, the final section of this page turns them into a dollar figure — joining against the Cost and Usage Report, choosing between rate-based and proportional allocation methods, and deciding how to handle the unattributed share.

## Turning operation counts into cost

The allocation query produces operation **counts** — `ops` per `usage_date x principal x bucket x op_class`. It doesn't know a price. This section joins that output against your Cost and Usage Report (CUR) to turn the counts into dollars, using two different methods, and covers where each method's number will and won't agree with your invoice.

The allocation query's own output isn't a table — it's a `SELECT` that you run and read. Every query below assumes you've materialized that output somewhere queryable under a consistent name, `allocation`, whether that's a CTAS table, a view, or a CTE you paste the original query into. Substitute your own name for it; the column names used below — `usage_date`, `principal`, `principal_grain`, `bucket_name`, `op_class`, `caller_account`, `resource_account`, `ops` — are the ones from the [Output reference](allocation-query.md#output-reference) on the previous page.

Everything on this page also assumes a single AWS Region and a single reporting window, matching the scope the allocation query itself runs at (region and date window are both set once, in its `-- PRUNE` blocks). If you union multiple regions into one `allocation` table, add a `region` column to it and to the CUR queries below, and carry it through every join key and `PARTITION BY` — S3 and KMS request pricing both vary by Region, and none of the queries on this page do that for you.

### Prerequisites

You need your CUR queryable in Athena — either a legacy CUR Athena table (built from the Glue crawler the CUR setup wizard offers to create) or a CUR 2.0 Data Exports table (fixed SQL table name `COST_AND_USAGE_REPORT`). Both expose the same column names and types for everything this page uses:

- `line_item_usage_start_date`
- `line_item_usage_account_id`
- `line_item_product_code`
- `line_item_usage_type`
- `line_item_line_item_type`
- `line_item_resource_id`
- `line_item_usage_amount`
- `line_item_unblended_cost`
- `bill_billing_period_start_date`

That's not a coincidence worth working around — it's by design. CUR 2.0's main schema change is collapsing sparse columns into key-value map columns (`product` for the long tail of `product_*` fields, `resource_tags` for cost-allocation tags), so that a report doesn't grow or shrink columns month to month. None of the nine columns above are casualties of that collapse: all nine are static, top-level columns in both CUR and CUR 2.0, with identical names and types. So the queries below run unmodified against either one — there's no separate CUR 2.0 query set to maintain.

!!! note "Resource IDs are off by default, and they cost you size to turn on"

    `line_item_resource_id` only populates if you've opted in — **Include resource IDs** when creating a legacy CUR, or the `INCLUDE_RESOURCES` table configuration for a CUR 2.0 Data Export. Either way, AWS's own documentation warns that turning it on "might increase the size of your Cost and Usage Report files significantly," because it breaks usage out to one line item per resource instead of one combined line item per usage type.

    Without it, `line_item_resource_id` is empty on every row, and your CUR has no bucket-level breakdown at all — the best you can price against is account x usage type x day. That's a real ceiling: the allocation query's `bucket_name` dimension exists in `allocation`, but it has nothing to join against in CUR, so you cannot price an individual bucket. Each method below gives you the variant for both cases.

!!! danger "Confirm `line_item_resource_id` populates for S3 *request* line items before using any bucket-grain query below"

    This is the single thing to check first, because every "with resource IDs enabled" query on this page depends on it and none of them will tell you if it's wrong.

    AWS's [CUR data dictionary](https://docs.aws.amazon.com/cur/latest/userguide/Lineitem-columns.html) says of `lineItem/ResourceId` that it "is blank for usage types that aren't associated with an instantiated host, **such as data transfers and API requests**." S3 `Requests-Tier1` and `Requests-Tier2` are API-request usage types. If that exclusion applies to them, `line_item_resource_id` is blank on exactly the line items these queries join on, the join matches nothing, and you get an **empty result rather than an error** — the worst possible failure shape for a billing query.

    Check before you build on it:

    ```sql
    SELECT line_item_usage_type, line_item_resource_id, COUNT(*) AS rows
    FROM cur.cost_and_usage_report
    WHERE line_item_product_code = 'AmazonS3'
      AND regexp_like(line_item_usage_type, '^([A-Z0-9]+-)?Requests-Tier[12]$')
      AND bill_billing_period_start_date = DATE '2026-11-01'
    GROUP BY 1, 2 ORDER BY rows DESC LIMIT 20
    ;
    ```

    If `line_item_resource_id` comes back blank, ignore the bucket-grain variants entirely and use the account-grain ("without resource IDs") variant of whichever method you pick, regardless of whether resource IDs are switched on.

### The `op_class` to CUR mapping

`op_class` was deliberately built to line up with S3 and KMS's own request-pricing classes, so turning an `op_class` into a CUR filter is a direct lookup, not a regrouping exercise:

| `op_class` | `line_item_product_code` | `line_item_usage_type` suffix |
|---|---|---|
| `S3_TIER1_PUT_COPY_POST_LIST` | `AmazonS3` | `Requests-Tier1` |
| `S3_TIER2_GET_SELECT_OTHER` | `AmazonS3` | `Requests-Tier2` |
| `S3_DELETE_FREE` | n/a | No request charge; excluded from both methods below |
| `KMS_DECRYPT` | `awskms` | `KMS-Requests` |

!!! warning "Tier1 / Tier2 are request classes, not volume tiers"

    This is the single easiest thing to misread on this page. `Tier1` and `Tier2` do **not** mean "the first N requests" and "everything after." `Tier1` is the PUT / COPY / POST / LIST request class; `Tier2` is the GET / SELECT / everything-else class. S3 request pricing within each class is a flat rate per 1,000 requests — sending more Tier2 requests this month doesn't move you into a cheaper per-request rate. Nothing in this section implies otherwise; if you find yourself reasoning about "how much volume it takes to reach a cheaper tier," that reasoning doesn't apply here.

One more detail that keeps the arithmetic simple: on a request line item, `line_item_usage_amount` is the raw request **count**, not thousands of requests. So `unblended_cost / usage_amount` already gives you cost per request — the per-1,000 part of the rate card is baked into the unblended cost CUR already computed, and you never have to multiply or divide by 1,000 anywhere below.

Both `line_item_usage_type` values above carry a Region prefix you have to match on with a suffix check, not an equality check — `Requests-Tier1` in US East (N. Virginia), `USW2-Requests-Tier1` in US West (Oregon), and so on, with no prefix at all being specific to US East (N. Virginia). S3 also has other request-class usage types that share the `Requests-Tier1`/`Requests-Tier2` tail — Intelligent-Tiering, Glacier, and S3 Tables all have their own `Requests-Tier1`/`Requests-Tier2` variants, priced differently from the standard one. The classification query below anchors on the full usage-type shape (`^([A-Z0-9]+-)?Requests-Tier[12]$`) specifically to exclude those — a looser `LIKE '%Requests-Tier1'` pulls in rows your `op_class` was never meant to price.

### Method 1 — rate-based

Derive the unit cost from your own CUR instead of hardcoding a rate card, so your negotiated per-unit rate is reflected automatically:

```sql
SUM(line_item_unblended_cost) / NULLIF(SUM(line_item_usage_amount), 0) AS unit_cost
```

!!! warning "Credits and discounts are *not* folded into `line_item_unblended_cost`"

    Private per-unit pricing is baked into `line_item_unblended_rate`, so deriving the rate from your own CUR does pick that up. Credits and discounts are a different matter: per the [CUR data dictionary](https://docs.aws.amazon.com/cur/latest/userguide/Lineitem-columns.html), they arrive as their own line items, with `line_item_line_item_type` set to `Credit`, `Discount`, or `BundledDiscount` — separate from the `Usage` rows these queries read. A unit cost derived from `Usage` rows alone is therefore a **pre-credit, pre-discount** figure.

    If your chargeback has to reflect the after-discount number, use `line_item_net_unblended_cost` instead, and note that AWS only includes that column "when your account has a discount" — so a query that hardcodes it will break in a month where none applied.

Then multiply each `allocation` row's `ops` by that rate. The CUR line item that carries the cost is billed to whichever account owns the resource — the bucket owner for S3 requests, the key owner for KMS — so join on `allocation.resource_account`, not `allocation.caller_account`. That distinction is the whole point of the exercise: `caller_account` is who *caused* the cost, `resource_account` is who *received the bill*, and chargeback exists precisely because those differ.

One exception to watch for: on a **Requester Pays** bucket the requester is billed rather than the bucket owner, so the CUR line item lands in the caller's account and this join key inverts. If you use Requester Pays, handle those buckets separately.

**With resource IDs enabled**, join at bucket grain:

```sql
WITH cur_ops AS (
    SELECT
          date(line_item_usage_start_date)                      AS usage_date
        , line_item_usage_account_id                            AS usage_account
        -- Normalise to a bare bucket name: CUR may carry either the bucket
        -- name or its ARN here, and `allocation.bucket_name` is always bare.
        , regexp_replace(line_item_resource_id, '^arn:aws:s3:::', '') AS bucket_name
        , CASE
            WHEN regexp_like(line_item_usage_type, '^([A-Z0-9]+-)?Requests-Tier1$') THEN 'S3_TIER1_PUT_COPY_POST_LIST'
            WHEN regexp_like(line_item_usage_type, '^([A-Z0-9]+-)?Requests-Tier2$') THEN 'S3_TIER2_GET_SELECT_OTHER'
          END                                                    AS op_class
        , SUM(line_item_usage_amount)                           AS billed_requests
        , SUM(line_item_unblended_cost)                         AS billed_cost
    FROM cur.cost_and_usage_report
    WHERE line_item_product_code = 'AmazonS3'
      AND regexp_like(line_item_usage_type, '^([A-Z0-9]+-)?Requests-Tier[12]$')
      AND bill_billing_period_start_date = DATE '2026-11-01'
    GROUP BY 1, 2, 3,
             CASE
               WHEN regexp_like(line_item_usage_type, '^([A-Z0-9]+-)?Requests-Tier1$') THEN 'S3_TIER1_PUT_COPY_POST_LIST'
               WHEN regexp_like(line_item_usage_type, '^([A-Z0-9]+-)?Requests-Tier2$') THEN 'S3_TIER2_GET_SELECT_OTHER'
             END
)
SELECT
      a.usage_date
    , a.principal
    , a.bucket_name
    , a.op_class
    , a.ops
    , a.ops * (c.billed_cost / NULLIF(c.billed_requests, 0)) AS allocated_cost
FROM allocation a
JOIN cur_ops c
  ON  c.usage_account = a.resource_account
  AND c.bucket_name    = a.bucket_name
  AND c.op_class        = a.op_class
  AND c.usage_date       = a.usage_date
WHERE a.op_class IN ('S3_TIER1_PUT_COPY_POST_LIST','S3_TIER2_GET_SELECT_OTHER')
;
```

**Without resource IDs** — the degraded case — drop `bucket_name` from both sides. You still price per principal, since `principal` comes from the CloudTrail join, not from CUR; you just can't break a principal's cost out by bucket:

```sql
WITH cur_ops_acct AS (
    SELECT
          date(line_item_usage_start_date)                      AS usage_date
        , line_item_usage_account_id                            AS usage_account
        , CASE
            WHEN regexp_like(line_item_usage_type, '^([A-Z0-9]+-)?Requests-Tier1$') THEN 'S3_TIER1_PUT_COPY_POST_LIST'
            WHEN regexp_like(line_item_usage_type, '^([A-Z0-9]+-)?Requests-Tier2$') THEN 'S3_TIER2_GET_SELECT_OTHER'
          END                                                    AS op_class
        , SUM(line_item_usage_amount)                           AS billed_requests
        , SUM(line_item_unblended_cost)                         AS billed_cost
    FROM cur.cost_and_usage_report
    WHERE line_item_product_code = 'AmazonS3'
      AND regexp_like(line_item_usage_type, '^([A-Z0-9]+-)?Requests-Tier[12]$')
      AND bill_billing_period_start_date = DATE '2026-11-01'
    GROUP BY 1, 2,
             CASE
               WHEN regexp_like(line_item_usage_type, '^([A-Z0-9]+-)?Requests-Tier1$') THEN 'S3_TIER1_PUT_COPY_POST_LIST'
               WHEN regexp_like(line_item_usage_type, '^([A-Z0-9]+-)?Requests-Tier2$') THEN 'S3_TIER2_GET_SELECT_OTHER'
             END
)
, ops_by_account AS (
    SELECT usage_date, resource_account AS usage_account, op_class, principal, SUM(ops) AS ops
    FROM allocation
    WHERE op_class IN ('S3_TIER1_PUT_COPY_POST_LIST','S3_TIER2_GET_SELECT_OTHER')
    GROUP BY 1, 2, 3, 4
)
SELECT
      o.usage_date
    , o.principal
    , o.op_class
    , o.ops
    , o.ops * (c.billed_cost / NULLIF(c.billed_requests, 0)) AS allocated_cost
FROM ops_by_account o
JOIN cur_ops_acct c
  ON  c.usage_account = o.usage_account
  AND c.op_class        = o.op_class
  AND c.usage_date       = o.usage_date
;
```

What rate-based allocation is good for: every number in it is traceable back to a rate a team can check against the public price list themselves. There's no dependency on anyone else's usage — a team's dollar figure this month is still their dollar figure if every other team in the account doubled their traffic.

It will **not** reconcile penny-for-penny with your invoice, for reasons that have nothing to do with the math above being wrong:

- Requests against buckets whose data events aren't in your CloudTrail trail never make it into `allocation` at all, but they're still on the CUR total.
- The S3 and KMS free tiers reduce `billed_cost` without reducing `ops` — a request that costs nothing still counts as a request.
- `S3_DELETE_FREE` operations carry no request charge and are excluded from both methods, by design — they're real CloudTrail events with no corresponding CUR line.
- `line_item_unblended_cost` is one of several cost bases CUR offers. If your organization reports on blended cost, or on amortized cost under Savings Plans or Reserved pricing, the unit cost in `unit_cost` won't match the number finance is looking at unless you swap in that column instead.
- A usage-type prefix you mismap to the wrong Region silently drops rows rather than erroring — the prefix is a short code (`USE1-`, `USW2-`), not the Region name, and getting that translation wrong loses data without telling you it happened.

### Method 2 — proportional

Take the actual billed amount from CUR for a usage date and `op_class`, and split it across the principals who generated it, in proportion to each principal's share of `ops`:

```sql
ops * 1.0 / SUM(ops) OVER (PARTITION BY usage_date, op_class /* , bucket_name, resource_account */) AS share
```

**With resource IDs enabled**, bucket is part of the partition and the join key:

```sql
WITH shares AS (
    SELECT
          usage_date, resource_account, bucket_name, op_class, principal, ops
        , ops * 1.0 / SUM(ops) OVER (
              PARTITION BY usage_date, resource_account, bucket_name, op_class
          ) AS share
    FROM allocation
    WHERE op_class IN ('S3_TIER1_PUT_COPY_POST_LIST','S3_TIER2_GET_SELECT_OTHER')
)
, cur_ops AS (
    SELECT
          date(line_item_usage_start_date)                      AS usage_date
        , line_item_usage_account_id                            AS usage_account
        -- Normalise to a bare bucket name: CUR may carry either the bucket
        -- name or its ARN here, and `allocation.bucket_name` is always bare.
        , regexp_replace(line_item_resource_id, '^arn:aws:s3:::', '') AS bucket_name
        , CASE
            WHEN regexp_like(line_item_usage_type, '^([A-Z0-9]+-)?Requests-Tier1$') THEN 'S3_TIER1_PUT_COPY_POST_LIST'
            WHEN regexp_like(line_item_usage_type, '^([A-Z0-9]+-)?Requests-Tier2$') THEN 'S3_TIER2_GET_SELECT_OTHER'
          END                                                    AS op_class
        , SUM(line_item_unblended_cost)                         AS billed_cost
    FROM cur.cost_and_usage_report
    WHERE line_item_product_code = 'AmazonS3'
      AND regexp_like(line_item_usage_type, '^([A-Z0-9]+-)?Requests-Tier[12]$')
      AND bill_billing_period_start_date = DATE '2026-11-01'
    GROUP BY 1, 2, 3,
             CASE
               WHEN regexp_like(line_item_usage_type, '^([A-Z0-9]+-)?Requests-Tier1$') THEN 'S3_TIER1_PUT_COPY_POST_LIST'
               WHEN regexp_like(line_item_usage_type, '^([A-Z0-9]+-)?Requests-Tier2$') THEN 'S3_TIER2_GET_SELECT_OTHER'
             END
)
SELECT
      s.usage_date, s.principal, s.bucket_name, s.op_class
    , s.share * c.billed_cost AS allocated_cost
FROM shares s
JOIN cur_ops c
  ON  c.usage_account = s.resource_account
  AND c.bucket_name    = s.bucket_name
  AND c.op_class        = s.op_class
  AND c.usage_date       = s.usage_date
;
```

**Without resource IDs**, drop bucket from the partition and the join, same as in Method 1. Note what that does to the previous caveat: at account grain there is no per-bucket boundary left, so cost from buckets whose data events aren't logged is no longer isolated as an unreconciled row — it gets silently spread across whichever principals *are* visible for that account, date, and `op_class`, inflating every one of their bills. The account-grain variant cannot distinguish that from real usage, which is the strongest argument for getting bucket grain working if you can:

```sql
WITH shares AS (
    SELECT usage_date, resource_account, op_class, principal, SUM(ops) AS ops
    FROM allocation
    WHERE op_class IN ('S3_TIER1_PUT_COPY_POST_LIST','S3_TIER2_GET_SELECT_OTHER')
    GROUP BY 1, 2, 3, 4
)
, shares_norm AS (
    SELECT *, ops * 1.0 / SUM(ops) OVER (PARTITION BY usage_date, resource_account, op_class) AS share
    FROM shares
)
, cur_ops_acct AS (
    SELECT
          date(line_item_usage_start_date)                      AS usage_date
        , line_item_usage_account_id                            AS usage_account
        , CASE
            WHEN regexp_like(line_item_usage_type, '^([A-Z0-9]+-)?Requests-Tier1$') THEN 'S3_TIER1_PUT_COPY_POST_LIST'
            WHEN regexp_like(line_item_usage_type, '^([A-Z0-9]+-)?Requests-Tier2$') THEN 'S3_TIER2_GET_SELECT_OTHER'
          END                                                    AS op_class
        , SUM(line_item_unblended_cost)                         AS billed_cost
    FROM cur.cost_and_usage_report
    WHERE line_item_product_code = 'AmazonS3'
      AND regexp_like(line_item_usage_type, '^([A-Z0-9]+-)?Requests-Tier[12]$')
      AND bill_billing_period_start_date = DATE '2026-11-01'
    GROUP BY 1, 2,
             CASE
               WHEN regexp_like(line_item_usage_type, '^([A-Z0-9]+-)?Requests-Tier1$') THEN 'S3_TIER1_PUT_COPY_POST_LIST'
               WHEN regexp_like(line_item_usage_type, '^([A-Z0-9]+-)?Requests-Tier2$') THEN 'S3_TIER2_GET_SELECT_OTHER'
             END
)
SELECT
      s.usage_date, s.principal, s.op_class
    , s.share * c.billed_cost AS allocated_cost
FROM shares_norm s
JOIN cur_ops_acct c
  ON  c.usage_account = s.resource_account
  AND c.op_class        = s.op_class
  AND c.usage_date       = s.usage_date
;
```

This method's selling point is that for every bucket it can see, it reconciles to the invoice by construction — the shares for a given `usage_date x op_class x bucket_name` always sum to 1.

!!! warning "\"Reconciles by construction\" only covers buckets that reached `allocation`"

    The construction argument is about arithmetic within a bucket, and it holds. It says nothing about buckets that never made it into `allocation` in the first place — a bucket whose S3 data events aren't in your trail is billed on the CUR total but has no rows to distribute across, so its cost is reconciled nowhere. Method 1's caveat list names this; it applies identically here, and Method 2's relative shares make it easier to miss, because every bucket that *is* visible still sums to a tidy 100%.

    The check below is what surfaces it: such a bucket appears with `reallocated_cost = 0` and `diff` equal to its full billed cost. Those rows are the point of running it — not noise to filter out.

Don't take the reconciliation on faith; check it. Running against the resource-IDs-enabled variant above, this should return **zero rows**:

```sql
WITH shares AS (
    SELECT
          usage_date, resource_account, bucket_name, op_class, principal, ops
        , ops * 1.0 / SUM(ops) OVER (
              PARTITION BY usage_date, resource_account, bucket_name, op_class
          ) AS share
    FROM allocation
    WHERE op_class IN ('S3_TIER1_PUT_COPY_POST_LIST','S3_TIER2_GET_SELECT_OTHER')
)
, cur_ops AS (
    SELECT
          date(line_item_usage_start_date)                      AS usage_date
        , line_item_usage_account_id                            AS usage_account
        , regexp_replace(line_item_resource_id, '^arn:aws:s3:::', '') AS bucket_name
        , CASE
            WHEN regexp_like(line_item_usage_type, '^([A-Z0-9]+-)?Requests-Tier1$') THEN 'S3_TIER1_PUT_COPY_POST_LIST'
            WHEN regexp_like(line_item_usage_type, '^([A-Z0-9]+-)?Requests-Tier2$') THEN 'S3_TIER2_GET_SELECT_OTHER'
          END                                                    AS op_class
        , SUM(line_item_unblended_cost)                         AS billed_cost
    FROM cur.cost_and_usage_report
    WHERE line_item_product_code = 'AmazonS3'
      AND regexp_like(line_item_usage_type, '^([A-Z0-9]+-)?Requests-Tier[12]$')
      AND bill_billing_period_start_date = DATE '2026-11-01'
    GROUP BY 1, 2, 3,
             CASE
               WHEN regexp_like(line_item_usage_type, '^([A-Z0-9]+-)?Requests-Tier1$') THEN 'S3_TIER1_PUT_COPY_POST_LIST'
               WHEN regexp_like(line_item_usage_type, '^([A-Z0-9]+-)?Requests-Tier2$') THEN 'S3_TIER2_GET_SELECT_OTHER'
             END
)
   , allocated AS (
    SELECT s.usage_date, s.resource_account, s.bucket_name, s.op_class
         , s.share * c.billed_cost AS allocated_cost
    FROM shares s
    JOIN cur_ops c
      ON  c.usage_account = s.resource_account
      AND c.bucket_name    = s.bucket_name
      AND c.op_class        = s.op_class
      AND c.usage_date       = s.usage_date
)
SELECT c.usage_date, c.usage_account, c.bucket_name, c.op_class
     , c.billed_cost
     -- COALESCE matters: a bucket with billed cost and NO allocation rows is
     -- the most important case to catch, and SUM() over no rows is NULL.
     , COALESCE(SUM(a.allocated_cost), 0)                     AS reallocated_cost
     , c.billed_cost - COALESCE(SUM(a.allocated_cost), 0)     AS diff
FROM cur_ops c
LEFT JOIN allocated a
       ON  a.usage_date       = c.usage_date
      AND a.resource_account = c.usage_account
      AND a.bucket_name       = c.bucket_name
      AND a.op_class           = c.op_class
GROUP BY 1, 2, 3, 4, 5
HAVING ABS(c.billed_cost - COALESCE(SUM(a.allocated_cost), 0)) > 0.01
;
```

The trade-off is that it reconciles exactly only because it's relative: a principal's dollar figure moves when other principals' volume moves, even if that principal's own usage didn't change at all. The same workload bills differently next month purely because someone else's traffic shifted — which is exactly the number a stakeholder will come back and dispute.

### The apportionment grain trap

This applies to both methods, and it's the most common way to get either one quietly wrong. The join key (Method 1) and the `PARTITION BY` (Method 2) must include **every** dimension CUR prices separately: usage date, `op_class`, Region (held fixed on this page — see the assumption above), and the payer account, plus bucket whenever resource IDs are enabled. Drop any one of them and you're apportioning cost across a mix of rows that aren't actually priced the same — the clearest failure mode being Tier1 pricing getting smeared across Tier2 volume, or vice versa, because `op_class` got left out of a `PARTITION BY` somewhere upstream.

### KMS cannot be joined to a bucket through CUR

!!! warning "KMS apportions at key grain, not bucket grain"

    For a KMS line item, `line_item_resource_id` is the **KMS key ARN** — never the bucket. There is no CUR column that tells you which bucket a KMS `Decrypt` call was billed against. So KMS cost from CUR only apportions at key x day grain, against the allocation query's `KMS_DECRYPT` counts for that key:

    ```sql
    WITH kms_cur AS (
        SELECT
              date(line_item_usage_start_date) AS usage_date
            , line_item_usage_account_id       AS usage_account
            , line_item_resource_id            AS kms_key_arn
            , SUM(line_item_usage_amount)      AS billed_requests
            , SUM(line_item_unblended_cost)    AS billed_cost
        FROM cur.cost_and_usage_report
        WHERE line_item_product_code = 'awskms'
          -- Matches whether or not the usage type carries a Region prefix.
          -- Prefix conventions differ between services -- confirm the exact
          -- strings in your own CUR before trusting the filter.
          AND regexp_like(line_item_usage_type, '(^|-)KMS-Requests$')
          AND bill_billing_period_start_date = DATE '2026-11-01'
        GROUP BY 1, 2, 3
    )
    SELECT usage_date, usage_account, kms_key_arn
         , billed_cost / NULLIF(billed_requests, 0) AS unit_cost
    FROM kms_cur
    ;
    ```

    Getting from there to a per-bucket KMS figure means mapping each key ARN to the bucket(s) it encrypts yourself, from each bucket's default encryption settings — CUR has nothing to offer for that step. And if one key is shared across multiple buckets, that mapping is itself an apportionment, not a measurement: you're guessing how to split a key's cost across the buckets it serves, the same way Method 2 guesses how to split a bucket's cost across its readers. Don't assume the S3 join above generalizes to KMS; it doesn't.

### Deciding how to handle the unattributed share

Both methods force the same policy decision: what to do with `UNATTRIBUTED` volume (and, separately, any row stuck at `ACCOUNT` grain with no named role behind it). Health check `E3` on this page tells you how large that share is before you decide — look at it first.

The two options differ in the `WHERE` clause of the share calculation, and they produce genuinely different bills, not just different-looking SQL:

**Exclude it from the denominator.** `UNATTRIBUTED` volume disappears from the calculation entirely, and its cost gets silently redistributed onto the named principals that remain — every named principal's bill goes up by a little to cover it:

```sql
WITH shares AS (
    SELECT usage_date, resource_account, op_class, principal, SUM(ops) AS ops
    FROM allocation
    WHERE op_class IN ('S3_TIER1_PUT_COPY_POST_LIST','S3_TIER2_GET_SELECT_OTHER')
      AND principal <> 'UNATTRIBUTED'
    GROUP BY 1, 2, 3, 4
)
SELECT *, ops * 1.0 / SUM(ops) OVER (PARTITION BY usage_date, resource_account, op_class) AS share
FROM shares
;
```

**Include it as its own line.** `UNATTRIBUTED` keeps its seat in the denominator and gets billed like any other principal — in practice, that line item gets absorbed by the platform team rather than chased down to a real consumer:

```sql
WITH shares AS (
    SELECT usage_date, resource_account, op_class, principal, SUM(ops) AS ops
    FROM allocation
    WHERE op_class IN ('S3_TIER1_PUT_COPY_POST_LIST','S3_TIER2_GET_SELECT_OTHER')
    GROUP BY 1, 2, 3, 4
)
SELECT *, ops * 1.0 / SUM(ops) OVER (PARTITION BY usage_date, resource_account, op_class) AS share
FROM shares
;
```

Make this choice deliberately, and write down which one you picked — it changes every downstream number, and "we excluded `UNATTRIBUTED`" versus "we billed it to the platform team" is the kind of thing a chargeback dispute six months from now will ask you to produce in writing.
