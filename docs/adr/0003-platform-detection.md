# Only Debian and Ubuntu are detected as platforms, by install.sh

Modules need to install a program differently per platform, but mise cannot tell Linux distributions apart: its platform environments stop at `linux` and `macos`, `miserc.toml` templates cannot read `/etc/os-release`, and config environments are fixed before any bootstrap hook runs. Most cases need no detection anyway: `pacman:` and `aur:` entries only run where pacman exists, `apt:` entries only where apt exists, and macOS is matched with `os = "macos"`. The one case left is Debian versus Ubuntu, which share apt but ship very different package versions, so `install.sh` reads `/etc/os-release` once and writes `debian` or `ubuntu` into the machine's `miserc.local.toml` next to its module selection.

## Consequences

- There is no `arch` or `macos` config environment. Entries reach those platforms through their package manager or through `os`.
- A machine set up without `install.sh` must add `debian` or `ubuntu` to its `env` list by hand, or Debian- and Ubuntu-specific entries are skipped.
