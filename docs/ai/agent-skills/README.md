---
sidebar_key: agent-skills
tags: [ai]
---

# Agent Skills

![Agent Skills: a puzzle piece the coding agent plugs in](logo.svg)

Skills that teach a coding agent (Claude Code, Codex, Cursor, ...) how to work with the
ByJG components. Each one is maintained in the repository of the component it describes
and published to [byjg/skills](https://github.com/byjg/skills), the `byjg`
plugin catalog.

- [feature-workflow](feature-workflow.md): Guided workflow for adding new features or fixing bugs in DockNimbus. Use this skill whenever the user asks to add a feature, fix a bug, implement a new API endpoint, add a CLI command, modify the UI, change agent behavior, or any task that involves changing functionality across the codebase layers (types, SDK, API handlers, repository, CLI, UI, agent). Trigger on phrases like 'add feature', 'fix bug', 'implement X', 'new command', 'new endpoint', 'agent not working', 'UI missing X', or any request that touches application logic. Even if the user mentions only one layer (e.g. 'fix the agent'), use this skill because the root cause often spans multiple layers.
- [gluo-developer](gluo-developer.md): Create, develop and maintain PHP REST APIs with byjg/gluo: new projects, endpoints, models, persistence, DI configuration, migrations, authentication, OpenAPI, and tests. Use whenever creating or working on a Gluo PHP application, even for generic requests such as "start a new PHP API", "add a new endpoint" or "fix this bug" that do not name Gluo explicitly. Follow the project's installed dependency versions and existing conventions. Frontend-only work needs this skill only when it changes the API integration.
- [shellscript-add](shellscript-add.md): Use this skill whenever the user wants to add a new installer script to the shellscript.download project. Trigger when the user says things like "add a script for X", "create a new script to install Y", "write a .sh for Z", "add &lt;tool> to the catalog", or any request to create or write a new public/scripts/*.sh file. Also trigger when the user asks how to contribute a new script or what the pattern for a new script looks like.
