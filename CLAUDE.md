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

- They live on this fork's `main` (once `docs/superpowers-plans` is merged) and on `work/*` branches cut from it, never on PR branches.
- Because this fork's `main` holds them, **cut branches for Adafruit PRs from `adafruit/u2if`'s `main` (the `upstream` remote), never from this fork's `main`.**
- Do the same for Blinka: cut from `adafruit/Adafruit_Blinka`'s `main`.

## Workflow for an Adafruit PR

Two branches per change:
- a **work branch**, which has the agent files;
- a **PR branch**, which has only the code.

1. **Keep this fork's `main` current.** It has extra commits, so merge rather than fast-forward:

   ```bash
   git fetch upstream origin
   git switch main && git merge upstream/main && git push origin main
   ```

2. **Make the work branch from this fork's `main`.** It has `CLAUDE.md` and `docs/superpowers/`:

   ```bash
   git switch -c work/<topic> origin/main
   ```

3. **Do the work on the work branch.**
   - Keep code changes and agent-file changes (plans, PR drafts, `CLAUDE.md`) in **separate commits**, so the code commits can be cherry-picked cleanly.
   - Don't put AI trailers on code commits.

4. **Make the PR branch from `upstream/main`, in a separate worktree.** The session's checkout stays on the work branch, so `CLAUDE.md` stays in place:

   ```bash
   git worktree add ../adafruit-u2if-<topic> -b <topic> upstream/main
   ```

5. **Bring the code commits over.**

   ```bash
   git -C ../adafruit-u2if-<topic> cherry-pick <code commits>
   ```

   - If a commit mixes code and agent files, copy only the code paths instead (`git checkout work/<topic> -- <paths>` in the PR worktree), then commit.
   - Run the two checks below on the PR branch.

6. **Push the PR branch to this fork, and open the PR to Adafruit from it.**

   ```bash
   git -C ../adafruit-u2if-<topic> push -u origin <topic>
   gh pr create --repo adafruit/u2if --base main --head freemansoft:<topic>
   ```

   The repo owner reviews the PR text and the diff first, and usually opens the PR.

7. **Handle review changes.**
   - Commit fixes on the work branch.
   - Cherry-pick them onto the PR branch and push.
   - Keep the two branches' code the same: `git diff work/<topic> <topic> -- . ':!CLAUDE.md' ':!docs/superpowers'` should print nothing.

8. **After Adafruit merges the PR:** sync this fork's `main` (step 1), then delete the PR branch, its worktree (`git worktree remove`), and the work branch.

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

- Draft PR text in `docs/superpowers/prs/` on the work branch, never on the PR branch.
- The repo owner reviews and rewrites the text, and looks at the diff, before any PR is opened.
- Don't open Adafruit PRs yourself unless asked to.
