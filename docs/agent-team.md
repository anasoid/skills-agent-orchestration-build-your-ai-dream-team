# Agent team

I will build Mona's Project Pulse dashboard with a coordinated team of custom agents:

| Agent | Target model | Responsibility | Agent definition |
| --- | --- | --- | --- |
| **Orchestrator** | Claude Opus 5.5 (copilot) | Coordinates the specialist agents, converts the implementation plan into phases, assigns non-overlapping file scopes, and verifies the integrated result. It does not implement the dashboard itself. | `.github/agents/orchestrator.agent.md` |
| **Planner** | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies edge cases and dependencies, and produces an ordered implementation plan with file assignments and validation expectations. | `.github/agents/planner.agent.md` |
| **Designer** | Gemini 3.7 Flash (copilot) | Designs the Project Pulse UI/UX, including accessibility, responsive layout, information hierarchy, project cards, status badges, priority treatment, and polished dashboard styling. | `.github/agents/designer.agent.md` |
| **Coder** | GPT-5.5 (copilot) | Implements the assigned application code and support configuration, follows repository patterns, adds testable behavior, and validates the runnable dashboard. | `.github/agents/coder.agent.md` |

I am using **GitHub Copilot CLI in a Codespace** to orchestrate this team. Git operations remain with the learner: each agent is instructed not to stage, commit, or push changes.
