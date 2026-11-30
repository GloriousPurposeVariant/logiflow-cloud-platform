# Logiflow Cloud Platform — Progress Tracker

## Working agreement

- The assistant may run read-only diagnostic and verification commands.
- The user runs commands that create or change infrastructure.
- Show exact paths and contents before requesting approval for file writes.
- Obtain approval before each file write or batch.
- Give approximately 5–7 steps per batch, adjusted for complexity.
- Explain each command, expected result, and when to stop.
- Inspect actual state before proposing fixes.
- Verify each batch before progressing.
- Use small, focused commits and milestone pull requests.
- M2 is authorized; continue in small, verified batches.
- Passing CI means configured checks passed; it does not guarantee correctness.

## Confirmed architecture

- Use the existing Docker Desktop Kubernetes cluster with its kind provisioner.
- Do not create an additional k3d cluster or registry.
- Verify image delivery to this cluster before deploying application images.
- Use the existing Floci container for local AWS-compatible services.
- Verify each required Floci API and integration before relying on it.
- Run one application environment at a time initially to conserve memory.
- Separate environments through namespaces, resource names, and Terraform state.
- Each service owns its data; other services access it through APIs or events.
- M1–M7 use SQLite and single-writer TinyDB logistics storage.
- Persist database files on volumes outside container images.
- Keep local database-owning services at one active owner.
- Demonstrate HPA and overlapping canary versions on stateless workloads.
- Measure memory usage before accepting resource limits.
- Keep webhook signing secrets and simulation signing on the backend.
- Use signature verification, durable acceptance, idempotency, retries, and DLQs.
- Use transactional outboxes for SQLite business-event publication.
- Treat the carrier simulator's HMAC contract as a documented local contract.
- Account for HTTP API limitations when designing production WAF integration.
- Add PostgreSQL, Redis, ClickHouse, LangGraph, and Langfuse only in M8.
- Reassess M8 memory requirements before implementation.
- Validate AWS costs for the chosen region; do not guarantee a sub-$1 deployment.

## Git and release strategy

- Feature branches: feat/mN-description, created from dev.
- Integration: feature PR -> dev.
- Staging promotion: release PR from dev -> staging.
- Production promotion: release PR from staging -> main.
- No direct application or infrastructure commits to environment branches.
- Preserve focused sub-feature commits during milestone integration.
- Promote the same immutable application image between environments.
- Keep this learning repository public.
- Require PRs and passing Repository checks on dev, staging, and main.
- Accept the required check only from GitHub Actions.
- Block force pushes and deletion of the three environment branches.
- Keep the ruleset bypass list empty.
- Review the latest PR revision and CI results before merging.
- Automatically delete merged feature branches on GitHub.
- Delete local feature branches after confirming their merge.
- Preserve dev, staging, and main permanently.
- Do not require an independent reviewer unless one is available.

## M1 — Architecture, Git, and initial CI

Branch: feat/m1-docs-and-git-setup

### Verified environment and Git setup

- [x] Explain architecture, service placement, and traffic paths.
- [x] Explain RAM constraints and local database scaling limitations.
- [x] Explain webhooks, queue-based load leveling, and Saga patterns.
- [x] Explain KMS, Secrets Manager, OIDC, Terraform, and Helm.
- [x] Select Docker Desktop Kubernetes instead of an additional k3d cluster.
- [x] Verify Kubernetes connectivity, Ready node, and running system pods.
- [x] Verify a default Kubernetes storage class exists.
- [x] Diagnose Floci's WSL socket integration failure.
- [x] Verify Floci is running and healthy after recovery.
- [x] Verify the existing repository and main branch.
- [x] Create and publish dev and staging from the initial main commit.
- [x] Create and check out the M1 feature branch from dev.
- [x] Verify GitHub Actions is enabled.
- [x] Verify the initial repository had no workflows or branch protections.

### Documentation and CI commits

