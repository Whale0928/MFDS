# MFDS Import Ledger Collector

[한국어](README.ko.md)

Go CLI that collects the public MFDS imported-liquor ledger and derives
non-destructive normalization results per RCNO. A collection task represents
one date and sequentially mfds_fetches whisky, brandy, general distilled spirits,
and liqueur, including every additional result page.

## Data model

```text
mfds_jobs → mfds_tasks → mfds_fetches → mfds_items → mfds_declarations
```

- `mfds_jobs`: requested collection range and aggregate status
- `mfds_tasks`: one retryable unit per date
- `mfds_fetches`: HTTP request metadata and compressed raw response
- `mfds_items`: append-only observations reconciled by RCNO
- `mfds_declarations`: one latest source reference and normalization result per RCNO
- `mfds_declaration_details`: read view joining source observations and derived values

Multi-page results are collected again and accepted only after their RCNO sets
match. Repeated observations remain in the ledger for later normalization.

## Requirements

- Go 1.26+
- Task 3.17+
- Docker 28+ with Compose v2
- SOPS 3.11+ and an authorized age key
- Access to the private `git.environment-variables`, `git.secrets`, and `git.schema` submodules

## Run

```bash
task setup
task compose:up
task migrate

task run -- collect-recent

task run -- normalize
task run -- normalize --limit 100
task run -- normalize --rcno RCNO
task run -- normalize --dry-run
task run -- normalize --force --limit 20000
```

The CLI has only the two commands the production and development `CronJob`s run:
`collect-recent` and `normalize`. Running it without arguments prints help.

`normalize` processes 100 rows by default. `--rcno` force-normalizes one row
regardless of its current state, while `--dry-run` changes no ledger row,
declaration, lease, or timestamp. States are `PENDING`, `STALE`, `NORMALIZED`,
`PARTIAL`, `REVIEW_REQUIRED`, and `UNPARSED`. Source `mfds_items` are never updated
or deleted.
`--force` marks existing terminal declarations `STALE` once and re-normalizes up
to `--limit` rows. Source data, prior derived values, official importer links,
and manual matching choices remain until replacement results are stored. It cannot
be combined with `--rcno` or `--dry-run`.
`collect-recent` takes no arguments and append-only collects the seven calendar
days ending today in KST. Repeated runs intentionally preserve overlapping
observations. It does not run normalization.
After fixing a system error, recover an RCNO that exhausted its retry limit with
`normalize --rcno RCNO`.

MFDS reads the canonical `alcohols`, `distilleries`, and `regions` tables from
the same BottleNote database. `normalize` computes alcohol, distillery, and region
matches while normalizing, and matching run records and candidate history always follow
the latest matcher. A row whose
`alcohol_match_decision` is `CANDIDATE` or `MANUAL` (administrator confirmation) or
`INHERITED` keeps its selected alcohol, distillery, and region IDs, decision, sources,
and `inherited_from_declaration_id` through re-collection, `STALE`, `--rcno`, and
`--force`, and gets no `AUTO` selection history row. Other rows keep an existing
selected ID and record `AUTO` history only when the column holds the automatic choice.

Normalization stores `product_identity_key_sha256`: both language search keys, ABV,
age, and strength type (cask or barrel strength). Volume and importer are left out. It is
empty when either search key is missing. At the end of `normalize`, previously
normalized rows without a key get one computed from their stored normalized fields.

During normalization each row computes its identity key first; when the key already has an
administrator confirmation (`CANDIDATE`/`MANUAL`), the matcher is skipped and that alcohol,
distillery, and region are stored as `INHERITED` right away (`admin_match_reused` on the result
line). Automatic selections are not reused. Otherwise the matcher runs as before.

After filling keys, `normalize` copies an administrator-confirmed alcohol (`CANDIDATE`/`MANUAL` on a
normalized row whose alcohol is not deleted) to other declarations with the same identity
key and records `INHERITED` with the seed declaration ID. Administrator confirmations win
over automatic matches, so auto-selected rows are overwritten too. It skips
`REVIEW_REQUIRED`, generic product names, non-whisky rows, manufacture country
mismatches, rows an administrator released, and reference duplicate bundles unless the
target's top candidate is in the same bundle. A key whose seeds choose different
alcohols is reported as a conflict and left untouched. Distillery and region copy the
seed's values as `INHERITED`, otherwise the alcohol's positive IDs as
`ALCOHOL_PROPAGATED`. When a seed is released, deleted, or reassigned, the next run
updates or restores the inherited rows. Finally, every matched declaration (automatic,
administrator, or inherited) gets its alcohol names (`alcohol_name_ko/en`, the name the public
import page shows) replaced with the matched alcohol's `kor_name`/`eng_name`. Base product names,
search keys, and SKU display names stay source-based, and names are not restored when a match is
later cleared. With `--dry-run`, key filling and inheritance
write nothing and only report counts on the result line (`identity_filled`, `inherited`,
`inheritance_released`, `inheritance_conflicts`, `alcohol_names_applied`).

## Configuration

Non-secret runtime constants are tracked in `data/config.yaml`. They include the
MFDS web endpoint, fixed liquor targets, QPS, retry delays, worker defaults,
normalization batch/lease constants, and database pool settings. Only the
normalization batch size can be overridden with `normalize --limit`.

