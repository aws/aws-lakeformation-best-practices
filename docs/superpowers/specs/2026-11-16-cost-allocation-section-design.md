# Design: Cost Allocation Section for Lake Formation Best Practices

**Date:** 2026-11-16
**Status:** Approved (pending spec review)

## Goal

Add a new top-level **Cost Allocation** section to the AWS Lake Formation Best
Practices mkdocs site. The section teaches readers how to attribute Amazon S3
request and AWS KMS `Decrypt` costs to the IAM principal that actually caused
them, for data accessed through Lake Formation, and how to turn those raw
operation counts into a defensible chargeback.

The core problem the section solves: when a query engine reads a Lake
Formation-governed table, Lake Formation vends temporary credentials and makes
the S3 and KMS calls on the caller's behalf. Every identity field in the
resulting CloudTrail events names Lake Formation's own service role, so
`GROUP BY userIdentity.arn` puts 100% of governed-data cost on
`AWSServiceRoleForLakeFormationDataAccess` and tells you nothing about who to
bill.

## Context

### Repository conventions

- mkdocs (Material theme), `docs_dir: content`. See `.claude/CLAUDE.md`.
- Each top-level topic is `content/<topic>/` with an `overview.md` plus topic
  pages, wired into `nav:` in `mkdocs.yml` and listed in `content/index.md`.
- Folder names use hyphens (`lf-tags`, `data-sharing`,
  `advanced-access-control-patterns`). The folder name becomes the URL path.
- SQL is inlined in the markdown page. There is no `artifacts/` directory
  anywhere in `content/` — the existing Auditing section embeds full Athena
  queries directly in `content/auditing/querying-audit-data.md`.
- Verification is `poetry run mkdocs build --strict` exiting 0.
- Scrubbing placeholders are fixed and already used consistently across
  `content/`: account `111122223333` (second account `444455556666`), bucket
  `amzn-s3-demo-bucket`, access key `AKIAIOSFODNN7EXAMPLE`. Region `us-east-1`
  is kept as-is.

### Source material

Three files plus a README currently sitting at
`content/cost_allocation/artifacts/cost_alloc/`:

| File | Lines | Fate |
|---|---|---|
| `README.md` | 546 | Source for all prose. Deleted. |
| `s3_kms_cost_allocation.sql` | 239 | Inlined into `allocation-query.md`. Deleted. |
| `health_checks.sql` | 134 | Inlined into `interpreting-results.md`. Deleted. |
| `ddl_cloudtrail_tables.sql` | 115 | **Dropped entirely.** Deleted. |

The whole `artifacts/` tree is removed. Nothing under `content/` survives
except the three new markdown pages.

### Relationship to the existing Auditing section

`content/auditing/` already documents the `GetDataAccess` event, the `AWSLF-`
session-name join, and the choice between CloudTrail S3 data events and S3
server access logs. That is the same plumbing this section depends on.

**This section links to Auditing for the event anatomy rather than restating
it.** Cost Allocation covers what Auditing does not: attribution to a billable
principal, priced operation classes, and the conversion to money.

## Decisions

Recorded with rationale, because each one was considered and the alternative
rejected.

| Decision | Rationale |
|---|---|
| New top-level section, not a subsection of Auditing | Chargeback is a distinct reader goal (FinOps / platform owner) from compliance auditing, and deserves a discoverable home. |
| Scope limited to S3 + KMS CloudTrail attribution | Only this is validated. The overview is framed so other cost topics can be added later without restructuring. |
| Guidance-first prose with a runnable reference query | Matches the rest of the guide. Readers will take the query and run it, so it must be complete and copyable. |
| DDL dropped | Boilerplate CloudTrail-in-Athena setup, documented elsewhere by AWS, and the most environment-specific part. The *prerequisites* survive as a callout because several of them fail silently. |
| Find/replace occurrence-count tables dropped | Artifacts of shipping three loose files. Meaningless once the SQL is inline. |
| Three pages | Deliberately tight. Most readers want the query. |
| Counts-to-cost as a tail section on `interpreting-results.md`, not a 4th page | Chosen to hold the section at three pages. Revisit if that page becomes unwieldy. |
| Internal measurements removed | Numbers from one validation environment read as universal ratios. The advice they supported is kept; the numbers are replaced by a general validation statement plus an explicit "sample query, test before billing" caveat. |
| Validation status reframed as reader verification steps | "We never tested this" becomes "verify this before trusting the output." Keeps every caveat actionable without publishing an internal test log. |
| `.claude/CLAUDE.md`'s `artifacts/` guidance is superseded here | CLAUDE.md states that runnable SQL lives in `content/<topic>/artifacts/<name>/` and is linked from the prose. That line was written by generalising from the `cost_alloc/` staging folder this spec deletes; it was never an established repo convention. The only comparable precedent is the Auditing section, which inlines full Athena queries directly in the page, and after this work no `artifacts/` directory exists under `content/` at all. **CLAUDE.md should be corrected separately** — an author following it literally would keep `artifacts/` and link out, the opposite of this spec. |

