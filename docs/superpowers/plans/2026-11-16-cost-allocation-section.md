# Cost Allocation Section Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a new top-level "Cost Allocation" section (three mkdocs pages) to the Lake Formation Best Practices site, teaching readers to attribute S3 request and KMS `Decrypt` cost to the IAM principal that caused it, and to turn the resulting counts into a chargeback.

**Architecture:** Three prose markdown pages under `content/cost-allocation/`, following the existing folder+overview convention. All SQL is inlined in the pages (the repo's actual convention — see the Auditing section), ported from three loose artifact files that are deleted at the end. Wired into `mkdocs.yml` nav after the `Auditing` block and linked from `content/index.md`.

**Tech Stack:** mkdocs 1.6 + mkdocs-material, managed by poetry. Verification is `poetry run mkdocs build --strict` plus manual scrub and content checks.

**Spec:** `docs/superpowers/specs/2026-11-16-cost-allocation-section-design.md`

---

## Conventions For Every Task

- **Verification command** (the "test"): `poetry run mkdocs build --strict` must exit 0. `--strict` turns broken internal links and nav warnings into errors, so it is the failing/passing signal. Benign output to ignore: an mkdocs-material 2.0 deprecation banner, and `INFO` lines about files not in `nav`.
- **Read the spec section for the page before writing it.** The spec carries the full content outline, including wording-level decisions. This plan does not repeat it.
- **Source material** lives at `content/cost_allocation/artifacts/cost_alloc/` (note: underscore) until Task 10 deletes it. Port from there; do not invent SQL.
- **Scrubbing placeholders** (already used throughout the sources — verify, do not re-derive): account `111122223333`, second account `444455556666`, bucket `amzn-s3-demo-bucket`, access key `AKIAIOSFODNN7EXAMPLE`. Keep `us-east-1` as-is.
- **Remove all measurements** taken from the validation environment (percentages, GB figures, timings, call counts). Keep the advice they supported. Replace with: validated across several accounts including cross-account cases, and an explicit "this is a sample query — test it against your own data before billing from it" caveat.
- **Inclusive language:** `allowlist`/`denylist`, `primary`/`replica`.
- **Commit after every task.** Message style matches the repo: imperative, no prefix tags.

## Public doc links to use

Verify each resolves before including it:

- Lake Formation CloudTrail logging: `https://docs.aws.amazon.com/lake-formation/latest/dg/logging-using-cloudtrail.html`
- `PutDataLakeSettings` / `TrustedResourceOwners`: `https://docs.aws.amazon.com/lake-formation/latest/APIReference/API_PutDataLakeSettings.html`
- Cross-account CloudTrail in Lake Formation: `https://docs.aws.amazon.com/lake-formation/latest/dg/cross-account-logging.html`
- CloudTrail S3 data events: `https://docs.aws.amazon.com/AmazonS3/latest/userguide/enable-cloudtrail-logging-for-s3.html`
- CloudTrail advanced event selectors: `https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-data-events-with-advanced-event-selectors.html`
- Athena CloudTrail table setup: `https://docs.aws.amazon.com/athena/latest/ug/cloudtrail-logs.html`
- Athena partition projection: `https://docs.aws.amazon.com/athena/latest/ug/partition-projection.html`
- S3 Bucket Keys: `https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-key.html`
- S3 request pricing: `https://aws.amazon.com/s3/pricing/`
- Cost and Usage Report: `https://docs.aws.amazon.com/cur/latest/userguide/what-is-cur.html`
- CUR resource IDs: `https://docs.aws.amazon.com/cur/latest/userguide/enabling-resource-ids.html`

---

## Task 1: Scaffold folder, nav, and index link

Get three empty-but-valid pages building strict-clean before writing prose. Locks in structure and gives every later task a passing baseline.

**Files:**
- Create: `content/cost-allocation/overview.md`
- Create: `content/cost-allocation/allocation-query.md`
- Create: `content/cost-allocation/interpreting-results.md`
- Modify: `mkdocs.yml`
- Modify: `content/index.md`

- [ ] **Step 1: Create the three pages with a minimal H1 + one-line intro**

Note the folder is `cost-allocation` with a **hyphen**. The existing `content/cost_allocation/` (underscore) is a staging folder deleted in Task 10 — do not reuse it.

```markdown
# Cost Allocation for Lake Formation

Attributing S3 and KMS cost to the principals that caused it. *(content added in later tasks)*
```

Other two H1s: `# The Allocation Query`, `# Interpreting and Allocating Cost`.

- [ ] **Step 2: Add the nav block to `mkdocs.yml`**

Insert directly after the `Auditing` block's last child (`auditing/querying-audit-data.md`) and before `markdown_extensions:`. Match surrounding indentation exactly — top-level at 2 spaces under `nav:`, children at 4.

```yaml
  - 'Cost Allocation':
    - 'Overview': 'cost-allocation/overview.md'
    - 'Allocation Query': 'cost-allocation/allocation-query.md'
    - 'Interpreting and Allocating Cost': 'cost-allocation/interpreting-results.md'
```

- [ ] **Step 3: Add the topic bullet to `content/index.md`**

Append to the bulleted topic list:

```markdown
- [Best Practices for allocating S3 and KMS cost to Lake Formation consumers](cost-allocation/overview.md)
```

- [ ] **Step 4: Verify strict build passes**

Run: `poetry run mkdocs build --strict`
Expected: exit 0. Confirms all three pages resolve in nav and the index link is valid.

- [ ] **Step 5: Commit**

```bash
git add mkdocs.yml content/index.md content/cost-allocation/
git commit -m "Scaffold Cost Allocation section: pages, nav, index link"
```

---

## Task 2: Write `overview.md`

**Spec:** "Page specifications → `overview.md`", items 1-7.

**Files:**
- Modify: `content/cost-allocation/overview.md`

- [ ] **Step 1: Write the problem statement**

Lake Formation vends credentials and makes the S3/KMS calls on the caller's behalf, so every identity field names Lake Formation's service role. Show the ARN form (from the source README):

```
userIdentity.arn = arn:aws:sts::111122223333:assumed-role/
                   AWSServiceRoleForLakeFormationDataAccess/AWSLF-00-AT-444455556666-zIm3kHdxcq
```

State the consequence plainly: group by caller identity and 100% of governed-data cost lands on one service role.

- [ ] **Step 2: Write the attribution mechanism**

`GetDataAccess` names the real consumer; the session name joins the two events. Document the format contract and engine codes:

```
AWSLF-<version>-<engine>-<account-id>-<suffix>
                  |          |
                  |          +-- the account that requested credentials
                  +------------- AT = Athena, GL = Glue ETL,
                                 RE = Redshift Spectrum, NA = EMR Serverless
```

Two consequences: `requesterService` comes along free so per-engine cost is available; the consumer *account* is always recoverable from the session name even when the consumer *role* is not.

- [ ] **Step 3: Note why the credential is not a join key**

`GetDataAccess` has `responseElements: null`, so the vended `accessKeyId` is never logged. There is no usable join on it.

- [ ] **Step 4: Add the mermaid diagram**

```mermaid
flowchart TD
    A["Query engine<br/>(Athena, Glue, Redshift Spectrum, EMR)"] -->|"1. GetDataAccess"| B["Lake Formation"]
    B -->|"CloudTrail: management event<br/>lakeFormationPrincipal = consumer role<br/>lakeFormationRoleSessionName = AWSLF-..."| C["Management event trail"]
    B -->|"2. Vends scoped credential"| A
    A -->|"3. GetObject / Decrypt<br/>as AWSServiceRoleForLakeFormationDataAccess/AWSLF-..."| D["S3 and KMS"]
    D -->|"CloudTrail: data + management events<br/>userIdentity.arn contains the session name"| E["Data event trail"]
    C -.->|"join on session name"| E
```

- [ ] **Step 5: Add the prerequisites admonition**

Use `!!! warning`. Cover all five points from the spec, emphasising that the first three fail **silently**:

1. S3 object-level logging is off by default.
2. A trail can exclude `kms.amazonaws.com`. Include the check and the pattern to watch for:
   ```bash
   aws cloudtrail get-event-selectors --trail-name <name>
   # watch for: {"Field":"eventSource","NotEquals":["kms.amazonaws.com"]}
   ```
3. A partition-projection range missing a region or year returns **zero rows, not an error** — which reads as "no cost" rather than "misconfigured".
4. The queries expect two Athena tables (S3 data events; KMS + Lake Formation management events, possibly the same trail) with `region`, `year`, `month`, `day` partition columns, because the pruning idiom depends on them. Do **not** include DDL — link to the Athena CloudTrail setup doc.
5. Organization trails: the `AWSLogs/<account>/` segment is the *member* account, so one table or projected partition per member account.

- [ ] **Step 6: Cross-link to Auditing and add the "In this section" map**

Link to `../auditing/lake-formation-cloudtrail.md` for the full `GetDataAccess` event anatomy rather than restating it. Close with an "In this section" map linking `allocation-query.md` and `interpreting-results.md` with a one-line description each, matching `content/auditing/overview.md`.

- [ ] **Step 7: Verify and commit**

Run: `poetry run mkdocs build --strict`
Expected: exit 0. Confirms the relative link into `../auditing/` resolves.

```bash
git add content/cost-allocation/overview.md
git commit -m "Add Cost Allocation overview page"
```

---

## Task 3: Write the query and edit-before-running guidance in `allocation-query.md`

**Spec:** "Page specifications → `allocation-query.md`", items 1-2.

**Files:**
- Modify: `content/cost-allocation/allocation-query.md`
- Read: `content/cost_allocation/artifacts/cost_alloc/s3_kms_cost_allocation.sql`

- [ ] **Step 1: Write the "before you run this" guidance**

Four things to change: the two table names, the date window, the region, and the Lake Formation lookback date. Explain the lookback: the Lake Formation CTE scans one day further back than the fact tables because credentials vended shortly before the window are still in use inside it, and without the wider window those sessions do not resolve. Set it to window start minus one day.

Do **not** reproduce the find/replace occurrence-count tables — they were artifacts of shipping loose files.

- [ ] **Step 2: Inline the query**

Copy `s3_kms_cost_allocation.sql` lines 51-239 (the SQL body, starting at `WITH lf_sessions AS (`) into a ```sql fenced block. Drop lines 1-28 and 31-49 (the file header and the op_class preamble) — their content is redistributed into prose in Task 4.

Keep every inline comment inside the SQL body. They explain non-obvious choices at the point of use.

Three edits while porting:
- Rewrite the **two** `README` cross-references in the SQL body — line 55 (`See README "Cross-account".`) and line 136 (`see README "Gotchas".`) — to name the relevant page section instead. The file's other two README references (lines 4 and 13) are in the header this step already drops. The `-- PRUNE` comments contain no cross-reference.
- In the `distinct_sessions` comment, keep the reasoning (do not use `accesskeyid`, because S3 re-derives a credential per KMS request) but **delete the specific measured counts**.
- Change the `is_mdv` comment from `UNVALIDATED guard` to wording consistent with the support matrix in Task 5 (tags rather than drops; untested).

- [ ] **Step 3: Verify and commit**

Run: `poetry run mkdocs build --strict`
Expected: exit 0.

```bash
git add content/cost-allocation/allocation-query.md
git commit -m "Add allocation query to Cost Allocation section"
```

---

## Task 4: Write the output reference in `allocation-query.md`

**Spec:** "Page specifications → `allocation-query.md`", items 3-7.

**Files:**
- Modify: `content/cost-allocation/allocation-query.md`
- Read: `content/cost_allocation/artifacts/cost_alloc/README.md` (sections "Example output", "`op_class` values", "Output columns", "`principal_grain`", "Why one table and not a per-principal summary")

- [ ] **Step 1: Port the 15-column output table**

Columns in output order, with the note that 1-11 form the grain, 12-14 are additive measures, and 15 is a sample and not aggregatable. Include the UTC caveat: `usage_date` is a UTC day, so billing on local days produces a boundary off-by-one.

- [ ] **Step 2: Port the `op_class` table and its rationale**

Five values. Then explain that `op_class` is **exhaustive** — every S3 and KMS event lands in exactly one class and each class maps to a single price, so `SUM(ops) GROUP BY op_class` is a complete, non-overlapping invoice basis. Then why `S3_UNCLASSIFIED` exists: without it an unrecognised S3 API would fall into whichever class the `ELSE` picked and be priced as something it is not — a new *write* API priced as a cheap read. Routing it to an unpriced class turns silent mispricing into a visible check.

- [ ] **Step 3: Port the `principal_grain` table**

Six values. Then: `ACCOUNT` is a deliberate degradation, not a failure — account-level chargeback is still actionable. Only `UNKNOWN` is cost you cannot assign.

- [ ] **Step 4: Port the example output table**

The seven-row table and the six numbered explanations of what each row demonstrates. Keep the notes that `bucket_name` is omitted for width, and that `principal` is emitted verbatim so it joins directly against an IAM inventory.

Keep the row-5 point that `ops` includes failures and `error_ops` is a subset. Remove the "92 KMS_DECRYPT rows" style specifics per the measurements rule — the Macie row stays as an illustration, without the count framed as a finding.

- [ ] **Step 5: Port the long-and-narrow rationale**

The wide one-row-per-principal shape is a *lossy* projection: any operation outside the named tier columns (`HeadBucket`, for instance) still counts toward a row total but belongs to no priced column, so invoicing from it silently under-bills. Pivot in BI or the warehouse instead — one definition here, nothing to drift.

- [ ] **Step 6: Verify and commit**

Run: `poetry run mkdocs build --strict`
Expected: exit 0.

```bash
git add content/cost-allocation/allocation-query.md
git commit -m "Add output reference and op_class rationale"
```

---

## Task 5: Write the support matrix and SQL pitfalls in `allocation-query.md`

**Spec:** "Page specifications → `allocation-query.md`", items 8-9.

**Files:**
- Modify: `content/cost-allocation/allocation-query.md`
- Read: `content/cost_allocation/artifacts/cost_alloc/README.md` (sections "Gotchas", "Validation status", "Two scoping decisions")

- [ ] **Step 1: Write "What this supports and what it doesn't"**

Three groups, per the spec:
- **Supported and validated:** same-account attribution, cross-account in both `ACCOUNT` and `ROLE` grain, `DIRECT` non-Lake-Formation access, anonymous and non-numeric account IDs, duplicate-delivery dedupe.
- **Verify before relying on it:** multi-day windows and the lookback boundary; op classes beyond the common read paths (the delete, multipart and `SelectObjectContent` branches); Multi-Dialect View traffic, where `is_mdv` tags rather than drops and is untested; engines other than Athena (`GL`, `RE`, `NA` session prefixes).
- **Deliberately out of scope:** `GenerateDataKey` (the write path), which bills the same as `Decrypt` and can be more numerous; and non-S3 `Decrypt` calls, excluded by the `encryptionContext."aws:s3:arn"` filter because unrelated KMS traffic such as Glue Data Catalog encryption otherwise dominates the result.

Close with the sample-query caveat in a `!!! warning`: validated across several accounts including cross-account cases, but test it against your own data before anyone bills from it.

- [ ] **Step 2: Write the SQL pitfalls**

Five items, each with the concrete form:

1. Athena rejects the dotted JSONPath because the key contains colons. Show both:
   ```sql
   -- FAILS: INVALID_FUNCTION_ARGUMENT: Invalid JSON path
   json_extract_scalar(requestparameters, '$.encryptionContext."aws:s3:arn"')
   -- WORKS
   json_extract_scalar(requestparameters, '$["encryptionContext"]["aws:s3:arn"]')
   ```
2. `userIdentity.accountid` can be the literal string `anonymous`, so every account comparison requires both sides to match `^[0-9]{12}$` first — otherwise unauthenticated requests are reported as cross-account.
3. CloudTrail delivery is at-least-once. Every count uses `count(DISTINCT eventid)`, never `count(*)`.
4. The `resources` array order is not guaranteed. S3 data events carry both an `AWS::S3::Bucket` and an `AWS::S3::Object` entry; taking index 1 returns `bucket/key` whenever the order flips. Select by resource **type**.
5. Partition pruning is mandatory for cost **and** correctness:
   ```sql
   -- prunes
   concat(year,'-',month,'-',day) BETWEEN '2026-11-01' AND '2026-11-07'
   -- scans everything
   date(from_iso8601_timestamp(eventtime)) BETWEEN ...
   ```
   A long scan can race a trail bucket's lifecycle expiration and fail outright:
   ```
   HIVE_CURSOR_ERROR ... NoSuchKey (404)
   ```
   Athena lists the object, lifecycle deletes it, the read fails. Full scans are flaky by construction, not merely slow. State this without the GB and timing figures.

- [ ] **Step 3: Verify and commit**

Run: `poetry run mkdocs build --strict`
Expected: exit 0.

```bash
git add content/cost-allocation/allocation-query.md
git commit -m "Add support matrix and SQL pitfalls"
```

---

## Task 6: Write the health checks in `interpreting-results.md`

**Spec:** "Page specifications → `interpreting-results.md`", items 1-2.

**Files:**
- Modify: `content/cost-allocation/interpreting-results.md`
- Read: `content/cost_allocation/artifacts/cost_alloc/health_checks.sql`

- [ ] **Step 1: Write the health-check table**

There are **seven** checks: E1, E1b, E2, E3, E4, E5, E6. The `E1b` suffix makes "E1-E6" undercount — do not write "six". Four are gates that must return zero rows (E1, E1b, E4, E6); three are informational (E2, E3, E5). Table stating what a non-zero result means for each, ported from the README's "Health checks" section.

- [ ] **Step 2: Inline all seven checks behind a collapsible block**

Use `pymdownx.details`:

```markdown
??? note "Health check queries (E1-E6, including E1b)"

    ```sql
    -- E1. ...
    ```
```

Port `health_checks.sql` lines 28-134, dropping the file header (lines 1-20) and the duplicated banner (21-26). Fix two defects while porting:
- E3's comment says "Compare against Query D's principal column". `Query D` does not exist. Point it at the allocation query's `principal` column instead.
- Both header references to `README.md` are gone with the header; make sure no comment still says "see README".

- [ ] **Step 3: Add the E6 sync warning**

State explicitly that **E6's `NOT IN` list and the `op_class` `CASE` expression in the allocation query must be kept in sync.** If an event name is added to one and not the other, E6 stops detecting unmapped APIs — the check silently stops working. Put this where both are reachable, and consider a note on the `op_class` section of `allocation-query.md` pointing here.

- [ ] **Step 4: Add the "zero rows is the pass condition" warning**

`!!! warning`. A broken filter returns zero rows and Athena still reports SUCCEEDED. Zero rows is the *pass* condition for the gates, so "it ran" is not evidence it worked. Confirm E3 and E5 return non-zero volume, which proves the tables and date window match real data, and confirm the allocation query's totals are non-zero and roughly match expected volume.

- [ ] **Step 5: Add "Before you trust this in a new account"**

Three steps: confirm `GetDataAccess` rows carry `additionalEventData.lakeFormationRoleSessionName`; confirm S3 events carry a matching session name in `userIdentity.arn`; know that **E1b** is the check that fires if those field names ever change.

- [ ] **Step 6: Verify and commit**

Run: `poetry run mkdocs build --strict`
Expected: exit 0. Then confirm in `poetry run mkdocs serve` that the `??? note` block renders collapsed and expands on click.

```bash
git add content/cost-allocation/interpreting-results.md
git commit -m "Add health checks to Cost Allocation section"
```

---

## Task 7: Write cross-account attribution grain in `interpreting-results.md`

**Spec:** "Page specifications → `interpreting-results.md`", item 3.

**Files:**
- Modify: `content/cost-allocation/interpreting-results.md`
- Read: `content/cost_allocation/artifacts/cost_alloc/README.md` (section "Cross-account access")

- [ ] **Step 1: Port the same-account vs cross-account field table**

Seven rows (`userIdentity.type`, `.arn`, `.accountid`, `sessionContext.sessionIssuer`, `invokedBy`, `lakeFormationPrincipal`, `callType`). Then: by default the consumer role is absent, so attribution degrades to `account:<id>` at `ACCOUNT` grain with `attribution_path = LAKE_FORMATION_VENDED_EXTERNAL`. The grain change is explicit in the output, not silent.

- [ ] **Step 2: Write the `TrustedResourceOwners` opt-in**

- The direction is counterintuitive and must be stated prominently: the data **consumer** opts in by naming the data **owner**. The owner cannot enable it for itself.
- Console path (*Lake Formation → Settings → Data catalog settings → Default permissions for AWS CloudTrail → Resource owners*) and the `PutDataLakeSettings` field.
- `!!! danger` admonition: `put-data-lake-settings` **replaces the entire settings object**. Read current settings, change one field, write the whole thing back, or you silently drop your `DataLakeAdmins` list. Include the read-modify-write snippet:
  ```bash
  aws lakeformation get-data-lake-settings --region us-east-1 \
    --query DataLakeSettings > settings.json
  # add the producer account id to TrustedResourceOwners
  aws lakeformation put-data-lake-settings --region us-east-1 \
    --data-lake-settings file://settings.json
  ```
- Once opted in, `lakeFormationPrincipal` appears in both accounts' logs and the queries resolve to `ROLE` grain **with no query changes**. `principal_grain` flipping from `ACCOUNT` to `ROLE` is the signal it took effect. `callType` stays `EXTERNAL`.

- [ ] **Step 3: Write the rollout reconciliation note**

During rollout the same consumer appears as **two rows** — `account:<id>` before the opt-in and the role ARN after. For any window spanning the change, reconcile on `caller_account`, which is identical in both, not on `principal`.

- [ ] **Step 4: Write the resource-link fallback**

Access through a resource link logs two events in the consumer account: the resource-link access, which includes the principal ARN *even without the opt-in*, and the target resource, which does not. The resource-link event is **not** copied to the owner account — so this only helps if you centralise consumer-side trails. Setups with only the producer's trail cannot recover the role this way.

- [ ] **Step 5: Verify and commit**

Run: `poetry run mkdocs build --strict`
Expected: exit 0.

```bash
git add content/cost-allocation/interpreting-results.md
git commit -m "Add cross-account attribution grain guidance"
```

---

## Task 8: Write KMS and Bucket Keys in `interpreting-results.md`

**Spec:** "Page specifications → `interpreting-results.md`", item 4.

**Files:**
- Modify: `content/cost-allocation/interpreting-results.md`
- Read: `content/cost_allocation/artifacts/cost_alloc/README.md` (sections "KMS and S3 Bucket Keys", "Bucket coverage is asymmetric")

- [ ] **Step 1: Write the attributability result**

KMS `Decrypt` **is** attributable per principal, including with S3 Bucket Keys enabled. Bucket Keys reduce the *number* of KMS calls; they do not anonymise them. The surviving calls still carry the vended session, so the same join resolves them. E2 reports the account-wide decrypts-per-GET ratio, which tells you which mode you are in. Do not publish the measured ratio figures — say that Bucket Keys materially reduce the call count and that E2 tells the reader their own ratio.

- [ ] **Step 2: Write the fairness caveat**

With Bucket Keys on, one session's `Decrypt` warms a cache that later readers use for free. The per-principal count is exact as *"who called KMS"* but is **not** proportional to *how much each principal read* — whoever reads first subsidises whoever reads next. The query reports measured calls and nothing else.

If chargeback policy requires KMS to follow read *volume*, that is a different model the reader must build: take the per-bucket `KMS_DECRYPT` total and redistribute it across principals by their share of `S3_TIER2_GET_SELECT_OTHER` on that bucket. Label the result **modelled** rather than measured, and **replace** the `KMS_DECRYPT` rows rather than adding to them, or you double count.

- [ ] **Step 3: Write the bucket-coverage asymmetry**

The KMS half of the query picks up **any** bucket appearing in a KMS encryption context; the S3 half only covers buckets whose data events are in the trail. So a bucket can legitimately show `KMS_DECRYPT` rows and no S3 rows — correct attribution, but not reconcilable against S3 counts. Use the Macie-scanning-a-logs-bucket shape as the illustration, without the measured count. Filtering to specific buckets requires filtering **both** halves of the `events` CTE; filtering one reintroduces the asymmetry.

- [ ] **Step 4: Verify and commit**

Run: `poetry run mkdocs build --strict`
Expected: exit 0.

```bash
git add content/cost-allocation/interpreting-results.md
git commit -m "Add KMS and Bucket Keys allocation guidance"
```

---

## Task 9: Write "From counts to cost" in `interpreting-results.md`

**Spec:** "Page specifications → `interpreting-results.md`", item 5. This is the only section with **no source material** — it is new content written from the spec.

**Files:**
- Modify: `content/cost-allocation/interpreting-results.md`

- [ ] **Step 1: Resolve the open CUR 2.0 question first**

The spec assumes the `line_item_*` columns are identical between legacy CUR and CUR 2.0 (Data Exports), and therefore that one query set plus a column-translation note is enough. **Verify this before writing**, against real column lists (`SHOW COLUMNS FROM <cur_table>`) or current AWS CUR documentation.

If any column used here differs in name or type, write a second full query set for CUR 2.0 instead — that was the original instruction, and the spec's single-set decision is contingent on the assumption holding. Record which way it resolved.

- [ ] **Step 2: Write the prerequisites**

CUR queryable in Athena. The columns relied on: `line_item_usage_start_date`, `line_item_usage_account_id`, `line_item_product_code`, `line_item_usage_type`, `line_item_operation`, `line_item_resource_id`, `line_item_usage_amount`, `line_item_unblended_cost`, and `bill_billing_period_start_date` for pruning.

`!!! note` on resource IDs: they are **off by default** and materially increase CUR size. Without them `line_item_resource_id` is empty and apportionment can only reach account x usage type x day grain — the `bucket_name` dimension cannot be priced.

- [ ] **Step 3: Write the `op_class` to CUR mapping table**

Four rows (`S3_TIER1_PUT_COPY_POST_LIST` → `AmazonS3` / `-Requests-Tier1`; `S3_TIER2_GET_SELECT_OTHER` → `AmazonS3` / `-Requests-Tier2`; `S3_DELETE_FREE` → no request charge, excluded; `KMS_DECRYPT` → `awskms` / `-KMS-Requests`). Frame it as the payoff for aligning `op_class` with request pricing classes: no regrouping needed.

`!!! warning` correcting the likely misreading: Tier1 and Tier2 are request **classes**, not graduated volume tiers. S3 request pricing is a flat rate per 1,000 requests; higher volume does not reach a cheaper tier. Also note `line_item_usage_amount` on request line items is the raw request **count**, so `unblended_cost / usage_amount` gives cost per request directly and the per-1,000 arithmetic never appears.

- [ ] **Step 4: Write the rate-based method, both resource-ID paths**

Derive the effective unit cost from CUR rather than hardcoding a rate card, so discounts and private pricing are already reflected:

```sql
SUM(line_item_unblended_cost) / NULLIF(SUM(line_item_usage_amount), 0) AS unit_cost
```

Then multiply the allocation query's `ops` by it. Lead with the resource-IDs-enabled variant (bucket in the join key), follow with the account-grain variant.

State what it is good for — transparent, per-unit auditable, a team can check its own bill — and that it will **not** reconcile penny-for-penny. Give only the accurate reasons: requests against buckets not in the trail; the free tier; operations carrying no request charge; `unblended` vs `blended` vs amortized under Savings Plans or Reserved pricing; and usage-type prefixes being region-coded (`USE1-`, `USW2-`) rather than region names, so a prefix-to-region mapping mistake silently drops rows. **Do not cite volume tiering.**

- [ ] **Step 5: Write the proportional method, both resource-ID paths**

Take the actual billed amount from CUR and distribute by each principal's share of ops:

```sql
ops * 1.0 / SUM(ops) OVER (PARTITION BY usage_date, op_class /* , bucket, region, account */) AS share
```

Include a reconciliation query asserting allocated cost re-sums to the CUR total per `usage_date x op_class`. State the trade-off: reconciles exactly by construction, but a principal's dollar figure moves when other principals' volume moves — the same workload bills differently next month, which is what gets disputed.

- [ ] **Step 6: Write the apportionment grain trap**

Applies to both methods: the join key and the window `PARTITION BY` must include every dimension price varies on — day, `op_class`, region, and payer account, plus bucket only if resource IDs are enabled. Apportion globally and Tier-1 pricing is smeared across Tier-2 volume.

- [ ] **Step 7: Write the KMS join limitation**

`!!! warning`. For KMS line items `line_item_resource_id` is the **KMS key ARN**, not the bucket, so KMS cost cannot be joined to a bucket through CUR. It apportions at key x day grain against `KMS_DECRYPT` counts. Per-bucket KMS cost requires mapping keys to buckets yourself from bucket default encryption settings — and a key shared across buckets makes even that an apportionment rather than a measurement. Say this explicitly rather than letting readers assume the S3 join generalises.

- [ ] **Step 8: Write the unattributed-share policy call**

Either method forces a decision about `UNATTRIBUTED` and `ACCOUNT`-grain volume, and the two options differ in the SQL:
- *Exclude* from the denominator → its cost is silently redistributed onto named principals, inflating their bills.
- *Include* → it gets its own line the platform team absorbs.

Show both, state the choice must be deliberate, and note E3 tells you how large the share is before you choose.

- [ ] **Step 9: Verify and commit**

Run: `poetry run mkdocs build --strict`
Expected: exit 0.

```bash
git add content/cost-allocation/interpreting-results.md
git commit -m "Add counts-to-cost allocation methods"
```

---

## Task 10: Delete the staging artifacts

Only after every page is written, since Tasks 3-8 read from these files.

**Files:**
- Delete: `content/cost_allocation/` (the whole tree, including `artifacts/`)

- [ ] **Step 1: Confirm nothing is still needed from the artifacts**

Re-read the three new pages and check that every section listed in the spec's page specifications is present. The artifacts are the only copy of this material — once deleted, recovery means `git show`.

- [ ] **Step 2: Delete the tree**

```bash
git rm -r content/cost_allocation/
```

- [ ] **Step 3: Verify no artifacts directory remains under content/**

Run: `find content -type d -name artifacts`
Expected: no output.

- [ ] **Step 4: Verify strict build passes**

Run: `poetry run mkdocs build --strict`
Expected: exit 0. The `INFO` line about `cost_allocation/artifacts/cost_alloc/README.md` not being in `nav` should now be gone.

- [ ] **Step 5: Commit**

```bash
git commit -m "Remove Cost Allocation staging artifacts"
```

---

## Task 11: Final sweep

**Files:**
- Modify: any of the three pages, as findings require

- [ ] **Step 1: Check for leftover source references**

Run: `grep -rn "README\|Query D\|artifacts/" content/cost-allocation/`
Expected: no output, or only legitimate prose uses.

- [ ] **Step 2: Check scrubbing**

Run: `grep -rnoE "[0-9]{12}" content/cost-allocation/ | grep -v "111122223333\|444455556666"`
Expected: no output. Any hit is an unscrubbed account ID.

Also check for real-looking bucket names, role names other than the illustrative ones, and session suffixes.

- [ ] **Step 3: Check the measurements rule was applied**

Run: `grep -rniE "[0-9]+ ?(gb|mb|%|ms|s\b)|measured|validation environment" content/cost-allocation/`
Review each hit. Figures from the validation environment should be gone; generic statements and the sample-query caveat stay.

- [ ] **Step 4: Check inclusive language**

Run: `grep -rniE "whitelist|blacklist|master|slave" content/cost-allocation/`
Expected: no output.

- [ ] **Step 5: Read-through in the browser**

Run: `poetry run mkdocs serve`

Confirm: the mermaid diagram on `overview.md` renders; the health-check `??? note` block collapses and expands; all admonitions render; the nav shows three pages under "Cost Allocation"; and the cross-link into the Auditing section works.

- [ ] **Step 6: Final strict build and commit**

Run: `poetry run mkdocs build --strict`
Expected: exit 0.

```bash
git add content/cost-allocation/
git commit -m "Polish Cost Allocation section after review sweep"
```

---

## Task 12: Correct the `artifacts/` line in CLAUDE.md

**APPROVED by the user on 2026-11-16.** Proceed with this task.

**Background:** `.claude/CLAUDE.md` states that runnable SQL lives in `content/<topic>/artifacts/<name>/` with its own README, linked from the prose page. That was generalised from the `cost_alloc/` staging folder this plan deletes; it was never a repo convention. After Task 10 no `artifacts/` directory exists under `content/`, and the real convention — inlining SQL in the page — is what both the Auditing and Cost Allocation sections do.

**Files:**
- Modify: `.claude/CLAUDE.md` (the "Structure and how a section is wired together" bullet list)

- [ ] **Step 1: Replace the artifacts bullet**

Remove the `artifacts/` bullet. If anything replaces it, state the actual convention: SQL and other runnable samples are inlined in the page, following `content/auditing/querying-audit-data.md` and `content/cost-allocation/`.

- [ ] **Step 2: Commit**

```bash
git add .claude/CLAUDE.md
git commit -m "Correct SQL convention in CLAUDE.md"
```
