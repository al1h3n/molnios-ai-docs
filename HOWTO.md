# MolniOS how-to

## Env vars (set by molnixos `modules/home/core.nix`, every user, every OS)
| Var | Value |
|---|---|
| `MOLNIOS_DIR` | `~/.local/share/molnios` (links: config, scripts, images, sfx; molnios-media) |
| `MOLNIOS_CONFIG` | dotfiles `config/` folder (`/etc/nixos/shared/config` on MolniPC) |
| `MOLNIOS_WALLPAPERS` | `~/.local/share/molnios/molnios-media/wallpapers` |

Old names `L_PATH`, `SHARED_PATH`, `SHARED_MEDIA_PATH` = aliases until 2027-06. New shell needs re-login after switch.

## New person: `users/<login>.nix`
File name = login. Copy `users/_template.nix`:
```nix
{
  description = "Alice";
  profiles = [ "base" "dev" "gaming" ];        # bundles from profiles/
  apps = [ "librewolf" "walker" ];             # extra apps from modules/home/registry.nix
  # Own dotfiles repo (cloned by molnios.sh) and/or local path:
  dotfiles = { repo = "alice/dotfiles"; path = "/home/alice/dots"; };
  # Replace one app's config with another file from that dotfiles repo:
  links = { ".config/kitty/kitty.conf" = "config/kitty/minimal.conf"; };
  # Force source per app: "nix" | "native" | "skip"
  sources = { kitty = "native"; };
}
```
Then `git add users/alice.nix` (flakes see tracked files only), `molnios` or `sudo nixos-rebuild switch --flake .`.

## New app
1. Package source order: nixpkgs -> project flake (`inputs.nixpkgs.follows = "nixpkgs"`) -> own `pkgs/<name>.nix` from `flake = false` source (also when project flake does not build). Check `pkgs/by-name` in locked nixpkgs first.
2. Entry in `modules/home/registry.nix`:
```nix
myapp = { file = apps + "/myapp.nix"; on = [ "linux" ]; gui = true;
          native = { pacman = [ "myapp" ]; apt = [ "myapp" ]; }; };
```
   No config needed: `pkgs = p: [ p.myapp ];` instead of `file`.
3. Config: `modules/home/apps/myapp.nix`. Live dotfile: `molni.links.".config/myapp/x.conf" = "config/myapp/x.conf";`. Absolute paths in dotfile: write `@HOME@`, use `molni.templates`.
4. Add `"myapp"` to profile (`profiles/*.nix`) or user `apps`.

## New machine
`molnios.sh` creates `hosts/<hostname>/` from template + users line. NixOS: copies `/etc/nixos/hardware-configuration.nix` there, stages with `git add -f` (git-ignored, never commit).
Kernel, GPU, bootloader = machine stuff -> `hosts/<host>/configuration.nix`. Example (CachyOS, x86-64-v3 CPU, cached on lantian Hydra):
```nix
boot.kernelPackages = pkgs.cachyosKernels.linuxPackages-cachyos-bore-lto-x86_64-v3;
```

## Checks
```bash
tests/eval-all.sh MolniPC                                   # eval, nothing built
nix build .#checks.x86_64-linux.unit .#checks.x86_64-linux.hypr3d-sampling
nix run nixpkgs#bats -- tests/                              # molnios-install
```