- [x] Accept the initial file plan and create the milestone tracker.
- [x] Commit: docs/TODO.md with progress and operating rules.
- [x] Accept and create .github/workflows/ci.yml.
- [x] Commit: initial workflow validation and Markdown checks.
- [x] Validate the workflow and Markdown locally.
- [x] Push the M1 feature branch and open PR #1 into dev.
- [x] Verify GitHub Actions runs successfully on the corrected PR.
- [x] Observe MD047 failures and verify the final-newline correction.
- [x] Verify branch protection availability and record the plan limitation.
- [x] Initially use manual CI review while private; superseded by public rules.
- [x] Merge PR #1 into dev and verify post-merge CI.
- [x] Merge release PR #2 from dev into staging.
- [x] Verify staging PR checks and post-merge CI.
- [x] Merge release PR #3 from staging into main.
- [x] Verify main release PR checks and post-merge CI.
- [x] Return to dev and confirm its files match main.
- [x] Merge the tracker closeout through PR #4.
- [x] Receive authorization to begin M2.
- [x] Make the repository public and activate environment branch rules.
- [x] Delete the two merged M1 feature branches locally and remotely.
- [x] Enable automatic deletion of merged feature branches.
- [x] Verify failing CI blocks PR #5 from merging.
- [ ] Verify corrected CI passes and PR #5 can merge.
- [ ] Verify automatic remote branch deletion after PR #5 merges.

## M2 — Terraform infrastructure and infrastructure CI

Branch: feat/m2-terraform-infra

- [ ] Commit: Terraform provider setup, variables, and isolated state.
- [ ] Commit: Terraform formatting and validation checks in CI.
- [ ] Commit: network and gateway resources with emulator compatibility checks.
- [ ] Commit: KMS, IAM, OIDC, and Secrets Manager configuration.
- [ ] Commit: S3, SNS, SQS, subscriptions, and DLQs.
- [ ] Commit: dev, staging, and prod variable files.
- [ ] Add infrastructure security checks with reviewed findings.
- [ ] Review Terraform plans before the user applies infrastructure.
- [ ] Verify required Floci operations, persistence, and gateway connectivity.
- [ ] Verify teardown against isolated test resources.
- [ ] Open and merge the passing M2 PR into dev.

## M3 — Services, frontend, and application CI

Branch: feat/m3-services-frontend

- [ ] Commit: build files, dependency locks, and ignore rules.
- [ ] Commit: authentication and login redirect flow.
- [ ] Commit: order Saga and inventory reservation/compensation.
- [ ] Commit: mock payments, failure/latency controls, and signed webhooks.
- [ ] Commit: logistics documents and signed carrier webhook simulation.
- [ ] Commit: durable messaging, deduplication, outboxes, and retries.
- [ ] Commit: finance subscriber and encrypted invoice storage.
- [ ] Commit: tracing, JSON logs, and metrics.
- [ ] Commit: frontend routes, Saga tracker, telemetry bar, and simulators.
- [ ] Add backend linting and meaningful unit/integration tests to CI.
- [ ] Add frontend linting, tests, and production build checks to CI.
- [ ] Add container build and dependency/image security checks to CI.
- [ ] Test invalid signatures, duplicates, ordering, and compensation.
- [ ] Verify the cluster's application-image delivery mechanism.
- [ ] Open and merge the passing M3 PR into dev.

## M4 — Helm, rollout strategies, and initial deployment automation

Branch: feat/m4-helm-charts

- [ ] Commit: reusable chart, environment values, and persistent storage.
- [ ] Commit: ingress, service identities, and network policies.
- [ ] Commit: readiness checks, resources, and stateless autoscaling.
- [ ] Commit: rolling upgrade and rollback configuration.
- [ ] Commit: sequential identity -> fulfillment -> core -> frontend rollout.
- [ ] Commit: weighted stable/canary routing.
- [ ] Add Helm lint, template rendering, and manifest validation to CI.
- [ ] Verify required controllers, APIs, and policy enforcement.
- [ ] Configure the local deployment runner and its access boundaries.
- [ ] Commit: initial manually triggered deployment workflow.
- [ ] Require successful validation before deployment.
- [ ] Verify readiness and smoke checks after deployment.
- [ ] Verify controlled replacement of local database owners.
- [ ] Test rolling, sequential, and canary rollout approaches.
- [ ] Open and merge the passing M4 PR into dev.

