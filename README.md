# API Documentation Builder

สร้างเอกสารและคู่มือการใช้งาน API

สร้าง API Catalog, API Data Dictionary, OpenAPI, Consumer Guide และ AI Agent/MCP Integration Guide จาก API Contract ที่ผ่านการคัดกรอง

- Version 1.0.1 · Catalog status Ready
- Packaging patch: Codex paths now match the catalog; skill files are unchanged from v1.0.0.
- [Installable ZIP](https://github.com/codelv8-org/skill-api-documentation-builder/releases/download/v1.0.1/api-documentation-builder-1.0.1.zip) · [SHA-256](https://github.com/codelv8-org/skill-api-documentation-builder/releases/download/v1.0.1/api-documentation-builder-1.0.1.zip.sha256)
- [Skill instructions](skills/api-documentation-builder/SKILL.md) · [Original catalog source](https://github.com/codelv8-org/skills/tree/aeacb00152863d9fd89a0d80d8a8be84fccc55b2/skills/api-documentation-builder)


## Install

Extract the ZIP and copy the entire api-documentation-builder folder to the relevant skills directory. The resulting directory contains api-documentation-builder/SKILL.md. Review an existing installation before replacing it.

| Agent | Workspace | User |
| --- | --- | --- |
| antigravity | .agent/skills | ~/.gemini/config/skills |
| claude-code | .claude/skills | ~/.claude/skills |
| codex | .codex/skills | ~/.codex/skills |

Start a new session in the target workspace. Check the skill instructions for optional runtimes, assets, and version requirements.

## Source and licenses

The package contains the tracked skill directory from the source revision linked above. The [original catalog](https://github.com/codelv8-org/skills/blob/aeacb00152863d9fd89a0d80d8a8be84fccc55b2/README.md) identifies the library as MIT. Existing attribution and file-specific third-party terms still apply. Catalog-hosted examples retain their original URLs.
