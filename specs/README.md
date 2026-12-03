# Spec-driven development

SDD means describing what a feature should do before implementing it. The specification lets you check whether the result meets the need. This workflow uses Markdown and Git; no additional tools are required.

## Structure

- [Principles](principles.md): shared rules and pending decisions.
- `templates/`: documents to copy when starting a feature.
- [000-health-check](000-health-check/spec.md): an example based on existing code.
- [001-portal-frontend](001-portal-frontend/spec.md): specified application management demo; implementation pending. See its [plan](001-portal-frontend/plan.md) and [tasks](001-portal-frontend/tasks.md).
- Each new `NNN-short-name/` folder contains `spec.md`, `plan.md`, and `tasks.md`.

## Your first feature

1. Read the principles and example. Choose a small improvement with an observable outcome.
2. Create a folder such as `001-feature-name` and copy the three files from `templates/`.
3. Complete `spec.md`: problem, scope, requirements, and acceptance examples. Replace the `<...>` placeholders; write “Not applicable” where appropriate.
4. Resolve questions that affect behavior, data, or permissions. Record remaining assumptions explicitly.
5. Complete `plan.md`: affected files, technical decisions, and how to verify each requirement.
6. Break the plan into small tasks in `tasks.md`. Implement them and check off only completed work.
7. Run the checks and record their results. Update all three documents if the scope changes.

Formal approval is not required for every document. Before coding, requirements should be clear and questions blocking implementation should be resolved with the feature owner.

## Writing a testable requirement

Avoid “the application will be robust.” Use an observable outcome: “If the API request fails, the portal displays ‘API no disponible’.” That Spanish text is the current application's exact message, meaning “API unavailable.”

Each requirement has an identifier such as `R-01`, reused in the plan and tasks. Identifiers are local to each feature; include the folder name when referencing them from elsewhere.

## Status and completion

Use `Draft`, `Ready for implementation`, `In progress`, or `Verified` in the specification. Use `Verified` only when every acceptance criterion has evidence and all applicable checks have passed. An implemented task may still need verification. Do not report a planned check as executed.

For code changes, the repository's current checks are `npm run typecheck` and `npm run build`, alongside tests specific to the change. For documentation-only changes, review links, consistency, and `git diff --check`.

## Working with Codex

The repository's [agent workflow](../AGENTS.md) defines roles, preferred models,
file ownership, handoffs, and verification responsibilities. Model selection is
performed by the coordinating agent when supported by the runtime; these Markdown
files do not install an orchestrator or configure model access.

Start with this prompt, replacing the text in brackets:

> I want to add [feature]. Follow specs/README.md and specs/principles.md.
> Create spec.md, plan.md, and tasks.md using the templates. Review the existing code,
> distinguish facts from assumptions, and ask about questions that block the design.
> Then implement the tasks and record verification evidence.

Keep the documents alongside the change in Git. This scaffold does not install Spec Kit or add special agent commands.
