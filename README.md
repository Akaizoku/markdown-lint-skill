# markdown-lint-skill

A minimal Agent Skill that teaches AI models to write clean, valid Markdown
following the [markdownlint](https://github.com/DavidAnson/markdownlint) rule
set (`MD001`–`MD060`), plus essential CommonMark, GitHub Flavored Markdown
(GFM), WCAG accessibility, and file-hygiene standards.

## Table of Contents <!-- omit in toc -->

1. [Overview](#overview)
   1. [Configuration Precedence](#configuration-precedence)
2. [Scope](#scope)
   1. [`markdownlint` Rules](#markdownlint-rules)
   2. [Additional Standards](#additional-standards)
3. [Repository Structure](#repository-structure)
4. [Installation and Usage](#installation-and-usage)
5. [Validation](#validation)
6. [References](#references)
7. [License](#license)

## Overview

AI coding assistants frequently produce Markdown that triggers common lint
errors such as missing blank lines around headings, lists, code blocks, or
tables, unlabeled code fences, bare URLs, or generic link text.

This repository provides a single, token-efficient [`SKILL.md`](./SKILL.md)
designed to be loaded on demand whenever an agent creates, edits, formats, or
reviews `.md` files.

### Configuration Precedence

If a target repository defines a `.markdownlint.json`, `.markdownlint.yaml`,
`.markdownlint.jsonc`, or `.markdownlint-cli2.*` configuration file, the skill
instructs the agent to follow those project overrides first and fall back to
sensible defaults otherwise.

## Scope

### `markdownlint` Rules

All 53 active rules from the official
[markdownlint rules reference](https://github.com/DavidAnson/markdownlint/blob/main/doc/Rules.md)
are grouped into seven categories inside [`SKILL.md`](./SKILL.md):

| Category         | Covered Rules                                            |
| ---------------- | -------------------------------------------------------- |
| Headings         | `MD001, MD003, MD018-MD026, MD036, MD041, MD043`         |
| Lists            | `MD004, MD005, MD007, MD029, MD030, MD032`               |
| Code             | `MD014, MD031, MD038, MD040, MD046, MD048`               |
| Links and images | `MD011, MD034, MD039, MD042, MD045, MD051-MD054, MD059`  |
| Tables           | `MD055, MD056, MD058, MD060`                             |
| Style and HTML   | `MD027, MD028, MD033, MD035, MD037, MD044, MD049, MD050` |
| Whitespace       | `MD009, MD010, MD012, MD013, MD047`                      |

### Additional Standards

Beyond `markdownlint`, [`SKILL.md`](./SKILL.md) includes seven practical
standards drawn from CommonMark, GFM, WCAG 2.2, and EditorConfig:

- **Nested code fences**: Use 4+ backticks or tildes (`~~~`) when wrapping
  Markdown examples that contain triple-backtick code blocks.
- **Escaping special characters**: Wrap placeholder tags like `<token>` in
  backticks, escape literal pipes as `\|` inside table cells (including inside
  inline code spans), and escape literal `$` as `\$` in prose when math
  rendering is enabled.
- **GFM alerts**: Use standard GitHub callouts (`> [!NOTE]`, `> [!TIP]`,
  `> [!IMPORTANT]`, `> [!WARNING]`, `> [!CAUTION]`) sparingly and never nested
  or consecutive.
- **Accessibility**: Write meaningful alt text (never `"image"` or
  `"screenshot"`), use real Markdown tables/text instead of screenshots of
  text, and never rely on color or emoji alone to convey meaning.
- **Link and anchor hygiene**: Prefer relative links for repository-internal
  files, avoid emojis or punctuation in anchored headings, and avoid
  line-number links unless targeting a pinned commit.
- **Diagrams as code**: Prefer `mermaid` fenced code blocks over static images
  for flowcharts and architecture diagrams.
- **File encoding and line endings**: Save files as UTF-8 without BOM using LF
  (`\n`) line endings.

## Repository Structure

```text
markdown-lint-skill/
├── LICENSE     # MIT License
├── README.md   # Project documentation
└── SKILL.md    # Portable Agent Skill definition
```

## Installation and Usage

[`SKILL.md`](./SKILL.md) follows the standard Agent Skill format (YAML
frontmatter with `name` and `description` followed by concise instructions) and
can be installed at either the project or user level:

- **Project-level (shared with a team)**:

  ```bash
  mkdir -p .agents/skills/markdown-lint
  cp SKILL.md .agents/skills/markdown-lint/SKILL.md
  ```

- **User-level (available across repositories)**:

  Copy `SKILL.md` into your agent's user skills directory:

  ```bash
  # Shared agent skills path (generic)
  mkdir -p ~/.agents/skills/markdown-lint
  cp SKILL.md ~/.agents/skills/markdown-lint/SKILL.md

  # Claude Code
  mkdir -p ~/.claude/skills/markdown-lint
  cp SKILL.md ~/.claude/skills/markdown-lint/SKILL.md

  # Codex
  mkdir -p ~/.codex/skills/markdown-lint
  cp SKILL.md ~/.codex/skills/markdown-lint/SKILL.md

  # OpenCode
  mkdir -p ~/.config/opencode/skills/markdown-lint
  cp SKILL.md ~/.config/opencode/skills/markdown-lint/SKILL.md

  # Mistral Vibe
  mkdir -p ~/.vibe/skills/markdown-lint
  cp SKILL.md ~/.vibe/skills/markdown-lint/SKILL.md
  ```

Once installed, the agent activates the skill automatically whenever creating,
editing, formatting, or reviewing Markdown files.

## Validation

Validate Markdown files in any repository (including this one) using
`markdownlint-cli2`:

```bash
npx markdownlint-cli2 "**/*.md"
```

## References

- [DavidAnson/markdownlint — Rules](https://github.com/DavidAnson/markdownlint/blob/main/doc/Rules.md)
- [CommonMark Spec 0.31.2 — Fenced code blocks](https://spec.commonmark.org/0.31.2/#fenced-code-blocks)
- [CommonMark Spec 0.31.2 — Backslash escapes](https://spec.commonmark.org/0.31.2/#backslash-escapes)
- [GitHub Flavored Markdown Spec — Tables](https://github.github.com/gfm/#tables-extension-)
- [GitHub Docs — Basic writing and formatting syntax (Alerts, Relative links, Section links)](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
- [GitHub Docs — Creating diagrams (Mermaid)](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)
- [GitHub Docs — Writing mathematical expressions](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/writing-mathematical-expressions)
- [W3C WCAG 2.2 — Perceivable (SC 1.1.1, 1.4.1, 1.4.5)](https://www.w3.org/TR/WCAG22/#perceivable)
- [EditorConfig Specification](https://spec.editorconfig.org/)

## License

Licensed under the [MIT License](./LICENSE).
