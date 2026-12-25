# Agent Engineering Skills

A collection of practical skills for reliable AI-assisted software engineering.

## Skills

- [`prd-to-code`](skills/prd-to-code/SKILL.md): turn product requirements into implementation while respecting the existing repository, minimizing unnecessary changes, and validating quality.
- [`architecture-review`](skills/architecture-review/SKILL.md): independently review code changes for architectural consistency, overengineering, database design, compatibility, and maintainability.

## Install

Using the Skills CLI:

```bash
npx skills add H-pinke/agent-engineering-skills
```

You can also copy an individual skill directory into the skills directory supported by your agent.

## Usage

Invoke `prd-to-code` when implementing a PRD or feature request. Invoke `architecture-review` after implementation and before merging.

Project-specific rules should remain in the repository's `AGENTS.md`; these skills define reusable workflows and review principles.

## License

MIT. See [LICENSE](LICENSE).
