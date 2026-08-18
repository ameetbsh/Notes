# Build Ideas

A collection of software project ideas documented as practical starting points for design, implementation, and testing. The repository contains 50 Markdown specifications covering authentication, collaboration, finance, commerce, productivity, healthcare, infrastructure, and other application domains.

## How to Use This Repository

1. Open [build-ideas.md](build-ideas.md) to browse the complete list.
2. Choose an idea that matches the skills or domain you want to explore.
3. Open the linked Markdown file and review its goals, features, technology choices, data model, MVP plan, implementation details, and test cases.
4. Use the MVP scope to create a separate application repository or project workspace.
5. Treat the implementation details and test cases as starting requirements, then adapt them to the chosen product and environment.
6. Record project-specific decisions, changes, and follow-up work in the new application repository rather than changing the idea note unless the idea itself should be revised.

## Repository Structure

- [build-ideas.md](build-ideas.md) is the central index for all ideas.
- Each other Markdown file is an independent project specification.
- Files use lowercase kebab-case names so links remain predictable.
- There is no application source code, package manager, runtime, or deployment configuration in this repository.

## What Each Idea Contains

Most project notes include:

- A short description and product goals.
- A suggested technology stack.
- Core features and a proposed API or workflow.
- Storage, caching, integration, and security considerations where relevant.
- Implementation details for reliability, permissions, background work, and data integrity.
- An MVP plan with explicit first-release scope and completion criteria.
- Important test cases covering normal behavior, failure paths, and security boundaries.
- Possible future extensions.

## Suggested Project Workflow

### 1. Select a scope

Start with the MVP plan and write down what is intentionally excluded. Avoid implementing future extensions until the MVP completion criteria are met.

### 2. Create the application

Choose the stack that fits the idea and your learning goals. The suggested stack is a recommendation, not a repository requirement. Create the application in a separate project directory or repository.

### 3. Design the first vertical slice

Implement one complete user workflow from input through persistence and output. Define the API contract, data model, authorization rules, and error behavior before expanding the feature surface.

### 4. Build tests early

Turn the listed important test cases into unit, integration, and end-to-end tests as appropriate. Pay particular attention to authorization, retries, duplicate requests, time zones, external-provider failures, and data deletion.

### 5. Document decisions

Keep deployment steps, environment variables, migrations, API examples, and local development commands in the application repository's README. Update the relevant idea note only when improving the reusable project concept.

## Finding an Idea

Use the central index for browsing, or search the repository by topic or technology. For example:

```text
rg "Redis|SignalR|SQL Server" *.md
rg "health|finance|ticket|inventory" build-ideas.md *.md
```

## Contributing Improvements

Keep additions focused and consistent with the existing note format. Prefer concrete requirements, explicit security and failure behavior, and testable MVP criteria. When adding a new idea:

1. Create a lowercase kebab-case Markdown file.
2. Include it in [build-ideas.md](build-ideas.md) with a numbered link.
3. Add enough implementation and test detail for another developer to begin work.
4. Run the repository's Markdown linting checks if they are available in your editor or tooling.

## License and Dependencies

This repository currently contains planning notes only. It has no runtime dependencies or build commands.
