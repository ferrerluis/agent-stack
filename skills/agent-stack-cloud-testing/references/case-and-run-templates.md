# Case and run templates

## Coverage by change

| Change | Prove first without cloud | Smallest useful live addition |
| --- | --- | --- |
| Provider variables, image, networking or volumes | Mocked provider plans with invalid-input cases; provider/module parity | One new isolated instance on the affected provider; verify system/bootstrap readiness, attached disk and required network access. |
| Shared runtime or image | Actual rendered Compose/container with synthetic dependencies; focused regression | One representative deployment with affected services enabled; a user-facing operation. Exercise restart and persisted sentinel only when relevant. |
| Authenticated access or routing | Render policy; test safe allowed and denied cases using dummy credentials | Check the approved route from the right client and a bounded unauthorized-access negative using disposable identities; no public exposure unless explicitly part of the case. |
| Hosted inference or native CLI tooling | Pinned native client against synthetic upstream, including error controls | A fresh small task from the actual installed client with real auth, expected tool side effect and independent result check. Add one continuation only if session continuity is in scope. Verify route and usage without logging auth or raw prompts. |
| Upgrade or migration | Fixture compatibility and rollback; test the prior supported state to new state | Seed an owned deployment with synthetic data, perform the authorized upgrade, and independently verify persistence and affected behavior. If a separate clean-install case is needed, say why it cannot share the same resources. |

Cases may share a target, build, bootstrap, and restart when they are intentionally checking the same candidate and isolation is maintained. Multiple providers are not automatically required because the codebase supports them. An existing release acceptance matrix still applies when it is in scope.

## Preflight card

- **Candidate:** commit; changed execution inputs; pinned tool/image versions; separately tracked verifier dependencies.
- **Cases:** ID, behavior, minimum valid tier, setup, deterministic assertion, acceptance artifact, dependencies.
- **Plan:** target/provider, environment profile, deployment count and justification, which cases share it and how fixtures reset.
- **Authorization:** named test scope, permission or owner login needed, cost ceiling, inference request limits, absolute stop time and cleanup reserve. Confirm scope before any billable mutation.
- **Control:** private state and receipt directory, ownership selector, watchdog or equivalent cleanup on interruption, recovery owner.

## Terminal receipt

| Case ID | Result and tier | Evidence reference | Limit or invalidation |
| --- | --- | --- | --- |
| Example: RT-01 | Passed, native synthetic | Redacted independent output hash | Not hosted-provider evidence |

Summarize one line each for deployments planned/attempted/provisioned, actual checks and blockers, cost bound or measured spend, and cleanup verified/unverified. Preserve failed attempts separately; never count their components as current acceptance without validating evidence for the current case. A matching provider plan, green CI, authenticated socket or route, and functioning application are different claims.
