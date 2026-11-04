# Dotfiles

A public, modular collection of one person's configuration for the terminal and developer environment, that sets up a new machine the same way on Debian, Ubuntu, Arch and macOS, and that anyone can install from in part.

## Language

**Base**:
The configuration every machine loads, whichever modules it selects.
_Avoid_: core, common, default module

**Module**:
The unit someone chooses to install: one configured program, together with the packages, configuration files and services it needs. The one exception is the `cli` module, which holds every program that needs no configuration.
_Avoid_: package, group, profile, role, bundle

**Platform**:
The operating system or distribution a machine runs: Arch, Debian, Ubuntu or macOS. It is detected, never chosen, and a module can install its program differently on each platform.
_Avoid_: platform module, OS module, distro

**Local file**:
A private, unversioned file on one machine that a module's public configuration pulls in when it is present, such as SSH hosts or a work identity. It is copied in by hand, never committed.
_Avoid_: secret file, override, private config
