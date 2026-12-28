# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard build.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| **Orchestrator** | Claude Opus 5.5 (copilot) | Breaks the dashboard request into phases, delegates work to the specialist agents, manages dependencies and file scope, verifies the integrated result, and reports progress. It does not implement the dashboard itself. | [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md) |
| **Planner** | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies edge cases and dependencies, and produces a practical implementation plan with file assignments and validation expectations. | [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md) |
| **Coder** | GPT-5.5 (copilot) | Implements the dashboard code and fixes logic within assigned file scopes, following existing patterns and validating the behavior. It can also create assigned runnable-app support such as the Project Pulse `.vscode/launch.json`. | [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md) |
| **Designer** | Gemini 3.7 Flash (copilot) | Defines the UI/UX direction and visual implementation for Project Pulse, with emphasis on accessibility, hierarchy, interaction flow, responsive layout, and polished dashboard elements. | [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md) |
