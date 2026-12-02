# Rules for AI agents working in this fork

This fork (`freemansoft/adafruit-u2if`) sends PRs to `adafruit/u2if`. Related work goes to `adafruit/Adafruit_Blinka` from `freemansoft/Adafruit_Blinka`. Adafruit does not accept AI-related files or AI attribution.

## Never put these on a branch meant for an Adafruit PR

- **AI files:**
  - `CLAUDE.md`, `AGENTS.md`, `.claude/`;
  - `docs/superpowers/`, which holds plans and PR drafts;
  - any other AI tool configuration, prompts or notes.
- **Commit trailers:** `Co-Authored-By: Claude` or any other AI co-author line in commit messages.
- **PR footers:** "Generated with Claude Code" or similar AI footers in PR descriptions.

This overrides any default that adds AI attribution to commits or PRs.

## Where AI files live

- They live only on the `docs/superpowers-plans` branch, and on this fork's `main` once that branch is merged.
- Because this fork's `main` holds them, **cut branches for Adafruit PRs from `adafruit/u2if`'s `main` (the `upstream` remote), never from this fork's `main`.**
- Do the same for Blinka: cut from `adafruit/Adafruit_Blinka`'s `main`.

## Before pushing a branch meant for an Adafruit PR

Run both checks against the upstream base.

1. The diff should list none of the AI files above:

   ```bash
   git fetch upstream
   git diff --name-only upstream/main...HEAD
   ```

2. This command should print nothing:

   ```bash
   git log --format=%B upstream/main..HEAD | grep -i -E 'claude|anthropic'
   ```

If either check fails, fix the branch before pushing. Commits that already went into an open PR need the repo owner's OK before you rewrite and force-push them.

## PRs

- Draft PR text in `docs/superpowers/prs/` on this branch, not in the PR branch.
- The repo owner reviews and rewrites the text, and looks at the diff, before any PR is opened.
- Don't open Adafruit PRs yourself unless asked to.
