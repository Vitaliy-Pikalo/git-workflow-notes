# Git workflow notes

## Review a branch before opening a pull request

From your feature branch, fetch the latest main branch and inspect the changes introduced since the branches diverged.

```sh
git fetch origin main
git diff --stat origin/main...HEAD
git diff origin/main...HEAD
```

The first diff lists affected files. The second shows the patch.

The branch comparison only shows commits. Before opening the PR, run `git status --short` to catch untracked files and local edits. Use `git diff` to read unstaged changes and `git diff --cached` to read staged changes.

## Working with a co-author

Before opening a shared pull request, [check the co-author trailer](co-authoring.md) so both contributors receive credit.
