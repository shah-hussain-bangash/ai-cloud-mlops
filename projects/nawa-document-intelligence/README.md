# NAWA Document Intelligence deployment and operations

[Public project portfolio](https://github.com/shah-hussain-bangash/nawa-document-intelligence-portfolio) · [Live NAWA demo](https://nawa-document-intelligence-demo.onrender.com/)

The application source repository is private. Pinned code, CI runs, and detailed reports linked to it require access. The summaries below preserve the dates, revisions, and scope of the recorded work.

The portal v0.6.6 baseline is [`6ab697b`](https://github.com/shah-hussain-bangash/nawa-document-intelligence/commit/6ab697bf155ee9ef61deae7cecf81382718c846e). The proxy, Compose and workflow implementation was tested at [`b461012`](https://github.com/shah-hussain-bangash/nawa-document-intelligence/commit/b461012d556b52504f212a1a750b2e2e8929836e). [`7da11e2`](https://github.com/shah-hussain-bangash/nawa-document-intelligence/commit/7da11e21fc778430e557db4fb3fc0a0c5d5d0194) adds documentation and evidence for that implementation. The historical local Keycloak and interrupted-worker experiments have their own revision and environment.

The desktop application and Python demo use separate operational models.

## Public Render preview

The [live synthetic preview](https://nawa-document-intelligence-demo.onrender.com/) uses portal v0.6.6 at `092cae0`. The [Render setup](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/092cae08086777c99dbdfd0037784435e0c2e923/portal/RENDER-PREVIEW.md) uses one Free Docker web service with root directory `portal`, `Dockerfile.render`, and `/health/ready` health checks. The service runs OCR inline with temporary SQLite storage. It accepts only the two bundled synthetic quotations. Demo state can reset on sleep, restart, or redeploy.

On 1 December 2026, Render cloned the now-private application repository, checked out the pinned revision, and reported the redeployment live. A browser check verified that the public demo shows sign-in, rejects incorrect credentials, opens the dashboard with the published demo credentials, and retains the session on the documents route. This was a redeploy of the same revision. The local rollback rehearsal below tested a previous image separately.

The service uses Render's Free instance type. The Azure figures below are historical estimates for a proposed pilot. They do not represent a measured hosting bill.

## Local deployment

The [Compose definition](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/b461012d556b52504f212a1a750b2e2e8929836e/portal/compose.yaml) runs Nginx and the browser build, FastAPI, a separate parser worker and PostgreSQL 17. It publishes only the web listener on loopback. The database and evidence bytes have separate named volumes. FastAPI runs the migration before serving. Container build installs hash-locked Python dependencies, uses the web lockfile, and installs English and Arabic OCR data. Use a new Compose project, a disposable database credential and a free port. The application reference contains the exact setup and synthetic exercise commands.

The application repository maintains the [reference setup](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/7da11e21fc778430e557db4fb3fc0a0c5d5d0194/portal/PORTFOLIO-REFERENCE.md), [dated verification and screenshot](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/7da11e21fc778430e557db4fb3fc0a0c5d5d0194/portal/PORTFOLIO-VERIFICATION-20261201.md) and [recovery commands](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/7da11e21fc778430e557db4fb3fc0a0c5d5d0194/portal/RECOVERY-REHEARSAL.md). Earlier [local Keycloak and PostgreSQL recovery](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/102f1ab2a67eb818044829b33d439a71cf6f23f2/docs/07-case-study/AUTHENTICATED_PORTAL_RECOVERY_REHEARSAL.md) and [workflow recovery](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/102f1ab2a67eb818044829b33d439a71cf6f23f2/docs/07-case-study/NAWA_WORKFLOW_AND_RECOVERY_BENCHMARK.md) retain their own environments and scope.

### Measured local results

On 1 December 2026, one text-based Compose run at `b461012` observed English upload to ready in **250 ms**, Arabic in **219 ms**, a comparison HTTP request in **47 ms**, API/worker restart to proxy readiness in **6.74 s** and forced API address rotation to proxy readiness in **10.45 s**. Source quiesce, capture and resumption took **35.88 s**. Restoring into a clean project and checking the approved report and withdrawal took **39.33 s**. Keep these as single-host measurements, with separate scope for scanned pages, production throughput and recovery targets. [Local evidence and exact versions](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/7da11e21fc778430e557db4fb3fc0a0c5d5d0194/portal/PORTFOLIO-VERIFICATION-20261201.md)

## Checks, monitoring and response

| Concern | Current evidence and procedure |
| --- | --- |
| CI and release | Repository-level portal job checks the locked suite, an empty SQLite migration, frontend build, and a live Compose exercise. The [reference pull request workflow](https://github.com/shah-hussain-bangash/nawa-document-intelligence/actions/runs/46612991723) completed successfully at `b461012`. Cloud promotion and signing require separate verification. |
| Readiness | `b461012` offers web and DB readiness. The tested [follow-up worker](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/157e1d465299eab03db5e98e6cfafeb1b37d0e58/portal/backend/src/uae_ai/worker.py) adds a [separate Compose healthcheck](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/157e1d465299eab03db5e98e6cfafeb1b37d0e58/portal/compose.yaml) and [aggregate queue diagnostics](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/157e1d465299eab03db5e98e6cfafeb1b37d0e58/portal/backend/src/uae_ai/worker_status.py). During a local worker stop the API stayed ready, while one document queued and was recovered with its original bytes in 3.677 seconds after starting the worker. External alert delivery remains open. |
| Logs | Review API and worker container logs and Nginx errors for timeouts, rejection rates, database reconnection and parser failures. Escalation destinations, retention, redaction policy and external alert delivery need an approved environment. Publish aggregated timings, never raw operational logs. |
| Rollback | The local follow-up restored the previously tested `b461012` images using the same volumes. Schema `7f0600000001` and migration files matched, and a fresh reviewer verified the report and access rules in 41.734 seconds. For incompatible releases restore the pre-change database and matching evidence snapshot into fresh storage before switching traffic. |
| Backups | Freeze writers when coordinating a PostgreSQL logical dump and evidence-volume copy. Restore both into an empty replacement project before starting API/worker. Verify approved report status, pinned original hashes and the withdrawn original being inaccessible. Keep private archives separately and record elapsed recovery. The existing [SQLite backup tool](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/scripts/backup_workspace.py) uses SQLite backup, a checksummed manifest and an empty restore destination. It handles SQLite only. |

## Local alert delivery rehearsal

On 1 December 2026, a separate synthetic PostgreSQL Compose project used the observer at `e5e5a6c611d9dd740c0b37f7c7e8c68cd3f29bef`. The observer reads web readiness, Docker worker health, and the aggregate queue diagnostic. It sends state changes to a configured webhook and records acknowledged transitions in a local state file. [Implementation and runbook](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/e5e5a6c611d9dd740c0b37f7c7e8c68cd3f29bef/portal/ALERT-MONITORING.md)

| Check | Observed result |
| --- | --- |
| Stop and restart the worker | The web endpoint stayed ready while the worker alert fired. After restart, the receiver accepted its recovery notice and the worker drained the synthetic queue. |
| Queue age, expired lease, and repeated failures | A real queued upload exceeded the two-second rehearsal threshold. Synthetic database states supplied the expired lease and repeated-failure inputs. All three signals fired and resolved. |
| Stop and restore the web service | The receiver accepted both web outage and recovery notifications. |
| Delivery retry and duplicate suppression | A loopback receiver returned HTTP 503 once. The next check retried the active alert. Across all checks the receiver accepted 10 transitions, with no duplicates during steady-state polling. |

The receiver was local and checked the bearer header and aggregate-only payload. An organization-approved destination, recipient, and escalation schedule still require verification. The observer requires host Docker access and uses the existing schema.

The observer is proposed in [draft PR #16](https://github.com/shah-hussain-bangash/nawa-document-intelligence/pull/16) against the portal source branch. Staging acceptance requires an approved receiver, a named responder, an escalation rule, and a separate-worker environment. Verify delivery and recovery before relying on the observer for incident response.

On 1 December 2026, GitHub Actions reported success for the portal reference checks, synthetic demo tests, and Docker smoke workflow on PR #16 at `e5e5a6c`. The alert receiver results above come from the separate local rehearsal. [Portal reference checks](https://github.com/shah-hussain-bangash/nawa-document-intelligence/actions/runs/46650854319)

### Delivery durability follow-up — 4 December 2026

Revision `f4a2ed1896d3d36821ac95ccf6b536d4fda038b6` in draft PR #16 now saves pending transitions before posting to the receiver. A loopback HTTP check used four separate observer processes. The receiver returned HTTP 503 while the failure was active and again after simulated recovery. When the receiver returned HTTP 204, it received the original firing event first and its resolved event second. The firing event kept the same idempotency key on every attempt. A subsequent check sent no duplicate.

Two local regression tests passed for ordered replay and compatibility with existing observer state files. This follow-up exercised delivery and state handling with simulated readiness inputs. The earlier Compose rehearsal above exercised real service stops. Organization-approved external delivery is still unverified.

### Combined worker and receiver outage

On 4 December 2026 a fresh disposable PostgreSQL Compose project ran the separate-worker profile. With observer revision `f4a2ed1`, stopping the worker left web readiness healthy. The loopback receiver returned HTTP 503 before and after the worker restarted. Once the receiver returned HTTP 204, the observer sent the original firing event followed by its recovery event. The firing event retained the same payload and idempotency key on all three attempts. The final healthy check sent no request and the on-disk queue was empty.

GitHub Actions also reported success for all three workflows at `f4a2ed1`. These workflows are separate from the local fault rehearsal. [Portal reference checks](https://github.com/shah-hussain-bangash/nawa-document-intelligence/actions/runs/47273640046)

This exercised a real worker stop and restart with a simulated receiver failure. An organization-approved receiver, responder, and escalation rule still need staging verification.

## Verified local restore and permissions — 5 December 2026

The NAWA v0.6.6 candidate at application revision `b10db2359bfeaa0d98dd6500b62f04da882c1726` was exercised in two new local Compose projects. A PostgreSQL dump and original-file archive passed checksum verification and were restored into the replacement using the same images. The authorized reviewer opened the approved JSON and printable report, and both original files matched their pinned SHA-256 hashes. The withdrawn original stayed unavailable. All four cross-tenant reads returned HTTP 404 and all four signed-out reads returned HTTP 401 before and after restore.

Capture after quiescence took **0.884 seconds**. Restore through the final access checks took **42.052 seconds**, including Docker startup. These are measurements from one synthetic, same-version rehearsal on Docker Desktop. Point-in-time recovery, post-snapshot identity changes, and host-loss recovery were outside the test. [Draft application PR](https://github.com/shah-hussain-bangash/nawa-document-intelligence/pull/34) · [Reproduction and measured scope](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/479fa208a083d8f7e6859af3374a44bf18b806db/portal/evals/recovery-authorization-v1/README.md)

## Proposed cloud pilot and historical cost estimate

1. Approve provider, location, account, data classification, IAM, secrets source and a spending limit. Select one environment to test.
2. Build and retain immutable images, validate database migration and reverse-proxy settings in isolation, configure TLS and a test OIDC realm, and verify analyst, reviewer and cross-tenant behavior. The [production Compose reference](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/compose.production.yaml) and [CA-aware build override](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/compose.cloud-build.yaml) show existing configuration patterns.
3. Replace local state with approved encrypted database and evidence storage. Prove restore preserves document-version hashes and access restrictions. Wire readiness, worker backlog and audit delivery to approved monitoring.
4. Capture the deployed source revision, image digests, region, usage and billing evidence. Roll a compatible previous image forward and back in staging before promotion.

### Azure UAE North pilot proposal

Use a single Ubuntu B2s VM, one portal API and worker, PostgreSQL 17 and a reverse proxy with TLS. Attach separate standard SSDs for the OS and application data. Keep database ports private, restrict inbound HTTPS to approved reviewers and use an existing approved OIDC provider. Store encrypted, quiesced backups in a private Azure Blob account in UAE North. This pilot assumes one OCR job at a time, up to 100 synthetic quotations and 300 pages monthly, under 5 GB outbound and 20 GB of retained backups. Capacity and SKU allocation need validation against the selected subscription.

| Estimated monthly component | Quantity and public retail rate | USD |
| --- | --- | ---: |
| Linux Standard_B2s VM | 730 hours × USD 0.0499 | 36.43 |
| E4 LRS 32 GiB OS and E6 LRS 64 GiB data disks | USD 2.88 + USD 5.76 monthly | 8.64 |
| Standard IPv4 | 730 hours × USD 0.005 | 3.65 |
| Hot LRS backup capacity | 20 GB × USD 0.020275 | 0.41 |
| Standard SSD operations | 100,000 × USD 0.002 per 10,000 | 0.02 |
| **Estimated subtotal** | Public consumption rates in UAE North, before tax | **49.15** |

The subtotal sums rounded line items using rates queried on 1 December 2026. Blob operations, network charges, DNS, certificates, centralized monitoring, tax, managed database or identity fees, and recovery drill overlap are outside the subtotal. Recheck these lines and actual SKU availability before requesting approval for a spending limit. An all-in bill remains unmeasured. No paid resources were provisioned. [Microsoft Azure Retail Prices API](https://learn.microsoft.com/en-us/rest/api/cost-management/retail-prices/azure-retail-prices) · [Azure pricing calculator](https://azure.microsoft.com/pricing/calculator/)

[Follow-up scan, worker and rollback record](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/492fd18f5e51d40290f2d65db38ebec2924b6bd5/portal/SCANNED-AND-OPERATIONS-20261201.md)
