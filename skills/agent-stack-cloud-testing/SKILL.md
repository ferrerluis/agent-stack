---
name: agent-stack-cloud-testing
description: Design and run bounded AgentStack acceptance tests for changes to provider provisioning, bootstrap, deployed services, authenticated access, persistence, and hosted model behavior. Use the least expensive credible test tier and the fewest real cloud deployments that establish the requested behavior.
---

# AgentStack cloud testing

Start with [the repository test contract](../../TEST.md). Reuse its Terraform mocks, Python suites, container tests and guarded live tooling. Do not create a second deploy/test framework or make live checks the default CI path. Check the selected revision's documented phase support before choosing a runner.

## 1. Define the evidence before running it

- Write a short matrix: **change → case → cheapest sufficient tier → assertion → cleanup**. Include the normal user path, a relevant safe failure, and lifecycle or persistence only if affected. Set explicit pass/fail criteria and distinguish new proof from regression coverage.
- Use focused offline tests first, then qualify the frozen execution candidate once with the documented local suite, `./scripts/test-local.sh`, when runtime or test inputs change. Distinguish documentation-only PR validation from reusing a guarded launch qualification. Do not bypass a runner's execution fingerprint: Showcase treats `TEST.md`, agent instructions, and skills as execution inputs; it can reuse an earlier qualification only when its own fingerprint and documentation checks allow it. Use a real container or installed binary with synthetic upstream responses for runtime regressions that do not need a billed provider. Do not call fixture results hosted acceptance.
- Go live only when the assertion depends on actual provisioning, networking/authentication, provider behavior, or hosted inference that lower tiers cannot establish. A docs-only change usually needs no deployment. A cloud-specific change needs that cloud; for shared runtime changes, use one representative supported cloud unless the change, a documented release gate, or the user requires others. Keep provider-specific probes narrow.
- Batch compatible cases into **one isolated deployment per required provider/environment profile**. Choose a profile that can prove the risk in question with the fewest resources. Reuse its provisioning, builds, services, and test fixtures across stages, resetting or namespacing state between cases. Combine tests across changes only when the exact composition is what will ship. A second deployment is for an identified isolation need (such as clean install versus upgrade), changed provisioning inputs, or a confirmed failure requiring redeployment. Record why before starting it.

## 2. Obtain only the access the plan needs

Before live work, confirm provider/project, region, temporary resources, explicit scope and authorization, maximum spend (including model calls and cleanup), wall-clock deadline with a cleanup reserve, and expected teardown. Set maximum deployments and model requests, not just a dollar cap. Agree in advance which bounded retries fit inside these limits and what requires a fresh decision. Check existing access and quotas read-only where authorized. Tell the user what is missing in one concise request: scope, exact permission or login, why it is needed, and what will incur cost. Do not ask for credentials for offline or synthetic cases.

Prefer an already authorized sandbox identity or scoped, short-lived test credentials from an approved secret store; otherwise hand interactive login/consent to the user in the provider UI. Ask for a secret reference or approved injection, never the secret in chat, a command argument, a tracked file, or a PR. Do not reuse personal login material by default, create credentials without authorization, or enable billing/raise limits on your own. If access, quota, estimate, isolation, or cleanup cannot be verified, stop before provisioning and report the blocker plus what passed offline.

## 3. Run stages with hard stops

- Pin the source, settings, runtime/build inputs and verifiers. Use private test state, unique resource names and exact ownership tags. Follow the runner's documented saved-plan flow and fail closed on a plan touching pre-existing or unrelated resources. Showcase `--phase run` creates its own checked plan: use a fresh run ID in the same authorized batch after any plan-only preview, not the preview ID or a new spending ledger. Start cleanup safeguards before live work. No production targets, persistent public exposure, or existing volume reuse.
- Run provisioning → bootstrap → changed behavior → lifecycle (if required) on the same owned target. For behavior, verify a real result through the user-facing path, not only process health or exit code. If testing a hosted model, use the smallest useful task and check requested versus served route, expected output/tool effect, and the provider receipt when available. Test injected errors locally; do not repeat costly generations just to exercise every error branch.
- Run one bounded controller/job, with per-stage timeouts and one compact status record. Check at stage failure, an agreed progress interval, or completion, not in a tight loop. Keep raw evidence in private files. Return a short status with completed cases, first failure, next decision and only the relevant redacted error excerpt. Do not repeatedly reread full logs or mirror progress into multiple records. Budget repair attempts before launch: default to zero blind retries and at most one retry for a diagnosed, fixed or demonstrably transient failure within the original authorization. An unknown apply/charge is a reconciliation step, not permission to try again.
- After a failure, reproduce at the lowest viable tier, fix the failing dependency, and rerun only invalidated cases. A verifier or collector fix may reprocess existing original evidence without rerunning live behavior when the recording meets the assertion. Reuse evidence only when its effective inputs, environment, verifier and required upstream evidence are still valid. Never inherit a pass from a different deploy/boot or unverified artifact. Stop for repeated failure, access denial, unclear cost, or deadline. If the next step needs owner input, close the live attempt safely and resume later from the receipt, rather than leaving resources or the agent waiting.

For a compatible Showcase run, the [fingerprint reviewer](../../scripts/showcase_fingerprints.py)
can compare retained proofs with a candidate normalized plan and an independently
verified observed-contents manifest bound to that candidate. Never substitute the
old manifest or assume identical installed contents from the recipe alone. The
reviewer provisions nothing and checks the original cleanup receipt, input and
verifier fingerprints, and required upstream proofs. A `reproof` result identifies
invalidated evidence, not an instruction to redeploy: choose the least costly
credible way to establish the missing proof. Verify cleanup independently for any
new attempt.

## 4. Close and report

Teardown on pass, failure, timeout or cancellation. Reconcile uncertain operations before retrying. Independently query the provider for absence of **all** owned resources, including disks, network objects, temporary access and any active billable session; report leftovers without touching unrelated resources. Record bound versus observed cost if available. Mark cases **passed, failed, blocked, or not run** with evidence tier and limitations. Report deployments attempted, reused or avoided, and cleanup independently from acceptance. Do not commit raw logs, auth/plan/state files, private machine details, identifiers, signed URLs, or secrets.

Read [case and run templates](references/case-and-run-templates.md) when the change spans multiple surfaces or needs a live run proposal.
