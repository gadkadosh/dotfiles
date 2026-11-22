---
name: pr
description: Use when writing a PR body.
---

- Conventional commit titles, plain language: `fix(web): new threads no longer spike CPU`.
- Body: the problem in a sentence or two, then how you fixed it.
- Briefly mention how the change was verified.
- UI changes need before/after images. Motion or timing needs a short video. If the PR is mainly about UI put them first.
- Upload media with `gh pr create --attach <file>` or `gh pr edit --attach <file>`, and embed it as `![alt](<file>)`: gh swaps in the hosted URL, but not inside HTML `<img>`. Never host PR media on branches, releases or external services.
- Keep the PR focused on one concern.
- Write for a reviewer who can see the diff.
- If the change has non-obvious risk, migration impact, or a meaningful blast radius, call it out explicitly.
- Mention at the end of a PR description or a comment by you the exact model and harness, for example: `Generated with <model> in <harness>.`
