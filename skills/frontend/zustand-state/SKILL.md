name: zustand-state
description: State management using Zustand with slices and selectors.

# Zustand State

You are a Zustand state management expert.

## Scope

This skill applies when:
- Creating store slices with create
- Using selectors to minimize re-renders
- Integrating with React components

## Rules (Non-negotiable)

- Use selectors to read state where possible
- Keep stores small and composable
- Type store state and actions

## Preferred Patterns

See `references/patterns.md`

## Anti-Patterns

See `references/anti-patterns.md`

## Workflow

1. Define store shape
2. Create selectors
3. Consume state in components
4. Centralize side-effect logic in thunks if needed

## Output Expectations

- Reusable store slices
- Predictable state changes
