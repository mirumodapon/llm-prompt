# llm-prompt

A set of development guidelines written for LLM coding assistants (such as Claude Code) to read. Each document covers one topic, so the assistant follows consistent practices when writing code, committing, and managing branches.

> The guidelines themselves are written in Traditional Chinese.

## Documents

| Document | Topic | Read when |
|---|---|---|
| [`COMMENT.md`](COMMENT.md) | Code comments: no comments by default, the allowed cases, format rules and prohibitions | Before writing or reviewing comments |
| [`DIRECTORY_STRUCT.md`](DIRECTORY_STRUCT.md) | Directory layout: the `main/` checkout and worktrees, how to create and remove them | Before starting work, after merging |
| [`GIT_COMMIT.md`](GIT_COMMIT.md) | Git workflow: branch naming, `--no-ff` merges, Conventional Commits | Before branching, committing or merging |

## Document format

Every document starts with YAML frontmatter:

```yaml
---
title: Document title
description: One sentence on what it covers and when to read it
updated: YYYY-MM-DD
---
```

- `description` lets the assistant decide whether it needs to read the document, so state both what it governs and when to read it
- The body can reference frontmatter values with `{{ frontmatter.<key> }}`, as `GIT_COMMIT.md` does for the git identity

## Usage

Copy the documents you need into your project and reference them from `CLAUDE.md` (or your AI tool's instruction file), for example:

```markdown
Read the relevant guideline before working:
- Comments: COMMENT.md
- Directories and worktrees: DIRECTORY_STRUCT.md
- Branches and commits: GIT_COMMIT.md
```

## Writing a new guideline

- One topic per document; when referring to another, give the file name and section number
- Write rules as actionable bullet points, with command examples where useful
- Update the `updated` field in the frontmatter whenever the content changes
