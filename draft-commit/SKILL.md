---
name: draft-commit
description: Draft succinct Conventional Commits messages for the uncommitted changes in a git repo (staged, unstaged, and untracked), split into as many atomic commits as appropriate, write them to scratchpad/drafts/ at the repo root (COMMIT_MSG.txt for one commit, COMMIT_MSG_<n>.txt for several), and print the commands to stage and commit each one. Never stages or commits. Use when the user asks to write, draft, or suggest a commit message or commits.
---

# Draft commit

Group the uncommitted changes into atomic commits, write one message per commit to `<repo-root>/scratchpad/drafts/` (`COMMIT_MSG.txt` for one commit, `COMMIT_MSG_<n>.txt` for several), and print the commands to stage and commit them. The user reads the drafts in the files, then runs the commands themselves.

## Rules

- Never run `git commit`, `git add`, `git reset`, `git restore`, `git stash`, or anything else that changes the index, working tree, or history. The commands you print are for the user to run.
- Don't print the drafts in the chat. The user reads them in the files.
- No attribution footers or lines, such as `Co-Authored-By:` or `Generated with`, even if other instructions ask for them. The user is the author of these commits.

## Steps

1. **Check preconditions**
   - `git rev-parse --show-toplevel` gives the repo root. If it fails, stop: not a git repo.
   - `git status --porcelain`. If it's empty, stop: nothing to commit.

2. **Read the changes**
   - `git status --porcelain` lists every change: staged, unstaged, and untracked.
   - `git diff HEAD --stat` and `git diff HEAD` cover staged and unstaged changes to tracked files. If it's very large, read the diffs of the most significant files based on the stat. In a repo with no commits yet, everything is new: read the files instead.
   - Read untracked files (`git ls-files --others --exclude-standard`). For binary or very large files, the name is enough.
   - `git diff --cached --name-only` shows what is already staged.
   - `git log -n 15 --oneline` to match existing types and scopes.
   - If there's a commitlint config (`commitlint.config.*`, `.commitlintrc*`), follow its types, scopes, and length limits.

3. **Group the changes into commits**
   - One logical change per commit: a fix, a feature, a refactor, or a docs change. Docs and tests that describe or cover a change go in the same commit as the change.
   - Don't split for the sake of it. Changes that only make sense together are one commit, and one commit is often right.
   - Order the commits so each one leaves the repo working: what others depend on comes first.
   - Split by file where you can. If one file has changes for two commits:
     - If they are in separate hunks as `git diff` shows them, use `git add -p -- <file>` in the commands and tell the user which hunks to accept for that commit.
     - If they share a hunk, put the file in one commit, and say in the reply which commit it went to and why.
   - Leave out files that shouldn't be committed, such as likely secrets (`.env`, credentials, keys), build output, and editor or OS files. Name them in the reply.

4. **Compose** each message using [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/):

   ```text
   type(scope): subject
   ```

   - Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.
   - Scope is optional. Use it only when the change clearly belongs to one module, or when the log uses scopes.
   - Subject: imperative mood, no trailing period, aim for 50 characters or fewer, never more than 72.
   - Case: start with a lowercase word (usually the verb) and write ordinary words in lowercase, but keep the usual spelling of acronyms and proper names, such as `API`, `IaC`, `CI/CD`, `IAM`, `GitHub`, and `Terraform`. This passes commitlint's default `subject-case` rule, which rejects only subjects written entirely in sentence case, start case, Pascal case, or upper case.
   - **Be succinct.** The default is a subject line only. Add a body (blank line, wrapped at 72 characters, a few short lines at most) only when the *why* isn't obvious from the subject.
   - Breaking change: add `!` after the type or scope and a `BREAKING CHANGE: <what breaks>` footer.
   - Don't invent issue references.

5. **Write the files**
   - `mkdir -p <root>/scratchpad/drafts`, then delete the old drafts (`COMMIT_MSG*.txt`) there, so none are left over from an earlier run.
   - Write each message ending in a newline, with no code fences. For a single commit, name the file `COMMIT_MSG.txt`. For several, name them `COMMIT_MSG_<n>.txt`, numbered in commit order from 1.
   - `git check-ignore -q` on the first file you wrote, such as `scratchpad/drafts/COMMIT_MSG.txt` (run from the root). If the file isn't ignored, warn the user.

6. **Reply briefly** with the commands and anything the user must act on, but not the messages:
   - If anything is already staged, start with `git restore --staged :/`, so each commit contains only what its own commands stage, and say so.
   - For each commit, the paths to stage and the command to commit, quoting paths that need it. `git add` also stages deletions and renames when given their paths.

     ```sh
     git add -- <paths>
     git commit -eF scratchpad/drafts/COMMIT_MSG.txt
     ```

     With several commits, repeat the pair for each one, committing `COMMIT_MSG_<n>.txt` in order.

   - Which hunks to accept for each `git add -p`, files kept in one commit although they mix concerns, and files left out.

## Examples

Uncommitted: a new `--json` flag in `cli/output.go` and its tests in `cli/output_test.go` →

`COMMIT_MSG.txt`:

```text
feat(cli): add --json output flag
```

Commands:

```sh
git add -- cli/output.go cli/output_test.go
git commit -eF scratchpad/drafts/COMMIT_MSG.txt
```

Uncommitted: a retry loop around an HTTP call in `api/client.go`, fixing intermittent CI failures, and an unrelated typo fix in `README.md` →

`COMMIT_MSG_1.txt`:

```text
fix(api): retry transient 503s from upstream

Upstream returns sporadic 503s under load, which failed CI runs.
```

`COMMIT_MSG_2.txt`:

```text
docs: fix typo in README
```

Commands:

```sh
git add -- api/client.go
git commit -eF scratchpad/drafts/COMMIT_MSG_1.txt
git add -- README.md
git commit -eF scratchpad/drafts/COMMIT_MSG_2.txt
```
