# Contributing to show-me

Thanks for helping improve `show-me`. Because the skill is designed to stay lightweight and portable across agents, please keep contributions focused and vendor-neutral.

## Principles

- **Agent-agnostic first**: Do not lock instructions to a single vendor, proprietary API, or tool name.
- **Visual over verbal**: Prefer crisp workflows that show options quickly over long questionnaires.
- **Zero bloat**: Keep `SKILL.md` concise so it fits cleanly inside agent context windows.

## Formatting Rules

- Keep Markdown clean and scannable with a blank line before every list.
- Avoid em-dashes in `SKILL.md` and documentation files.
- Verify YAML frontmatter stays valid with `name: show-me` and a clear trigger `description`.

## Submitting Changes

1. Fork [github.com/Soondo1/show-me](https://github.com/Soondo1/show-me) and create a short feature branch.
2. Make your edits and test the updated `SKILL.md` across at least one agent workflow.
3. Open a pull request at [github.com/Soondo1/show-me/pulls](https://github.com/Soondo1/show-me/pulls) describing what changed, why it helps users, and how you tested it.

## Ideas Welcome

- Better fallback patterns for terminal-only agents
- Clearer motion comparison prompts
- New modes listed on the README roadmap (multi-screen flows, slide decks, packaging, video storyboards)
