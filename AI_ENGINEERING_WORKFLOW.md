# AI Engineering Workflow

## Tools Funded by the Grant

- Cursor Pro.
- Claude Code.

## Workflow Principles

- Use AI tools to accelerate implementation, not replace engineering judgment.
- Keep scope tight and focused on shipping the MVP.
- Review all generated code before merging.
- Use tests and manual verification for wallet and API flows.
- Maintain a clear changelog of AI-assisted development progress.

## Cursor Pro Usage

- Scaffold UI components.
- Refactor React components.
- Generate TypeScript types.
- Improve Tailwind and ShadCN UI implementation.
- Navigate the codebase during rapid iteration.
- Fix build and type errors.

## Claude Code Usage

- Plan implementation tasks.
- Generate API route drafts.
- Debug provider integrations.
- Review architecture decisions.
- Write tests.
- Generate documentation.
- Prepare final grant proof notes.

## Agentic Development Loop

```text
Define task
  -> ask AI to propose implementation plan
  -> implement smallest working version
  -> run type checks and tests
  -> inspect output manually
  -> ask AI for review and edge cases
  -> refactor
  -> commit
```

## Weekly AI Usage Plan

- Week 1: Generate app scaffold, build UI components, integrate wallet provider, debug Phantom connection.
- Week 2: Generate provider adapters, normalize external API responses, build dashboard and search UI.
- Week 3: Generate Prisma schema and routes, implement watchlist persistence, build token pages.
- Week 4: Generate tests, refactor code, fix deployment issues, complete documentation.

## Quality Controls

- Review every AI-generated change.
- Keep secrets in environment variables.
- Validate external API data.
- Use TypeScript for data shapes.
- Test critical user flows before launch.
