# One directory per module, loaded through committed conf.d symlinks

mise only reads environment config files from its global config directory, which would split each module in two: its declarations in `mise/.config/mise/config.<name>.toml` and its files in `<name>/`. Instead, each module is a single directory at the repository root holding `mise.<name>.toml` next to its files laid out as under `~`, and `mise/.config/mise/conf.d/<name>` is a committed relative symlink to that directory. mise loads a symlinked conf.d folder as a fragment, and `mise.<name>.toml` in it only loads when `<name>` is selected, so selection stays one `env` list and anyone copying a module's directory gets its declarations with it.

## Consequences

- Each module's dotfile group sets `exclude = ["mise.*.toml"]`, otherwise the group would deploy its own declarations to `~`.
- A module directory never contains `mise.toml` (it would load on every machine) or a file named after a config environment other than its own module, such as `mise.debian.toml` or `mise.linux.toml`. Those would load whenever that environment is active, even when the module is not selected.
- Differences between platforms go inside `mise.<name>.toml`, as `os` or `env` filters on individual entries.
- Adding a module means adding its directory and its `conf.d` symlink in the same commit.
