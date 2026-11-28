# Credit a co-author

Ask each contributor for an email linked to their GitHub account. They can use their GitHub noreply address to keep their personal email private.

Leave a blank line between the message and the co-author trailer.

```text
Explain the branch comparison command

Co-authored-by: Contributor Name <their-github-email@example.org>
```

Use `git log -1 --format=%B` before pushing to check that the trailer is present.