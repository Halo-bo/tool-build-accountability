# Tool Build Accountability

A lightweight Agent Skill for building tools with delivery discipline.

Use it when an AI coding agent is building or modifying scripts, web apps, plugins, automations, CLIs, prototypes, or developer workflows and should be accountable for the final result, not just the code it writes.

## What It Enforces

- Clarify the target before building
- Reduce the problem to first principles
- Choose the smallest useful implementation
- Build in small verified slices
- Verify behavior with evidence
- Inspect the actual user-visible output
- Run a lightweight adversarial self-review
- Report what changed, what was verified, and what risk remains

## Use With Claude Code

### As a plugin

Clone this repository, then load it as a Claude Code plugin:

```bash
claude --plugin-dir ./tool-build-accountability
```

Invoke it directly:

```text
/tool-build-accountability:tool-build-accountability Build this tool in small verified slices and report the final evidence.
```

Claude Code also supports automatic skill use when the task matches the skill description.

### As a standalone project skill

Copy the folder into a project:

```text
.claude/skills/tool-build-accountability/SKILL.md
```

Then invoke it as:

```text
/tool-build-accountability Build this tool in small verified slices and report the final evidence.
```

## Use With Codex or Other Agents

The portable entrypoint is:

```text
SKILL.md
```

Any agent that supports Agent Skills or Markdown instruction bundles can load the skill from `SKILL.md`. The `agents/openai.yaml` file is optional UI metadata for OpenAI/Codex-style environments and can be ignored by other tools.

## Suggested Prompt

```text
Use tool-build-accountability to build this tool from first principles, implement the smallest useful version, verify the main workflow, run an adversarial check, and report the evidence.
```

## Package Contents

```text
tool-build-accountability/
├── SKILL.md
├── README.md
├── .claude-plugin/
│   └── plugin.json
└── agents/
    └── openai.yaml
```

## License

MIT
