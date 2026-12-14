# Agent Workbench

Three focused, original Agent Skills for recurring AI-assisted work. They are plain Markdown instructions, not plugins. Nothing is installed or executed by downloading the files. No API keys or third-party services are required.

| Skill | Use it when |
| --- | --- |
| [Context Handoff](skills/context-handoff/SKILL.md) | A task is moving to a different agent, session, or teammate. |
| [Verify the Change](skills/verify-the-change/SKILL.md) | A fix needs evidence through the actual user-facing path. |
| [Release Note Draft](skills/release-note-draft/SKILL.md) | A known diff needs a factual, user-facing change summary. |

## Install

Copy one directory under `skills/` into your assistant's project skill directory. For Codex, use `.agents/skills/`, so the entrypoint is, for example, `.agents/skills/context-handoff/SKILL.md`. For other agents, use their documented lookup path. Review any skill before installing it. Open a new session if your assistant does not pick up newly copied files.

For assistants without native skill discovery, paste the `SKILL.md` instructions into a chat or attach the file, explicitly asking the assistant to apply it.

## Try it

1. **Handoff:** “Use context-handoff to package this task for a different session. Preserve decisions, not the entire chat.”
2. **Verification:** “Use verify-the-change to check the French signup fix from the public entry point. Don't submit a real account.”
3. **Release:** “Use release-note-draft for v1.4.0 to v1.5.0. Highlight any required user action.”

These skills assist with writing, verification and handoff. Installing them does not grant permission to publish, deploy, spend, or contact anyone.

## How to check an update

Confirm each folder name matches its manifest, then try the corresponding example and one control prompt outside that workflow. The three example outputs should respectively contain a clear next action, evidence and unchecked paths, and any required user action. A control prompt should not automatically pull in unrelated skills.