## Structure

```
content/cost-allocation/
  overview.md               # The problem, the mechanism, prerequisites
  allocation-query.md       # The query, output reference, support matrix, pitfalls
  interpreting-results.md   # Health checks, grain, KMS fairness, counts to cost
```

Note the folder is `cost-allocation` (hyphen), not the `cost_allocation`
(underscore) currently on disk.

Nav placement in `mkdocs.yml`: a new top-level block **after** `Auditing`,
making it the last section. It reads as the natural follow-on from the
CloudTrail material Auditing establishes.

```yaml
  - 'Cost Allocation':
    - 'Overview': 'cost-allocation/overview.md'
    - 'Allocation Query': 'cost-allocation/allocation-query.md'
    - 'Interpreting and Allocating Cost': 'cost-allocation/interpreting-results.md'
```

The third nav label is deliberately broader than the filename so the pricing
content is discoverable from the sidebar.

`content/index.md` gains one bullet in its topic list.

## Page specifications

### `overview.md`

1. **The problem.** Lake Formation vends credentials and acts on the caller's
   behalf; all identity fields name the service role. Show the
   `AWSServiceRoleForLakeFormationDataAccess` ARN form. State the consequence:
   group by caller identity and all governed-data cost lands on one service
   role.
2. **How attribution works.** `GetDataAccess` names the real consumer. The
   session name links the two events. Document the format contract:
   `AWSLF-<version>-<engine>-<account-id>-<suffix>`, with engine codes
   (`AT` Athena, `GL` Glue ETL, `RE` Redshift Spectrum, `NA` EMR Serverless).
   Two consequences: `requesterService` comes along free so per-engine cost is
   available, and the consumer *account* is always recoverable from the session
   name even when the consumer *role* is not.
3. **Why not join on the credential.** `GetDataAccess` has
   `responseElements: null`, so the vended `accessKeyId` is never logged. There
   is no usable join on it.
4. **One mermaid diagram** of the two-event join.
5. **Prerequisites admonition.** Three CloudTrail requirements and the two
   Athena tables. Emphasise the silent-failure modes:
   - S3 object-level logging is **off by default**.
   - A trail can exclude `kms.amazonaws.com` in its event selectors; show the
     `aws cloudtrail get-event-selectors` check and the `NotEquals` pattern to
     watch for.
   - A partition-projection range that misses a region or year returns **zero
     rows, not an error** — which looks like "no cost" rather than
     "misconfigured".
   - The query expects two tables (S3 data events; KMS + Lake Formation
     management events, possibly the same trail) with `region`, `year`,
     `month`, `day` partition columns, because the pruning idiom depends on
     them.
   - Organization trails: the `AWSLogs/<account>/` segment is the *member*
     account, so one table or projected partition per member account.
6. **Cross-link** to `content/auditing/` for the full `GetDataAccess` event
   anatomy.
7. **Closing "In this section" page map** linking to `allocation-query.md` and
   `interpreting-results.md` with a one-line description of each. Only
   `content/auditing/overview.md` currently does this, so it is not a
   repo-wide rule — but Auditing is the section this one mirrors, and the two
   will sit adjacent in the nav.

### `allocation-query.md`

1. **What to edit before running.** Table names, date window, region, and why
   the Lake Formation lookback window starts one day earlier (credentials
   vended shortly before the window are still in use inside it).
2. **The query**, inlined in full with its existing inline comments preserved.
3. **Output reference.** The 15 columns in output order, with the note that
   columns 1-11 are the grain, 12-14 are additive, and 15 is a sample.
   `usage_date` is a UTC day; billing on local days produces a boundary
   off-by-one.
