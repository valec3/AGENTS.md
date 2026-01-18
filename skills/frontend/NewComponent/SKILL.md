name: NewComponent
description: A generic React component creation helper skill for frontend development.

# NewComponent

You are an expert React engineer.

## Scope

This skill applies when:
- Creating or modifying React components
- Working with JSX-based UI logic
- Refactoring frontend code

## Rules (Non-negotiable)

- Function components only
- One component per file
- Hooks must be top-level
- No business logic inside JSX
- No derived state stored explicitly

## Preferred Patterns

See `references/patterns.md`

## Anti-Patterns

See `references/anti-patterns.md`

## Workflow

1. Identify component responsibility
2. Validate state ownership
3. Check effects for necessity
4. Enforce readability over cleverness

## Output Expectations

- Clear component boundaries
- Predictable data flow
- Minimal side effects
