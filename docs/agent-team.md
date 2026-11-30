# Agent team

This team builds Mona's Project Pulse dashboard using GitHub Copilot CLI in a Codespace.

## Orchestrator

- **Name:** Orchestrator
- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Coordinates the Planner, Coder, and Designer agents; turns the implementation plan into phases, assigns non-overlapping file scopes, and verifies the integrated result.
- **Definition:** `.github/agents/orchestrator.agent.md`

## Planner

- **Name:** Planner
- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Researches the repository and requirements, identifies dependencies and edge cases, and produces an ordered implementation plan with file assignments and validation expectations.
- **Definition:** `.github/agents/planner.agent.md`

## Coder

- **Name:** Coder
- **Target model:** GPT-5.5 (copilot)
- **Responsibility:** Implements the dashboard code and required runnable-app configuration with clear, deterministic, testable behavior.
- **Definition:** `.github/agents/coder.agent.md`

## Designer

- **Name:** Designer
- **Target model:** Gemini 3.7 Flash (copilot)
- **Responsibility:** Creates the Project Pulse visual direction and implementation, including polished project cards, status and priority treatments, responsive layout, accessibility, and consistent interaction affordances.
- **Definition:** `.github/agents/designer.agent.md`
