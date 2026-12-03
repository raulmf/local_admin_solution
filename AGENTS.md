# Multi-agent spec-driven development

## Source of truth

Read `specs/README.md`, `specs/principles.md`, and the feature's `spec.md`,
`plan.md`, and `tasks.md` before work. Preserve the React/Vite and NestJS npm
workspace structure unless a documented requirement warrants changing it.
Future catalog, identity, ArcGIS integration, and publishing work is not yet
specified. Do not infer requirements or permission models from the project name.

## Roles and model selection

This project is a demonstration PoC for technical feasibility. Prioritize the
demonstrated workflows and evidence over production hardening. Use Sol by default
for all engineering roles, including the specification and integration lead,
and Luna for bounded documentation. Astra is an exception, not a default role.

These are routing preferences when the runtime exposes these models, not a
guarantee of availability, pricing, or performance. The lead checks availability
and records the actual model and reasoning level in the task handoff. If a model
is unavailable, use an available equivalent and disclose the substitution.

| Role | Preferred model | Reasoning | Scope |
| --- | --- | --- | --- |
| Specification and integration lead | `gpt-6.2-sol` | high | Resolve ambiguity, define contracts, assign ownership, integrate and review evidence. |
| Baseline verification | `gpt-6.2-sol` | medium | Execute existing acceptance criteria and record reproducible evidence. |
| API and persistence implementation | `gpt-6.2-sol` | high | Implement agreed contracts, validation, migrations, and relevant tests. |
| Frontend implementation | `gpt-6.2-sol` | medium | Implement agreed views, loading/error states, and accessibility. |
| Identity and ArcGIS integration | `gpt-6.2-sol` | medium | Implement the agreed PoC access flow and check the permissions it uses. |
| Bounded documentation | `gpt-6-luna` | medium | Update usage/configuration documentation from established facts and supplied evidence. |
| Independent risk review | `gpt-6.2-sol` | medium | When warranted, check credential handling, required access boundaries, and cross-component behavior for the demonstrated flow. |

Prefer a single agent for small tasks. Delegate independent work when useful,
within runtime limits (currently one lead plus up to three subagents). Do not
spawn agents merely to fill slots. Escalate to the lead when contracts conflict,
permissions are unclear, work crosses assigned files, or repeated failures need
new design decisions. Increase Sol reasoning to high when needed and return
unresolved architecture or access decisions to the lead. Use `gpt-6.2-astra`
with high reasoning only for a difficult architectural decision or repeated
failures that Sol cannot resolve effectively. Record the concrete reason for
that escalation in the task handoff. Independent risk review is targeted to
material changes, not a mandatory separate agent for every task.

Defer production hardening and formal compliance work unless a feature explicitly
requires them to demonstrate feasibility. Record relevant limitations in the
feature spec. Credential hygiene and the permissions needed for actual protected
resources still apply; PoC verification does not establish production readiness.

## Delivery workflow

1. Inspect current code and specs. Separate confirmed facts from assumptions.
2. Define one bounded feature using the templates. Resolve consequential behavior,
   data, access, and deployment questions before dependent implementation.
3. Define contracts, errors, configuration, acceptance criteria, dependencies,
   and file ownership in the plan. Mark the spec Ready for implementation only
   when its blocking questions are resolved.
4. Assign tasks using the handoff below. Parallelize only tasks with stable
   interfaces and disjoint write ownership. Frontend fixtures must match the
   agreed contract; fixture checks do not establish backend integration.
5. Implement and verify. Report blockers promptly and do independent authorized
   work while waiting. Do not expand scope or change contracts silently.
6. The lead integrates, reviews the diff, runs applicable combined checks, and
   records criterion-level evidence before marking the feature Verified.

Formal approval is not required for routine documents or already authorized
work. Ask only about unresolved consequential decisions or required permissions.

## Ownership and handoffs

All agents share the working tree unless explicit isolated worktrees are used.
Never overwrite another agent's work. The lead owns root configuration,
`package-lock.json`, shared contracts, and integration edits. Dependency changes
must be coordinated with the lead; only one agent may mutate the lockfile at a
time. Feature documents also need a single designated writer per wave.

Every assignment must include:

- Feature folder and task, requirement, and acceptance-criterion IDs.
- Actual model/reasoning selection and the expected deliverable.
- Allowed files and explicit exclusions.
- Dependencies, fixed contracts, and assumptions.
- Required commands/runtime checks and expected results.
- Escalation conditions and evidence destination.

Every return must state changed files, completed criteria, commands/checks and
actual outcomes, unresolved limitations, and any background processes started.
Stop task-owned processes after verification; do not stop unrelated processes.

## Verification and safety

- For code changes, run `npm run typecheck`, `npm run build`, and meaningful
  feature-specific checks. Avoid tests that merely mirror implementation.
- For documentation-only changes, review links and consistency and run
  `git diff --check`.
- Record dates, tools, commands or reproduction steps, and results in the feature
  documents. Never report planned checks or source inspection as runtime evidence.
- Mark Verified only when all acceptance criteria and applicable checks pass.
  Leave blocked or unexecuted checks pending with the exact limitation.
- Keep credentials out of code, logs, fixtures, and evidence. Define identity and
  resource permissions before implementing protected access. Never make protected
  resources public as a workaround.
- Use applicable ArcGIS requirements, authentication, and build skills when
  planning or implementing those integrations.
