# Cost Allocation for Lake Formation

This section covers how to attribute S3 and KMS cost to the principal that actually caused it, when that access goes through AWS Lake Formation. We have provided sample Amazon Athena queries in [The Allocation Query](allocation-query.md), which join CloudTrail S3 and KMS events to Lake Formation's `GetDataAccess` events to produce a per-principal, per-bucket, per-operation-class count you can price against your own rate card.

## The problem this solves

When a query engine such as Athena, Glue ETL, Redshift Spectrum, or EMR reads a Lake Formation-governed table, Lake Formation vends temporary, scoped credentials and makes the underlying S3 and KMS calls **on the caller's behalf**. In CloudTrail, those calls look like this:

```
userIdentity.arn = arn:aws:sts::111122223333:assumed-role/
                   AWSServiceRoleForLakeFormationDataAccess/AWSLF-00-AT-444455556666-zIm3kHdxcq
```

Every identity field in that event names the account that owns the data and Lake Formation's own service role. The real consumer — the analyst, the job, the account that asked for the data — appears nowhere obvious in the S3 or KMS event itself.

Group the usual way, by caller identity, and the result is useless for billing: **100% of your governed-data cost lands on a single service role**, `AWSServiceRoleForLakeFormationDataAccess`. That tells you nothing about who to charge.

## How the attribution works

Lake Formation logs a `GetDataAccess` event every time it vends credentials, and that event names the real consumer. A session name links the two events together:

```
GetDataAccess (lakeformation.amazonaws.com)
  additionalEventData.lakeFormationRoleSessionName = "AWSLF-00-AT-444455556666-zIm3kHdxcq"
  additionalEventData.lakeFormationPrincipal       = "arn:aws:iam::444455556666:role/DataAnalyst"
                      |
                      |  join on session name
                      v
GetObject (s3.amazonaws.com)
  userIdentity.arn = ".../AWSServiceRoleForLakeFormationDataAccess/AWSLF-00-AT-444455556666-zIm3kHdxcq"
```

The session name is a documented AWS format, not an internal convention — you can parse it reliably:

```
AWSLF-<version>-<engine>-<account-id>-<suffix>
                  |          |
                  |          +-- the account that requested credentials
                  +------------- AT = Athena, GL = Glue ETL,
                                 RE = Redshift Spectrum, NA = EMR Serverless
```

Two consequences follow from this format:

- `additionalEventData.requesterService` comes along for free in the same event, so per-engine cost reporting costs you nothing extra once the join is in place. Note that it is **not** populated for every engine — it is `UNKNOWN` in some cases, where the engine has to be identified from other fields instead, so treat per-engine reporting as partial rather than complete. See the [`GetDataAccess` field reference](../auditing/lake-formation-cloudtrail.md) for the values and the cases where it is `UNKNOWN`.
- The consumer **account** can always be recovered from the session name, even in the cases — covered in [Interpreting and Allocating Cost](interpreting-results.md) — where the consumer **role** is not available in the event.

## Why the credential itself is not a join key

It's tempting to look for a shortcut and join on the vended `accessKeyId` instead of the session name. That path doesn't exist: `GetDataAccess` has `responseElements: null`, so the credential Lake Formation actually vends is never logged anywhere. The session name is the only link between the authorization event and the data events it caused.

## The end-to-end flow

```mermaid
flowchart TD
    A["Query engine<br/>(Athena, Glue, Redshift Spectrum, EMR)"] -->|"1. GetDataAccess"| B["Lake Formation"]
    B -->|"CloudTrail: management event<br/>lakeFormationPrincipal = consumer role<br/>lakeFormationRoleSessionName = AWSLF-..."| C["Management event trail"]
    B -->|"2. Vends scoped credential"| A
    A -->|"3. GetObject / Decrypt<br/>as AWSServiceRoleForLakeFormationDataAccess/AWSLF-..."| D["S3 and KMS"]
    D -->|"CloudTrail: data + management events<br/>userIdentity.arn contains the session name"| E["Data event trail"]
    C -.->|"join on session name"| E
```

## Prerequisites

Before you can run the allocation query, you need two kinds of CloudTrail event flowing into Athena-queryable tables:

| Needed | Event category | Source |
|---|---|---|
| S3 object operations (`GetObject`, `PutObject`, …) | **Data** events | `s3.amazonaws.com` |
| KMS `Decrypt` | **Management** events | `kms.amazonaws.com` |
| Lake Formation `GetDataAccess` | **Management** events | `lakeformation.amazonaws.com` |

!!! warning "Prerequisites, and how they fail silently"

    Each of the first three looks like "no cost," not "misconfigured" — nothing errors, the query just returns a smaller or emptier result than reality.

    1. **S3 object-level logging is off by default.** You must explicitly enable S3 data events for every bucket you want to allocate, or those buckets will never appear in the output.
    2. **A trail can explicitly exclude KMS.** If its event selectors deny `kms.amazonaws.com`, your KMS numbers are silently zero. Check before you trust a trail:
       ```bash
       aws cloudtrail get-event-selectors --trail-name <name>
       # watch for: {"Field":"eventSource","NotEquals":["kms.amazonaws.com"]}
       ```
    3. **A partition-projection range that misses a region or year returns zero rows, not an error.** Athena will not tell you a projected partition is out of range — it just has nothing to scan there.
    4. **The queries expect two Athena tables over CloudTrail** — one for S3 **data** events, one for KMS and Lake Formation **management** events. These can be the same underlying trail; the queries filter on `eventsource`, so nothing is double counted. Both tables need `region`, `year`, `month`, `day` partition columns, because the partition-pruning idiom the queries rely on depends on them. This page intentionally does not include the table DDL — set the tables up following the [Athena CloudTrail query documentation](https://docs.aws.amazon.com/athena/latest/ug/cloudtrail-logs.html), then point the queries at your tables as described in [The Allocation Query](allocation-query.md).
    5. **For an organization trail, the `AWSLogs/<account>/` path segment is the *member* account, not the management account.** You need one table — or one additional projected partition — per member account you want to allocate.

Lake Formation's own CloudTrail event anatomy — the full `GetDataAccess` field reference, including the engine-specific shapes for Athena, Glue, Redshift, and EMR — is covered in [Lake Formation CloudTrail Events](../auditing/lake-formation-cloudtrail.md) in the Auditing section. This page assumes that structure rather than restating it.

## In this section

- [The Allocation Query](allocation-query.md) — the Athena query that joins S3 and KMS CloudTrail events to Lake Formation's `GetDataAccess` events, its output columns, and the pitfalls that cost real debugging time.
- [Interpreting and Allocating Cost](interpreting-results.md) — the health checks that validate the join, cross-account attribution grain, KMS fairness with S3 Bucket Keys, and turning operation counts into a chargeback.