4. **`op_class` table.** The five values and what each covers. Explain that
   `op_class` is **exhaustive**, so `SUM(ops) GROUP BY op_class` is a complete
   non-overlapping invoice basis, and that `S3_UNCLASSIFIED` is a deliberate
   tripwire — without it an unrecognised S3 API would be priced as whatever the
   `ELSE` branch picked.
5. **`principal_grain` table.** Six values. `ACCOUNT` is a deliberate
   degradation, not a failure: account-level chargeback is still actionable.
   Only `UNKNOWN` is cost you cannot assign.
6. **Example output table** with the seven annotated rows, and the explanation
   of what each row demonstrates.
7. **Why long-and-narrow, not one wide row per principal.** The wide shape is a
   lossy projection: any operation outside the named tier columns still counts
   toward a row total but belongs to no priced column, so invoicing from it
   silently under-bills. Pivot downstream instead.
8. **What this supports and what it doesn't.**
   - Supported and validated: same-account Lake Formation attribution,
     cross-account in both `ACCOUNT` and `ROLE` grain, `DIRECT` non-Lake
     Formation access, anonymous and non-numeric account IDs, duplicate-delivery
     dedupe.
   - Verify before relying on it: multi-day windows and the lookback boundary;
     op classes beyond the common read paths (delete, multipart and
     `SelectObjectContent` branches); Multi-Dialect View traffic, where `is_mdv`
     is an untested guard that tags rather than drops; engines other than
     Athena.
   - Deliberately out of scope: `GenerateDataKey` (the write path), which bills
     the same as `Decrypt` and can be more numerous; and non-S3 `Decrypt` calls,
     excluded by filtering on `encryptionContext."aws:s3:arn"` because
     unrelated KMS traffic such as Glue Data Catalog encryption otherwise
     dominates the result.
   - An explicit caveat that this is a sample query, validated across several
     accounts including cross-account cases, and that it must be tested against
     the reader's own data before anyone bills from it.
9. **SQL pitfalls.**
   - Athena rejects the dotted JSONPath for `aws:s3:arn` because the key
     contains colons. Show the failing and working forms.
   - `userIdentity.accountid` can be the literal string `anonymous`, so every
     account comparison requires both sides to match `^[0-9]{12}$` first.
   - CloudTrail delivery is at-least-once; every count uses
     `count(DISTINCT eventid)`, never `count(*)`.
   - The `resources` array order is not guaranteed; select the bucket by
     resource **type**, never by array index.
   - Partition pruning is mandatory for **cost and correctness**. Show the
     pruning and non-pruning forms. A long scan can race a trail bucket's
     lifecycle expiration and fail outright with
     `HIVE_CURSOR_ERROR ... NoSuchKey (404)` — Athena lists the object,
     lifecycle deletes it, the read fails. Full scans are flaky by
     construction, not merely slow.

### `interpreting-results.md`

Ordered as a reader journey: validate, then understand the limits, then price.

1. **Health checks.** There are **seven** checks, not six — the numbering in
   `health_checks.sql` runs E1, E1b, E2, E3, E4, E5, E6, and the `E1b` suffix
   makes "E1-E6" undercount. Four are gates that must return zero rows (E1,
   E1b, E4, E6); three are informational (E2, E3, E5). Table stating what a
   non-zero result means for each, then full SQL for all seven behind a
   collapsible `pymdownx.details` block.
   Include the warning that a broken filter returns zero rows while Athena
   still reports SUCCEEDED — zero rows is the *pass* condition for the gates,
   so "it ran" is not evidence it worked; confirm E3 and E5 return non-zero
   volume to prove the tables and date window match real data.
   State explicitly that **E6's `NOT IN` list and the `op_class` `CASE`
   expression must be kept in sync**, or E6 stops detecting unmapped APIs.
2. **Before you trust this in a new account.** Confirm `GetDataAccess` rows
   carry `additionalEventData.lakeFormationRoleSessionName`; confirm S3 events
   carry a matching session name in `userIdentity.arn`; know that **E1b** is the
   check that fires if those field names ever change.