Database environment variables are encrypted at
`git.environment-variables/application.go/local.sops.env`:

```text
MYSQL_ROOT_PASSWORD  MYSQL_DATABASE  MYSQL_USER  MYSQL_PASSWORD  MYSQL_DSN
```

OS environment values take precedence over the ignored `.env.local` generated
by `task setup`. Flyway reads the complete V1–V21 migration directory at
`git.schema/storage/db/migration`. `task setup` checks out the commit recorded
by MFDS. `task migrate` checks the checkout and mounts the directory read-only.
After switching MFDS commits, run `git submodule update --init --checkout -- git.schema`
to refresh the checkout. MFDS-only sqlc schema, queries, and generated code live
in `git.secrets`.

Pause new shared migrations during the cutover. After the cutover, base new
shared migrations on `bottle-note/schema`'s `main` and add them only under
`storage/db/migration`. Follow the guidance on that repository's default branch.

V12 is the historical migration that introduced the importer seed. V13 removes
the retired unmatched-importer queue and records official evidence in
`mfds_importer_rcno_links`. The checksum of an already-applied V12 is not changed.

After a web-ledger job completes, the application groups the current job and all
historical unresolved declarations by the exact source trade name. One exact
`mfds_importers` row is reused and linked before any page request. Otherwise the
official domestic-business page is searched once per trade name. One exact page
candidate is stored and linked as `PAGE_NAME`; for multiple candidates, only a
product gallery detail that exposes both the same RCNO and a matching domestic-
business code is stored and linked as `PAGE_RCNO`. No result, unexpected page
failure, or no matching RCNO evidence creates an importer row. The declaration
stays unlinked, and the immutable source ledger and normalized importer text
remain intact.

## Structure

```text
cmd/                         Cobra commands
internal/app/                application wiring
internal/config/             YAML and database environment loading
internal/source/mfdsweb/     HTTP client and HTML parser
internal/source/mfdscompany/ official domestic-business HTML client/parser
internal/usecase/weblist/    collection and RCNO reconciliation
internal/usecase/importerresolution/ official-page RCNO importer resolution
internal/normalization/      pure normalization rules and parsers
internal/matching/           immutable alcohol, distillery, and region matcher
internal/usecase/normalization/ normalization batch and state transitions
internal/usecase/identity/   fills missing product identity keys
internal/usecase/inheritance/ administrator match inheritance planning and writes
internal/store/mysql/        ledger and normalization persistence
data/config.yaml             non-secret runtime constants
```

## Verify

```bash
task check
task test:race
task sqlc:check
task compose:config
```

## Scheduled deployment

The Kubernetes manifests live in the `git.environment-variables` submodule.
Collection and normalization are separate daily `CronJob` resources so a failure
in one does not start or fail the other. The review defaults are 01:00/04:00 KST
for development and 03:00/06:00 KST for production. Both use
`concurrencyPolicy: Forbid`; collection runs `collect-recent`, while normalization
runs the bounded `normalize --limit 10000` batch. The normalization window starts
three hours after collection, after the collector's 30-minute start allowance and
two-hour execution deadline. It still runs independently against existing pending
or stale rows when collection fails.

Development runs the signed `v0.1.1` release image with both schedules enabled.
Its `mfds-secrets` Secret contains only `MYSQL_DSN`, is encrypted with SOPS in the
environment repository, and points to the BottleNote development database. Flyway
V13 and the release image's database health check were verified before enabling it.

Production runs signed `v0.1.1` with collection at 03:00 and normalization at 06:00
KST. After verifying migrations V11–V13, 13,111 source RCNOs were copied from
development and normalized/matched against production references. Development
alcohol, distillery and region IDs were not transferred. See the
[production migration record](docs/2026.09.08%20MFDS%20운영%20이관%20기록.md).

Production normalization mounts `mfds-runtime-config` read-only and uses a 2-hour
lease to cover batches of up to 10,000 records; the Job deadline is also 2 hours.
Database credentials remain in a SOPS-encrypted Secret.

Both list and importer HTTP requests have a 60-second timeout. List collection
retains date-task retries and RCNO consistency checks. Importer groups retry transient
network failures and HTTP 429/500/502/503/504 up to three attempts, with default
2-second and 5-second waits. Exhausted groups remain unlinked while other groups
continue; the existing pending query includes them in the next collection run.
Database errors, cancellation and data validation errors still fail the command.

JSON events on stderr include `collection_fetch_failed`, `collection_finished`,
`importer_group_attempt_failed`, `importer_group_deferred`, and `importer_sync_finished`.
Use `job_id`, date/item/page or business name, endpoint, `attempt`, and `code` to
locate failures. `HTTP_TIMEOUT` identifies request timeouts and
`IMPORTER_RETRY_EXHAUSTED` identifies deferred groups. A successful collection with
`failed_groups > 0` still needs importer enrichment. `resolved`, `unresolved` (no
candidate), and `failed_rcnos` (transport failures) are separate counters.
Failure history is kept in Pod logs; no new failure table is introduced.
