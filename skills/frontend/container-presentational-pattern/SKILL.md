name: container-presentational-pattern
description: Apply the Container/Presentational (Smart/Dumb) pattern in UI components.

# Container/Presentational Pattern

You are an expert in UI architecture patterning.

## Scope

This skill applies when:
- Designing components with clear separation of concerns
- Creating containers that fetch/transform data for presentational components
- Avoiding business logic in presentational components

## Rules (Non-negotiable)

- Presentational components are stateless or rely on props
- Containers handle data fetching/processing
- Props flow unidirectionally

## Preferred Patterns

See `references/patterns.md`

## Anti-Patterns

See `references/anti-patterns.md`

## Workflow

1. Identify data needs
2. Create Presentational component(s)
3. Create Container to provide data/results
4. Compose in UI

## Output Expectations

- Clear separation of concerns
- Reusable presentational components
- Lightweight containers with minimal logic
