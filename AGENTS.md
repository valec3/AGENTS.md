# AGENTS

This repository defines agent skills for JavaScript-based web development and provides guidelines for how the orchestrator (agent) should load, activate, and prioritize skills.

## Skill Activation

Skills are activated based on explicit user intent, technology keywords, and the current file context.

## Conflict Resolution

If multiple skills apply, follow a priority order: workflow > domain (frontend/backend) > shared.

## Assumptions

- JavaScript / TypeScript ecosystems
- Explicit architecture
- No implicit magic or hidden state
