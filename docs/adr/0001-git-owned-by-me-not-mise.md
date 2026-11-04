# I own the repository's history, not mise

mise's recommended setup tracks files in place, commits checkpoints to its own history repository and pushes them to an origin, with `mise dot origin set`, `mise dot track`, the history watcher and `mise bootstrap --adopt` of a setup repository. This repository uses none of that: it is an ordinary Git checkout where every commit is written and SSH-signed by me, and mise only reads it to deploy files and set up machines. Automatic checkpoints would put unsigned, machine-written commits into a public history and take the decision of what gets published out of my hands.

## Consequences

- Edits to deployed files only become history when I commit them, so files are symlinked into the checkout, where changes show up in `git status`.
- No module declares the `history-watch` service, and no tracking entry or `[history]` section appears in the configuration.
