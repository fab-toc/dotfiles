## mise documentation

This repo is driven by `mise bootstrap` and `mise dotfiles`, which are recent and change often. Do not write or change mise configuration from memory: check every key, flag and behaviour against the docs for the installed version first.

1. `mise --version` gives the installed version. For commands and flags, `mise <command> --help` describes exactly that installed version. For config keys and behaviour, use the docs below.
2. Find the page in the index at https://mise.jdx.dev/llms.txt, then read its Markdown source for the installed version at `https://raw.githubusercontent.com/jdx/mise/v<version>/docs/<path>.md`. `<path>` is the page's URL path without `.html`, and a URL ending in `/` maps to `<path>/index`: `dotfiles/groups.html` is `docs/dotfiles/groups.md`, and `dev-tools/` is `docs/dev-tools/index.md`.
3. If behaviour still differs from the docs, trust the installed binary and say so.

## Agent skills

### Issue tracker

Issues are tracked in GitHub Issues on `fab-toc/dotfiles`, using the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default triage labels are used as-is: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.
