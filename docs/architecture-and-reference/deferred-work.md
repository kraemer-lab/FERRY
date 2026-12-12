# Deferred Work

This document records work that is intentionally deferred rather than tracked by
an open GitHub issue. The issue list is kept clear; when one of these items is
scheduled, open a new issue from the relevant section and link back here.

The sections preserve the context of the closed issues, including what is
already delivered, what remains, and why it was deferred. They are not a claim
that the work is complete.

## Build containment

**Former issue:** #97, “Contain the build: safe egress default and uniform
sandboxing”.

**Delivered**

- `BUILD_DOCKER_HOST` was removed. Builds, static checks, execution and digest
  verification use the same local Docker daemon.
- The build policy records the real sandbox (`host-daemon` or `sysbox-runc`),
  the network, the configured limits, whether those limits were applied, and
  whether the build was a cache hit.
- The build-policy fingerprint is part of the execution-image cache key, so
  tightening the policy invalidates images built under the previous policy.
- Python/Conda Custom Build is gated by both the global
  `custom_builds_enabled` setting and the grant-only `build.customize`
  capability. Dockerfiles must extend `${BASE_IMAGE}` or a stage derived from
  it; `ADD` URLs and arbitrary `FROM`/`COPY --from` images are rejected.
- Nextflow execution images are built inside Sysbox.

**Deferred**

- A safe default egress policy for Python/Conda builds. The current default is
  the unrestricted Docker bridge; `BUILD_NETWORK_MODE` is not an egress
  allowlist.
- Moving Python/Conda builds into the Sysbox sandbox so memory/CPU/PID limits
  and the nested-daemon isolation apply uniformly.
- Rootless builds where the host supports them.
- A genuinely separate build host. This would require an image-transfer path
  (registry or save/load), remote headroom monitoring, and alignment of the
  static check and executor with the transferred image.
- Registry/image policies for Nextflow. Declared images are pulled before
  moderation; this is an accepted residual because the build is Sysbox-contained
  and has no governed data mounts.

**Accepted residual**

Python/Conda builds run on the host Docker daemon, share the host kernel, and
retain unrestricted egress. Custom Dockerfiles are validated and disabled by
default, but they still run on that daemon. These are deliberate acceptances for
the current milestone, not resolved containment guarantees.

## Observability

**Former issue:** #102, “Observability: request IDs, metrics, worker status, and
alerting”.

**Current state**

- `GET /api/health` reports database, Redis, storage and free disk.
- The worker has a Docker-socket healthcheck and structured application logs.
- The audit ledger is hash-chained and can be anchored and verified.

**Deferred**

- Request-ID propagation from Caddy through the backend and worker.
- Metrics for queue depth, execution/build durations, failure counts, disk
  headroom and audit-chain status.
- Worker status and build/policy version visibility, including a smoke check
  that backend and worker match the checkout.
- Scheduled audit-chain and disk-floor checks with documented alert thresholds.
- The Redis decision is effectively resolved for now: Redis is used for rate
  limiting. Queueing through Redis remains open.

## Scale and contract

**Former issue:** #103, “Scale and contract: pagination, worker locking,
generated TypeScript client”.

**Deferred**

- `limit`/`offset` and totals on list endpoints, plus frontend callers.
- Claiming work with `SELECT … FOR UPDATE SKIP LOCKED` before supporting a
  second worker. The current deployment assumes one worker.
- Generating the TypeScript client from the OpenAPI document, or adding the
  planned `shared/` package. This depends on the open D7 decision: generate into
  `frontend/` or add a top-level `shared/` directory.
- Enforcing unique resource aliases and validating aliases as safe path
  segments (`/data/{alias}`).

## Deferred features

**Former issue:** #104, “Deferred features: SSO/MFA, reviewer workflow, SBOM,
API tokens”.

Candidates preserved for scheduling:

- OIDC `IdentityProvider` and MFA for the local provider.
- Password reset and email verification.
- Reviewer workflow: assignment, comment threads, SLAs, bulk decisions.
- SBOM per built image and a CVE gate before approval.
- Re-run from recorded provenance.
- Data-governance extensions: purpose of use, access expiry, data-use
  agreements, automatic revocation propagation.
- API tokens for programmatic clients.
- Institutional reporting and periodic access reviews.
- Pre-submission analysis: AST/dependency scanning and behaviour hints without
  executing installs.

## Resolved decisions

- Build-on-submit is retained. The build is contained; approval binds to the
  built artefact.
- No egress proxy or allowlist is introduced in the current milestone. The
  Python/Conda egress residual is accepted and recorded above.
- Custom builds remain a trusted, grant-only feature, disabled by default and
  Dockerfile-validated. They move to Sysbox only with the deferred build
  containment work.
- Nextflow registry access before moderation is accepted: the build is
  Sysbox-contained and has no governed data mounts.
- Redis is used for rate limiting. The “remove Redis” option is no longer the
  live decision.
- D7 (generated TypeScript client location) remains open until that work is
  scheduled.
