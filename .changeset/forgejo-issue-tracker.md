---
"mattpocock-skills": major
---

The skills now target **Forgejo** where they targeted GitHub. `setup-matt-pocock-skills` ships a Forgejo issue tracker template (`issue-tracker-forgejo.md`, driven by the [`fj`](https://codeberg.org/forgejo-contrib/forgejo-cli) CLI) in place of the GitHub one, proposes Forgejo when a `git remote` points at a Forgejo instance, and creates missing triage labels with `fj repo labels create`. `wizard` reads `.forgejo/workflows/*`, and its template sets Forgejo Actions secrets and variables with `fj actions`. `software-factory` takes "All on Forgejo" as its default design. The docs pages, the `ask-matt` router and the README follow.

**Breaking:** the GitHub tracker template is gone, so a repo that tracks its issues on GitHub now goes through the **Other** option in `/setup-matt-pocock-skills`. Forgejo has no sub-issues: a ticket carries `Part of #<parent>` at the top of its body instead, and a wayfinder map lists its children in a task list. Blocking edges are Forgejo's native issue dependencies (`fj issue depend`). The Forgejo template needs `fj` 0.7.0 or later. Re-run `/setup-matt-pocock-skills` to replace an older `docs/agents/issue-tracker.md`.
