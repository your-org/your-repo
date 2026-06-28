# Genesis Technical Debt Inventory

Audit date: 2026-06-28

## Scope And Baseline

This inventory is based on the repository copy available for SAL-5. The checked-in surface is a minimal Go placeholder:

- `README.md` contains only `# your-repo`.
- `hello.go` is a standalone `package main` that prints `Hello, 世界`.
- No `go.mod`, test files, CI workflow, container/deployment manifest, observability configuration, API/integration code, data model, or architecture documentation is present.

Because no production Genesis modules or integrations are present in this checkout, the highest-impact debt is the absence of the project structure and operational controls needed to evaluate, build, test, and run Genesis reliably.

## Prioritized Debt

| ID | Severity | Effort | Responsible area | Component / location | Debt | Impact and risk | Proposed action | Linear follow-up |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TD-001 | Critical | M | Platform / Backend | Repository root, `hello.go` | Genesis has no Go module, package layout, application entrypoint contract, or dependency manifest. | Blocks reliable builds, dependency management, vulnerability review, and any meaningful module-level audit. Development work cannot be reproduced consistently from a clean checkout. | Initialize the real Go module, establish `/cmd` and internal package layout, define supported Go version, and replace the placeholder executable with the intended Genesis entrypoint. | SAL-6 |
| TD-002 | Critical | M | Engineering Productivity / QA | Repository root | No automated tests or test harness exist. | Regressions cannot be detected before release, and refactors or remediation work have no safety net. This raises delivery and operational risk for every future change. | Add a minimal test strategy: unit test structure, representative smoke tests for the executable path, and documented test commands. | SAL-7 |
| TD-003 | High | S | DevOps / Platform | Repository root, missing CI files | No CI pipeline or validation gate is present. | Broken builds, formatting drift, and untested changes can be merged without automated feedback. | Add CI that runs formatting, static checks, dependency verification, and the test suite on pull requests. | SAL-8 |
| TD-004 | High | S | Architecture / Backend | `README.md`, missing architecture docs | Architecture, ownership boundaries, runtime dependencies, integrations, and critical flows are undocumented. | New contributors cannot identify responsible modules or operational paths; technical debt discovery cannot distinguish true product risk from missing context. | Replace the placeholder README with architecture overview, local setup, build/test commands, integration map, and ownership notes. | SAL-9 |
| TD-005 | High | M | DevOps / SRE | Missing deployment/runtime manifests | No deployment process, runtime configuration contract, or environment documentation is present. | Deployments cannot be reproduced or reviewed, and configuration drift or secret handling issues cannot be assessed. | Document runtime configuration and add deployment manifests or release workflow appropriate for Genesis environments. | Prepared |
| TD-006 | Medium | S | SRE / Backend | Missing logging/metrics/tracing setup | No observability conventions or instrumentation are present. | Failures in future Genesis flows would be difficult to diagnose, increasing mean time to recovery and support cost. | Define structured logging, metrics, tracing, and health-check conventions as part of the application skeleton. | Prepared |
| TD-007 | Medium | S | Security / Platform | Missing dependency and security metadata | No dependency manifest, vulnerability scanning, license policy, or security reporting path exists. | Security exposure cannot be measured; supply-chain issues would be invisible until after dependencies are introduced ad hoc. | Add dependency management first, then configure vulnerability/license scanning and a basic security policy. | Future reference |
| TD-008 | Low | XS | Documentation | `README.md` | Repository branding remains a generated placeholder. | Low immediate runtime risk, but it signals low project maturity and increases onboarding friction. | Replace placeholder title and add a short project purpose statement. | Future reference |

## Remediation Phases

### Phase 1: Make Genesis Buildable And Reviewable

Address TD-001, TD-002, and TD-003 first. These items unblock reproducible development, automated verification, and future remediation work.

### Phase 2: Make Genesis Understandable And Operable

Address TD-004, TD-005, and TD-006 after the project skeleton exists. These items reduce onboarding, deployment, and incident-response risk.

### Phase 3: Harden Governance

Address TD-007 and TD-008 once the module and delivery pipeline are in place. These are lower-risk until real dependencies and release paths exist, but they should not be left indefinitely.

## Actionable Follow-Up Issue Drafts

### Initialize Genesis Go Module And Application Skeleton

Acceptance criteria:

- `go.mod` exists with the supported Go version and module path.
- Application entrypoint is moved into an intentional layout such as `/cmd/genesis`.
- Internal package boundaries are documented.
- `go test ./...` can run from a clean checkout.

### Add Baseline Test Harness For Genesis

Acceptance criteria:

- Unit test structure is present for core packages.
- At least one executable-path smoke test exists.
- Test commands are documented in `README.md`.
- CI can run the same commands locally and in pull requests.

### Add Pull Request CI Validation For Genesis

Acceptance criteria:

- Pull requests run formatting/static checks and tests automatically.
- CI fails on broken builds or failing tests.
- The validation commands are documented for local reproduction.

### Document Genesis Architecture, Setup, And Critical Flows

Acceptance criteria:

- README describes project purpose, local setup, build/test commands, and ownership.
- Architecture notes identify modules, integrations, data flows, and critical runtime paths.
- Known gaps and debt references link back to this inventory.
