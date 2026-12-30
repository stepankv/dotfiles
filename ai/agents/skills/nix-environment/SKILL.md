---
name: nix-environment
description: >-
  Use when selecting or troubleshooting a Nix-managed project environment,
  working with direnv or nix-direnv, or changing NixOS, nix-darwin, or
  Home Manager configuration.
---

# Working with Nix

## Choose the environment

Inspect the applicable `.envrc`, dev shell definitions, and relevant project
recipes. Prefer existing project commands after checking their side effects.

1. Run commands directly when the tools, versions, and required variables
   match the project. Check `command -v TOOL` and, when safe, `TOOL --version`.
   A single marker such as `IN_NIX_SHELL` is insufficient.
2. If the environment needs loading and the applicable `.envrc` is allowed,
   run `direnv exec . TOOL ARGS` from the target directory. Shell hooks may
   not run in non-interactive shells.
3. If direnv is unavailable or unused, select the project's dev shell with
   `nix develop -c TOOL ARGS` or `nix develop '.#NAME' -c TOOL ARGS`.
   For `shell.nix`, follow the project's `nix-shell` workflow.
4. For a one-off tool, prefer `nix shell` or `nix run` with the project's
   pinned nixpkgs. Disclose packages resolved outside the project lock.
   Avoid global installs.

## Environment freshness and trust

- After switching projects or changing dev shell inputs, recheck affected
  tools and variables. The agent's inherited environment can become stale.
- Use `direnv status` to diagnose loading issues. Do not run `direnv allow`
  without explicit authorization or manually execute a blocked `.envrc`.
  Only use a standalone dev shell if the task can do without additional
  `.envrc` settings.
- Diagnose loading failures before switching workflows. When validating
  changes through nix-direnv, check `NIX_DIRENV_DID_FALLBACK` inside the
  loaded environment. If set, the last working shell was reused and the
  result cannot validate the changes.
- If nix-direnv does not watch a changed file, verify the corresponding
  dev shell directly through Nix.

## Reproducibility and diagnostics

- Preserve `flake.lock` unless the task requires an update. Reuse existing
  inputs and overlays. Justify `--impure` and overrides and scope them to
  the individual command.
- Single-quote flake references containing `#` for Codex execpolicy matching,
  for example `nix build '.#package'`.
- If a local flake misses a new file, check whether Git tracks it.
  Avoid scanning all of `/nix/store` or hard-coding hashed store paths.
- Account for the target platform, GNU vs. macOS utility differences, and
  missing conventional FHS paths on NixOS.
- Evaluate only relevant attributes. Distinguish evaluation, build, and
  activation. Report what you verified and the command used.
- Trace build failures to the original error in dependency logs.
  Distinguish the agent's execution sandbox from the Nix build sandbox.
  Request necessary access without weakening sandbox settings.

## System changes

- Default to evaluation or build. Require user authorization for activation,
  boot changes, generation deletion, garbage collection, store repair, and
  changes to trust settings or substituters.
- Fix source expressions. Never edit files in `/nix/store`.
- Inspect variables selectively. Keep secrets out of command output,
  arguments, logs, and the Nix store.