## M5 — Observability and load testing

Branch: feat/m5-observability-and-k6

- [ ] Commit: bounded Prometheus, Loki, Tempo, and Grafana configuration.
- [ ] Commit: telemetry collection and dashboards.
- [ ] Commit: k6 order traffic and signed webhook burst scenarios.
- [ ] Add observability configuration validation to CI.
- [ ] Add a bounded smoke-load check with explicit pass/fail thresholds.
- [ ] Keep disruptive stress tests separate from routine PR validation.
- [ ] Verify trace propagation across HTTP and SNS/SQS.
- [ ] Verify memory, queue backlog, latency, and error visibility.
- [ ] Open and merge the passing M5 PR into dev.

## M6 — Environment promotion and delivery hardening

Branch: feat/m6-github-actions-cicd

- [ ] Review and harden the deployment runner introduced in M4.
- [ ] Restrict local runner execution to trusted workflow sources.
- [ ] Commit: branch-to-environment deployment controls.
- [ ] Commit: immutable image promotion and release metadata.
- [ ] Commit: sequential and canary delivery orchestration.
- [ ] Add deployment concurrency controls and failure handling.
- [ ] Verify AWS OIDC separately from local emulator credentials.
- [ ] Verify failed CI prevents deployment.
- [ ] Verify deployment failures are reported and recovery is documented.
- [ ] Open and merge the passing M6 PR into dev.
- [ ] Release PR: dev -> staging.
- [ ] Verify staging deployment and smoke checks.
- [ ] Release PR: staging -> main.
- [ ] Verify production-profile deployment and smoke checks.

## M7 — Verification drills and real AWS runbook

Branch: feat/m7-drills-and-aws-runbook

- [ ] Commit: Saga success and payment-failure compensation drills.
- [ ] Commit: signature, replay, duplicate, and ordering drills.
- [ ] Commit: carrier bursts, queue draining, retries, and DLQ drills.
- [ ] Verify rolling, sequential, and 10% -> 100% canary releases.
- [ ] Verify Helm rollback and document database rollback limitations.
- [ ] Verify k6 thresholds, telemetry, and stateless HPA behavior.
- [ ] Commit: docs/REAL_AWS_DEPLOY.md with region-specific cost estimates.
- [ ] Document RDS/document-store migration and production scaling.
- [ ] Document WAF placement, private ingress, NAT, and VPC endpoints.
- [ ] Document teardown order and residual-resource checks.
- [ ] Add suitable repeatable verification drills to CI/release checks.
- [ ] Open and merge the passing M7 PR into dev.
- [ ] Release PR: dev -> staging.
- [ ] Verify staging.
- [ ] Release PR: staging -> main.
- [ ] Tag the verified release v1.0.0.

## M8 — AI agent, analytics, and LLM observability

Branch: feat/m8-langgraph-langfuse-clickhouse

- [ ] Confirm M1–M7 completion and obtain authorization to begin M8.
- [ ] Validate the revised memory budget and dependency versions.
- [ ] Commit: PostgreSQL with separate agent/Langfuse databases and users.
- [ ] Commit: bounded ClickHouse and Redis configuration.
- [ ] Commit: Langfuse web/worker and verified Floci S3 integration.
- [ ] Commit: LangGraph agent, checkpointing, tools, and provider settings.
- [ ] Commit: assistant frontend route.
- [ ] Commit: analytics ingestion and carrier/Saga queries.
- [ ] Add deterministic mock-provider agent tests to CI.
- [ ] Test tool authorization, checkpoint recovery, and failure handling.
- [ ] Verify OpenTelemetry and Langfuse traces end to end.
- [ ] Verify analytics queries against known event fixtures.
- [ ] Open and merge the passing M8 PR into dev.
- [ ] Release PR: dev -> staging.
- [ ] Verify staging.
- [ ] Release PR: staging -> main.
- [ ] Tag the verified release v2.0.0.
