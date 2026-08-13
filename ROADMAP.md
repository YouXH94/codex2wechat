# codex2wechat Roadmap

`codex2wechat` is a specification-first open-source project. The repository's primary product is the Codex-executable implementation contract, not a fixed reference implementation.

The roadmap therefore tracks the evolution of the specification: compatibility, architecture, safety constraints, supported workflows, and acceptance criteria.

## v0.1 — Stable specification baseline

Goal: make the public implementation contract clear, reproducible, and safe enough for a fresh Codex task to build a local deployment from an empty workspace.

- Define Tencent iLink / WeChat as the primary remote transport.
- Preserve Codex Threads as the only authoritative conversation context.
- Define persistent Supervisor behavior and registered workspace boundaries.
- Define worker and task-scoped orchestrator behavior.
- Specify exact Thread/Turn read, resume, steer, interrupt, and monitoring semantics.
- Preserve native Codex approvals, sandboxing, and single-writer behavior.
- Specify local SQLite persistence and audit projections.
- Define fail-closed identity, routing, and credential rules.
- Define macOS launchd deployment and end-to-end acceptance criteria.

## v0.2 — Compatibility and recovery hardening

Goal: improve portability across Codex/App Server changes and make failure/recovery behavior more explicit.

- Formalize App Server capability discovery and compatibility boundaries.
- Expand resume/reconnect/recovery rules.
- Strengthen idempotency and uncertain-write handling.
- Add clearer failure-state taxonomy and operator diagnostics.
- Refine completion-only monitoring and progress-report policies.

## v0.3 — Multi-agent orchestration contract

Goal: make complex task orchestration more deterministic without introducing a second source of conversational truth.

- Tighten orchestrator/sub-agent scope boundaries.
- Define bounded delegation and artifact handoff rules.
- Define cross-workspace restrictions.
- Add resource and concurrency limits.
- Expand approval and escalation semantics for delegated tasks.

## v0.4 — Additional local channels

Goal: support additional owner-controlled transports without weakening the security model.

- Refine the optional `imsg rpc` adapter contract.
- Standardize channel adapter interfaces.
- Preserve one-owner identity semantics across transports.
- Add richer artifact/result delivery rules where the underlying channel safely supports them.

## Non-goals

The project does not plan to become:

- a hosted SaaS control plane;
- a multi-user remote execution service;
- a replacement conversation database for Codex Threads;
- a mechanism for bypassing Codex approvals or sandboxing;
- a desktop WeChat hook/injection project;
- a repository that freezes one generated implementation as the canonical runtime.

## Versioning policy

Breaking changes to required behaviors, invariants, security boundaries, or acceptance criteria should trigger a minor/major specification version change as appropriate. Clarifications and compatible refinements may be released as patch versions.