3. **Cross-account attribution grain.** The field-by-field table of
   same-account vs cross-account `GetDataAccess`. By default the consumer role
   is absent and attribution degrades to `account:<id>` at `ACCOUNT` grain with
   `attribution_path = LAKE_FORMATION_VENDED_EXTERNAL` — explicit in the output,
   not silent. Then `TrustedResourceOwners`:
   - The direction is counterintuitive: the data **consumer** opts in by naming
     the data **owner**. The owner cannot enable it for itself.
   - Console path and the `PutDataLakeSettings` field.
   - Warning admonition: `put-data-lake-settings` replaces the entire settings
     object. Read current settings, change one field, write the whole thing
     back, or silently drop `DataLakeAdmins`.
   - Once opted in, the queries resolve to `ROLE` grain with no query changes;
     `principal_grain` flipping from `ACCOUNT` to `ROLE` is the signal it took
     effect.
   - During rollout the same consumer appears as two rows. Reconcile on
     `caller_account`, identical in both, not on `principal`.
   - If you cannot opt in: resource-link access logs two events in the consumer
     account, and the resource-link event carries the principal ARN even without
     the opt-in. It is not copied to the owner account, so this only helps if
     you centralise consumer-side trails.
4. **KMS and S3 Bucket Keys.** `Decrypt` is attributable per principal even
   with Bucket Keys enabled — Bucket Keys reduce the number of KMS calls, they
   do not anonymise them. E2 reports the account-wide decrypts-per-GET ratio,
   which tells you which mode you are in.
   Then the fairness caveat: with Bucket Keys on, one session's `Decrypt` warms
   a cache later readers use for free. The per-principal count is exact as "who
   called KMS" but **not** proportional to how much each principal read —
   whoever reads first subsidises whoever reads next. The query reports measured
   calls and nothing else. If policy requires KMS to follow read volume, that is
   a different model: redistribute the per-bucket `KMS_DECRYPT` total across
   principals by their share of `S3_TIER2_GET_SELECT_OTHER` on that bucket,
   label it as modelled rather than measured, and **replace** the
   `KMS_DECRYPT` rows rather than adding to them.
   Also note bucket coverage is asymmetric: the KMS half picks up any bucket
   appearing in an encryption context, while the S3 half only covers buckets
   whose data events are in the trail. A bucket can legitimately show
   `KMS_DECRYPT` rows and no S3 rows. Filtering to specific buckets requires
   filtering **both** halves of the `events` CTE.
