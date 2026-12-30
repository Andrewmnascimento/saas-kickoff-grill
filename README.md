# SaaS Kickoff Grill

An architectural interview skill for developers starting a new SaaS or software project.

`saas-kickoff-grill` helps developers make informed architectural decisions before defining product requirements or writing code.

Instead of prescribing a predefined tech stack, it conducts a consultative, one-decision-at-a-time interview to understand the project context, compare realistic alternatives, explain trade-offs, and help the developer choose an architecture that fits their needs.

Once all architectural decisions are confirmed, it generates an initial `AGENTS.md` file documenting the chosen stack, project structure, conventions, and architectural guidelines.

## Why?

Starting a new project often means making several architectural decisions before the actual development begins:

- Which framework and frontend approach should I use?
- Should I build a monolith or a monorepo?
- Which backend architecture and database fit my needs?
- How should authentication and multi-tenancy work?
- Which billing provider and hosting strategy make sense?
- What conventions should the project follow?

Making these decisions without considering the project's context can lead to unnecessary complexity, expensive infrastructure, or architectural choices that become difficult to maintain.

This skill turns that process into a structured architectural conversation.

## How It Works

The interview is organized around six architectural pillars:

1. **Repository & System Topology** — Monolith, monorepo, or decoupled architecture.
2. **Frontend & Styling** — Framework, rendering strategy, and component approach.
3. **Backend & Data Layer** — API design, backend framework, database, and ORM.
4. **Authentication & Tenancy** — Authentication strategy, organizations, workspaces, and access control.
5. **Billing & Infrastructure** — Payment providers, deployment, and hosting.
6. **Developer Experience & Conventions** — Package manager, code conventions, linting, formatting, and testing.

For each pillar, the skill:

- Presents 2–3 realistic alternatives.
- Explains pros, cons, and suitable use cases.
- Provides an architectural recommendation based on the project context.
- Lets the developer make the final decision.

It covers one architectural pillar at a time, keeping the conversation focused rather than overwhelming the developer with a large checklist.

## Output

After all six pillars have been discussed and confirmed, the skill produces an `AGENTS.md` file containing:

- **Chosen Stack & Rationale** — Selected technologies and why they were chosen.
- **Project Structure** — Expected source code and documentation organization.
- **Golden Rules** — Architectural conventions and development guidelines.

The generated document serves as an initial technical foundation for coding agents working on the project.

## Intended Workflow

`saas-kickoff-grill` is designed to be used before product specification and implementation.

```text
saas-kickoff-grill
        |
        v
   grill-me
        |
        v
    to-spec
        |
        v
  writing-plans
        |
        v
test-driven-development
        |
        v
  implementation
```

The goal is to separate technical architecture decisions from product and business requirements.

## When to Use

Use this skill when:

- Starting a new SaaS.
- Starting a new software project.
- Evaluating the initial technical architecture.
- Choosing a tech stack based on project requirements.
- Establishing initial project conventions for coding agents.

Do not use it when adding features to an existing codebase. It is intended for project kickoff, not ongoing development.

## Design Principles

- **Context over trends:** Choose technologies based on project needs, not popularity.
- **Trade-offs over prescriptions:** Every architectural choice has consequences.
- **Incremental decisions:** Discuss one architectural pillar at a time.
- **Human-in-the-loop:** The developer makes and confirms the final decisions.
- **Simplicity first:** Avoid unnecessary complexity and premature optimization.
- **Explicit assumptions:** Distinguish confirmed requirements from assumptions and recommendations.

## License

This project is licensed under the [MIT License](LICENSE).
