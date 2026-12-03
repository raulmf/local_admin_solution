# Project principles

## Known baseline

- TypeScript monorepo using npm workspaces.
- React portal with Vite and React Router in `apps/portal`.
- NestJS API in `apps/api`, with routes under `/api`.
- The current feature checks communication between the portal and API.

## Working rules

The agreed delivery scope is a demonstration proof of concept (PoC) for technical
feasibility. Prioritize working demonstration flows and reproducible evidence.
Consider security within each feature, retaining basic credential handling and
required resource permissions, but defer production hardening and formal
compliance work unless explicitly needed for the demonstration. Document these
limitations rather than treating PoC verification as production readiness.

1. Describe the observable outcome before implementing a feature.
2. Preserve the existing structure unless a documented need justifies a change.
3. Keep scope small and explicit; distinguish requirements, assumptions, and open questions.
4. Link each requirement to tasks and a concrete verification method.
5. Record significant decisions and their rationale in the plan. Update the specification when the agreed behavior changes.
6. Never store credentials or tokens in code, examples, specifications, or test results. Document configuration variables using dummy values.
7. When a feature uses protected resources, define identity and permissions before implementation. Do not make private resources public to avoid configuring access.
8. Check applicable loading, success, and error states, and keep user messages accessible.
9. Finish with actual verification evidence and known limitations.

## Pending decisions for future features

The README lists PostgreSQL, ArcGIS Enterprise, identity, and private application publishing as future work. They are neither implemented features nor detailed requirements approved by this scaffold.

Before building those integrations, clarify what the feature needs:

- Users, operations, and the specific PoC demonstration scope.
- ArcGIS product, Enterprise version if applicable, portal, and required resources.
- Identity and permissions for each resource.
- Catalog data model and PostgreSQL responsibilities.
- Deployment, data residency, and measurable sovereignty criteria.

The project name alone does not demonstrate compliance with sovereignty requirements. Future decisions must document what is required and how it will be verified.