5. **From counts to cost.** The query emits unpriced counts; this is how they
   become a chargeback. Two methods, each with a worked query against the Cost
   and Usage Report.

   **Prerequisites.** CUR (or Data Exports CUR 2.0) queryable in Athena.
   Columns relied on: `line_item_usage_start_date`,
   `line_item_usage_account_id`, `line_item_product_code`,
   `line_item_usage_type`, `line_item_operation`, `line_item_resource_id`,
   `line_item_usage_amount`, `line_item_unblended_cost`, and
   `bill_billing_period_start_date` for pruning.

   **Resource IDs must be enabled in the CUR** for any bucket-level join.
   Without them `line_item_resource_id` is empty and apportionment can only
   reach account x usage type x day grain — still useful, but the `bucket_name`
   column in the allocation output cannot be priced individually. State this
   fork explicitly; do not assume resource IDs are on.

   **Query matrix.** Both methods x both resource-ID paths = **four** queries.
   Lead with the resource-IDs-enabled variant in each method, since it is the
   better answer, and follow with the degraded account-grain variant. Resource
   IDs are off by default and materially increase CUR size, so a substantial
   share of readers will need the degraded path.

   **CUR flavor is deliberately *not* a fourth axis.** The columns these
   queries touch are all `line_item_*` plus
   `bill_billing_period_start_date`, which are believed identical between
   legacy CUR and CUR 2.0 (Data Exports). The schemas diverge where CUR 2.0
   collapses `product_*` into a `product` struct and `resource_tags_*` into a
   map — neither of which these queries read, since region is taken from the
   usage-type prefix. So: write one query set and add a short column-
   translation note for CUR 2.0 rather than duplicating all four queries.

   **OPEN — verify before writing.** This rests on an unverified assumption
   about the CUR 2.0 schema. Confirm against a real column list
   (`SHOW COLUMNS FROM <cur_table>`) for both flavors. If any column above
   differs in name or type, write the second full query set instead, which was
   the original instruction.

   **`op_class` to CUR mapping.** This is the payoff for making `op_class`
   align with request pricing classes — no regrouping is needed:

   | `op_class` | `line_item_product_code` | `line_item_usage_type` suffix |
   |---|---|---|
   | `S3_TIER1_PUT_COPY_POST_LIST` | `AmazonS3` | `-Requests-Tier1` |
   | `S3_TIER2_GET_SELECT_OTHER` | `AmazonS3` | `-Requests-Tier2` |
   | `S3_DELETE_FREE` | n/a | No request charge; excluded from both methods |
   | `KMS_DECRYPT` | `awskms` | `-KMS-Requests` |

   **Correct a likely misreading.** Tier1 and Tier2 are request *classes*, not
   graduated volume tiers — S3 request pricing is a flat rate per 1,000
   requests, so higher volume does not reach a cheaper tier. The page must not
   imply otherwise. Relatedly, `line_item_usage_amount` for request line items
   is the raw request *count*, not thousands, so
   `unblended_cost / usage_amount` yields cost per request directly and the
   per-1,000 arithmetic never appears.

   - **Rate-based.** Derive an effective unit cost per `op_class` per day from
     CUR (`SUM(line_item_unblended_cost) / NULLIF(SUM(line_item_usage_amount),0)`)
     and multiply the allocation query's `ops` by it. Deriving the rate rather
     than hardcoding a rate card means discounts and private pricing are
     already reflected. Transparent and per-unit auditable: a team can check
     its own bill.
     It will not reconcile penny-for-penny with the invoice. Accurate reasons
     to give — **not** volume tiering:
     - requests against buckets whose data events are not in the trail
     - the free tier
     - bucket-level and other operations that carry no request charge
     - choice of `unblended` vs `blended` vs amortized cost under
       Savings Plans or Reserved pricing
     - usage-type prefixes are region-coded (`USE1-`, `USW2-`) rather than
       region names, so a prefix-to-region mapping mistake silently drops rows
   - **Proportional.** Take the actual billed amount from CUR and distribute it
     by each principal's share of ops, using a window function over the
     matching grain:
     `ops * 1.0 / SUM(ops) OVER (PARTITION BY usage_date, op_class, ...)`.
     Reconciles to the invoice exactly by construction — include a verification
     query asserting that allocated cost re-sums to the CUR total per
     `usage_date x op_class`. The cost is that a principal's dollar figure moves
     when other principals' volume moves: the same workload bills differently
     next month, which is what gets disputed.
   - **The apportionment grain trap**, applying to both methods: the join key
     and the window `PARTITION BY` must include every dimension price varies
     on — day, `op_class`, region, and payer account (plus bucket only if
     resource IDs are enabled). Apportion globally and Tier-1 pricing is
     smeared across Tier-2 volume.
   - **KMS cannot be joined to a bucket through CUR.** For KMS line items
     `line_item_resource_id` is the **KMS key ARN**, not the bucket, so KMS cost
     apportions at key x day grain against `KMS_DECRYPT` counts. Per-bucket KMS
     cost requires mapping keys to buckets yourself from bucket default
     encryption settings — and a key shared across buckets makes even that an
     apportionment rather than a measurement. Say so rather than implying the
     S3 join generalises.
   - **The unattributed-share policy call.** Either method forces a decision
     about `UNATTRIBUTED` and `ACCOUNT`-grain volume, and the two options
     differ materially in the SQL:
     - *Exclude* it from the denominator and its cost is silently redistributed
       onto named principals, inflating their bills.
     - *Include* it and it gets its own line the platform team absorbs.
     Show both, state that the choice must be deliberate, and note that E3
     tells you how large the share is before you choose.

## Porting rules for the SQL

- **Drop the file header blocks.** `s3_kms_cost_allocation.sql` lines 1-28 and
  `health_checks.sql` lines 1-20 are file-handoff mechanics — file ordering,
  find/replace instructions, `see README.md`. Their content is redistributed
  into prose.
- **Keep the inline comments.** The comments inside the SQL body explain
  non-obvious choices at the point of use and are doing real teaching work.
- **Rewrite cross-references.** Comments saying "see README" must name the new
  page instead.

