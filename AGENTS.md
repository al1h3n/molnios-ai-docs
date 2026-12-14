# MolniOS repos - rules for AI

## Repos
- `molnixos` - one flake: NixOS, macOS, Arch, Debian, Alpine. hosts/ = machines, users/ = people, profiles/ = bundles, `modules/home/registry.nix` = every app.
- `molnios-shared` - dotfiles + scripts, live-symlinked (edit = applies, no rebuild).
- `molnios-install` - bash installer (`molnios.sh`, `lib/*.sh`, bats tests).
- `docs/` here: PLAN.md (design), ISSUES.md (open issues), HOWTO.md (env vars, new user/app/machine). Repos stay clean: no design docs inside.
- MolniPC (i7-12700F, NVIDIA, NixOS unstable/27.05, CachyOS kernel) runs `/etc/nixos/molnixos` + `/etc/nixos/shared`.

## Skills
- Nix work: load `nixos-best-practices` first.
- Rust code (only if repo has some): `rust-best-practices`.
- Bugs/regressions: `diagnosing-bugs`.
- All text: `caveman` (comments, TODO, status, commit bodies terse). Keep exact outputs, tech terms, option names verbatim.

## Musts
- Latest everything: newest nixpkgs syntax/options (check locked nixpkgs source, not memory). CI bumps `flake.lock` daily; never add local `nix flake update` steps.
- Binary cache crucial: prefer cached builds. Package source order: nixpkgs -> project flake (`follows = "nixpkgs"`) -> own `pkgs/<name>.nix` from `flake = false` source. Do not override packages without need (breaks cache hits). Keep `nix-cachyos-kernel` on own nixpkgs (`overlays.pinned`) + lantian cache.
- Remove settings that only restate NixOS/HM defaults; verify in nixpkgs source first.
- Shared files for repeated code (one module/list, many users).
- Dotfiles: keep comment sections/structure of Hyprland/Niri configs.
- Scripts: bash, gum for interactive, jq for JSON, PipeWire tools (`pw-play`, `pw-record`, `wpctl`). Rust only if compile cost pays off.

## Verify before done
```bash
cp /etc/nixos/hardware-configuration.nix hosts/MolniPC/   # git-ignored
nix path-info --derivation "path:$PWD#nixosConfigurations.MolniPC.config.system.build.toplevel"  # 0 warnings
nix build .#checks.x86_64-linux.unit .#checks.x86_64-linux.hypr3d-sampling
nix run nixpkgs#bats -- tests/ && shellcheck -x -s bash molnios.sh lib/*.sh   # installer
```
