# GitHub Issues

Use `gh` from this checkout to work with issues and specs in `YoukouTenhouin/Taiji`.

## Conventions

- Publish a ticket or spec with `gh issue create --title "..." --body "..."`. For multiline text, use `--body-file -` with a heredoc.
- Fetch a ticket with `gh issue view <n> --json number,title,body,state,labels,comments`.
- List open issues with `gh issue list --state open --json number,title,body,labels,comments`. Filter by `--label` as needed.
- Comment with `gh issue comment <n> --body "..."`.
- Change labels with `gh issue edit <n> --add-label "..." --remove-label "..."`. Use the names in `triage-labels.md`.
- Close with `gh issue close <n> --comment "..."`.

**PRs as a request surface: no.**

## Wayfinding operations

- Create a `wayfinder:map` issue with Notes, Decisions-so-far and Fog sections.
- Create child tickets with `gh issue create --parent <map> --label "wayfinder:<type>"`. Use `research`, `prototype`, `grilling` or `task` for the type.
- If sub-issues are unavailable, list children in the map's task list and start each child with `Part of #<map>`.
- Record dependencies with `gh issue edit <child> --add-blocked-by <blocker>`. If unavailable, add `Blocked by: #<n>` to the child body.
- Pick the first open, unassigned child in map order whose blockers are all closed.
- Claim it before other writes with `gh issue edit <n> --add-assignee @me`.
- Post the answer, close the ticket and add a summary and link to Decisions-so-far.