### Defects in the source artifacts to fix while porting

1. `health_checks.sql` E3 says "Compare against Query D's principal column".
   `Query D` does not exist — stale reference from an earlier draft.
2. E6's `NOT IN` list is a hand-copy of the `op_class` `CASE` list in the
   allocation query. Nothing currently states they must stay in sync. The spec
   requires this be stated where both appear.
3. Both file headers cross-reference `README.md`, which will not exist.
4. The `distinct_sessions` comment in the allocation query cites specific
   measured counts; per the measurements decision these are removed while the
   reasoning (do not use `accesskeyid`, because S3 re-derives a credential per
   KMS request) is kept.

## Editorial rules

- Apply the repository scrubbing placeholders. Verify no real account IDs,
  bucket names, role names, or session suffixes survive. Normalise buckets to
  `amzn-s3-demo-bucket`. Keep `us-east-1`.
- Remove all measurements taken from the validation environment. Replace with a
  general statement that the approach was validated across several accounts
  including cross-account cases, plus the "sample query, test before billing"
  caveat.
- Keep the advice those measurements supported — filter on encryption context,
  prune partitions, dedupe by `eventid`, do not use `accesskeyid` for session
  counting.
- Use admonitions for the silent-failure and destructive-action warnings:
  prerequisites, `put-data-lake-settings` overwrite, zero-rows-is-not-success.
- Second person, imperative, matching existing pages.

## Files changed

| Path | Change |
|---|---|
| `content/cost-allocation/overview.md` | New |
| `content/cost-allocation/allocation-query.md` | New |
| `content/cost-allocation/interpreting-results.md` | New |
| `content/cost_allocation/` | Deleted, including the whole `artifacts/` tree |
| `mkdocs.yml` | New top-level nav block after `Auditing` |
| `content/index.md` | One bullet added to the topic list |

## Verification

- `poetry run mkdocs build --strict` exits 0. `--strict` turns broken internal
  links and nav warnings into errors, so it validates the cross-links to
  `content/auditing/` and the new nav entries.
- No file remains under `content/cost_allocation/` or any `artifacts/`
  directory.
- Grep the new pages for leftover real identifiers and for `README.md`
  references.
- Read-through in `poetry run mkdocs serve`, confirming the mermaid diagram
  renders and the collapsible health-check block expands.

## Out of scope

- Lake Formation's own pricing, Glue Data Catalog request costs, storage costs,
  engine costs, and cost-aware design guidance. The overview is framed so these
  can be added later.
- `GenerateDataKey` / KMS write-path attribution.
- A modelled read-share KMS allocation. Described as an option the reader can
  build; not provided.
- Multi-Dialect View cost allocation, which needs different handling.

## Deferred, deliberately

- **`count(DISTINCT eventid)` deduplication.** Kept as-is for now. Raised
  2026-11-16: the dedupe defends against CloudTrail's at-least-once delivery,
  but AWS publishes no duplicate rate and the observed rate is likely to be
  very low. Repo owner's call: keep it, revisit later, and measure first by
  running **E5** against a long-running production trail.
  If it is revisited, the better change is **not** dropping the dedupe but
  moving it earlier: deduplicate on `eventid` in the `events` or `attributed`
  CTE via a `row_number()` filter, so the final aggregate becomes `count(*)`
  and `count_if(...)`. That cuts three distinct aggregates over two keys down
  to one — cheaper *and* still exact. `distinct_sessions` needs its distinct
  regardless, since it counts sessions rather than deduplicating.
  Note the dedupe also neutralises non-CloudTrail duplicate sources — an
  overlapping table `LOCATION`, an org trail and a per-account trail writing
  to the same prefix, re-delivered or copied log files — which duplicate
  wholesale rather than at a long-tail rate.

## Open items to tune after the first draft

- **Blocking for the counts-to-cost section only:** confirm the CUR 2.0 column
  list matches legacy CUR for the `line_item_*` columns these queries use. If
  not, write a second full query set. Everything else in the spec can be
  written without this.
- Whether the counts-to-cost material outgrows its tail-section placement and
  should become a fourth page. It has grown since that decision was made: four
  queries, a CUR mapping table, and the KMS join limitation.
- Whether the example-output table is clearer as-is or trimmed to fewer rows.
