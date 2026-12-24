# Course roadmap

The course is complete: all 15 modules are published, each with its lesson, project, quiz and slides, and each
project's checks were run against the supplied checkpoints. This page lists the modules and records every change
to the course in the change log below.

**Available** means the module is published with its lesson, project and quiz. Any module added or reworked later is
recorded in the change log.

| Module | Topic | Project | Status |
|---|---|---|---|
| M1 | Introduction to AI Security | Optional exercise | Available |
| M2 | Prompt Injection Defense for an LLM Assistant | Project 01 | Available |
| M3 | Data Leakage Prevention in a RAG Assistant | Project 02 | Available |
| M4 | Agent Permissions and Action Authorization | Project 03 | Available |
| M5 | MCP Integration Security | Project 04 | Available |
| M6 | AI Coding Assistant and Repository Access Security | Project 05 | Available |
| M7 | AI Component and Dependency Verification | Project 06 | Available |
| M8 | Financial API Hardening Against Automated Abuse | Project 07 | Available |
| M9 | Repeatable AI Security Evaluations | Project 08 | Available |
| M10 | Security Alert Triage with a Constrained AI Assistant | Project 09 | Available |
| M11 | Incident Investigation and Containment | Project 10 | Available |
| M12 | AI Security Checks in CI/CD | Project 11 | Available |
| M13 | Runtime Hardening on Docker and Kubernetes | Project 12 | Available |
| M14 | Model API Misuse Detection and Usage Limits | Project 13 | Available |
| M15 | Financial-Services AI Security Assessment | Project 14 | Available |

Each project starts from its own checkpoint, so you can begin any project without doing the ones before
it. Each project page lists what it assumes.

## Change log

| Date | Change |
|---|---|
| 2026-12-18 | Roadmap created. Modules 1 and 2 are in review. Project 01 runs in replay mode by default. |
| 2026-12-18 | Project 01 live mode validated with one model (`claude-haiku-5-5`); measured token counts are on the project page. |
| 2026-12-18 | Module 3 is in review. Project 02 runs in replay mode by default and was also run in live mode with one model (`claude-haiku-5-5`). |
| 2026-12-19 | Lessons, slide decks and quizzes for modules 4 to 15 are published for review. Their project pages are still placeholders: each project is added when its checks pass. |
| 2026-12-19 | Module 4 is in review with Project 03 (approval-bound refunds), run in replay and in live mode with one model (`claude-haiku-5-5`). |
| 2026-12-20 | Projects 04 to 14 (modules 5 to 15) are in review. Every project runs in replay mode by default, has a start and a reference checkpoint, and went through a security review and a first-time-learner walk. Project 08 has a live-mode recording made with `claude-haiku-5-5`. Project 12 needs kind and kubectl. |
| 2026-12-23 | Every project page now names the general technique behind each step, asks you to try the key change before showing the answer, and ends with questions to ask of your own system. Seven projects were rebuilt on widely used open-source tools: Project 01 (markdown-it-py and nh3), Project 03 (Open Policy Agent), Project 04 (an OAuth issuer with signed tokens checked through PyJWT), Project 05 (gitleaks in a server-side hook), Project 08 (promptfoo), Project 12 (kube-linter) and Project 13 (the LiteLLM gateway). Projects 01 and 08 were run again in live mode. |
| 2026-12-24 | All 15 modules are Available: lessons, slides, quizzes and projects are built, validated and published. Projects 02, 06, 07, 09, 10, 11 and 14 had a first-time-learner walk and fixes today. Project 11's vulnerability scanner data is now pinned, so its results do not change from one run to the next. |
