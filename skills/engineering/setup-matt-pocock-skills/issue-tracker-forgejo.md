# Issue tracker: Forgejo

Issues and specs for this repo live as Forgejo issues. Use the [`fj`](https://codeberg.org/forgejo-contrib/forgejo-cli) CLI for all operations. The commands below need `fj` 0.7.0 or later (`fj version` prints it).

## Conventions

- **Create an issue**: `fj issue create "<title>" --body "..." --no-template`. Use a heredoc for multi-line bodies. Always pass a body (without one `fj` opens an editor) and keep `--no-template` (without it `fj` refuses in a repo that has issue templates). The new number comes back on stderr as `created issue #<n>: <title>`. `fj issue create` takes no label flag, so apply labels afterwards.
- **Read an issue**: `fj issue view <number>` for the title, state, labels and body, then `fj issue view <number> comments` for the comments. Off a TTY, `fj` prefixes every body and comment line with `> `: strip it (`sed 's/^> //'`), it is not part of the text.
- **List issues**: `fj issue search --state open --all` with appropriate `--labels` and `--state` filters. It prints one `#<number>: <title> (by <author>)` line per issue, so read the ones you need individually. Forgejo ignores a `--labels` name the repo doesn't have and returns the listing unfiltered. Nothing filters for issues with no label: subtract the labelled listings from the full one.
- **Rewrite an issue's body**: `fj issue edit <number> body "..."` replaces the whole body; without the text `fj` opens an editor.
- **Make an issue a sub-issue of a parent**: Forgejo has no native sub-issues. Put `Part of #<parent>` at the top of the child body.
- **Blocking**: Forgejo's **native issue dependencies**, the canonical, UI-visible representation. Add an edge with `fj issue depend add <child> <blocker> [<blocker> ...]`. Where dependencies are switched off for the repo, fall back to a `Blocked by: #<n>, #<n>` line at the top of the child body. A ticket is unblocked when every blocker is closed.
- **Count open blockers**: `fj issue depend list <n>` lists what `<n>` is blocked by, each entry ending in its state. The entries marked `(open)` (or `(draft)`, for a PR) are the open blockers; none means startable.
- **Comment on an issue**: `fj issue comment <number> "..."`
- **Apply / remove labels**: `fj issue edit <number> labels --add "..."` / `--rm "..."` (removing by name needs Forgejo 13 or later). The label must already exist: for an unknown one `fj` prints that it doesn't exist, applies nothing, and still exits 0. Create it with `fj repo labels create "<name>" <hex-colour>` (six hex digits, no `#`).
- **Close**: `fj issue close <number> --with-msg "..."` posts the explanation as a comment, then closes the issue. Forgejo refuses to close an issue while one of its blockers is open, so remove those edges first with `fj issue depend remove <number> <blocker>`.
- **Pull requests**: `fj pr create "<title>" --body "..."` opens one from the current branch (push it with `git push -u` first) into the default branch, or into `--base <branch>`. `fj pr create` has no draft flag: a Forgejo PR is a draft while its title starts with `WIP:`, so open a draft as `"WIP: <title>"` and mark it ready for review with `fj pr edit <number> title "<title>"`. Rewrite its body with `fj pr edit <number> body "..."`.

Infer the repo from `git remote -v`; `fj` does this automatically when run inside a clone. With several remotes it follows the one the current branch tracks; if it picks wrongly or can't tell, name the remote (`fj issue --remote origin ...`).

File issues only into the user's own repo. Never file into `mattpocock/skills` (the repo these skills come from) unless the user owns it. In a fork, `fj` can default to the upstream parent, so before the first `fj issue create` of a session, check the target with `fj repo view` (its first line is the `owner/name` it will use) and confirm it with the user if it is not their repo.

## Pull requests as a triage surface

**PRs as a request surface: no.** _(Set to `yes` if this repo treats external PRs as feature requests; `/triage` reads this flag.)_

When set to `yes`, PRs run through the same labels and states as issues, using the `fj pr` equivalents:

- **Read a PR**: `fj pr view <number>`, then `fj pr view <number> comments`, and `fj pr view <number> diff` for the diff.
- **List external PRs for triage**: `fj pr search --state open --all`, then keep only PRs whose author is not the repo owner, a member of the owning organisation (`fj org members <org>`), or a collaborator (a contributor's PR, not a maintainer's in-flight work).
- **Comment / label / close**: `fj pr comment`, `fj pr edit <number> labels --add`/`--rm`, `fj pr close`.

Forgejo shares one number space across issues and PRs, so a bare `#42` may be either: resolve with `fj pr view 42` and fall back to `fj issue view 42`.

## When a skill says "publish to the issue tracker"

Create a Forgejo issue.

## When a skill says "fetch the relevant ticket"

Read it as in **Read an issue** above.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a single issue with **child** issues as tickets.

- **Map**: a single issue labelled `wayfinder:map`, holding the Notes / Decisions-so-far / Fog body. Create it, then `fj issue edit <map> labels --add wayfinder:map`.
- **Child ticket**: an issue that carries `Part of #<map>` at the top of its body (see **Make an issue a sub-issue of a parent**) and is listed in a task list in the map body, since Forgejo has no sub-issues to query. Labels: `wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`). Once claimed, the ticket is assigned to the driving dev.
- **Blocking**: see **Blocking** under Conventions.
- **Frontier query**: list the map's open children with no assignee and no open blocker, in map order; the first wins. Read the children from the map's task list, and drop any that is closed (`fj issue search --state open --all` lists the open issues), has an assignee (`fj issue view <n> assignees`), or has an open blocker (see **Count open blockers**).
- **Claim**: `fj issue assign <n> <username>`, the session's first write. `fj` has no `@me`; `fj whoami` prints the username.
- **Resolve**: `fj issue comment <n> "<answer>"`, then `fj issue close <n>`, then add a context pointer (gist + link) under the map's `## Decisions so far` heading.
