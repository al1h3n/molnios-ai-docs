# Open issues (2026-12-14)

Fixed ones removed; history = commit messages on `claude/audit-dec-2026`.
Each block pastes into GitHub issue as is.

## 1. Passwordless root via sudo rules
- Repo: molnixos. Status: open, owner decision (PLAN X7).
- `modules/nixos/system/sudo.nix`: NOPASSWD on `nvim`, `systemctl`, `ln`. `sudo nvim` -> `:!sh` = root shell, no password. `sudo ln -sf` replaces any system file.
- Fix: keep NOPASSWD only for `reboot`, `poweroff`, `nixos-rebuild`. Edit root files with `sudoedit` (`SUDO_EDITOR=nvim`).

## 2. Daily flake.lock CI runs only from default branch
- Repo: molnixos. Status: open until merge.
- `.github/workflows/update-flake.yml` (cron) runs only on default branch (`main`). Until v2 lands on `main`, run it by hand (Actions -> update-flake -> Run workflow) or make v2 branch default.
- Machines: `autoUpgrade` + `molnios --update` only pull; no local `nix flake update` (`-fu` forces it).

## 3. OBS rebuilt locally on nixpkgs bumps
- Repo: molnixos. Status: open, optional.
- `cudaSupport = true` (needed: driver runpath for NVENC, NixOS wiki) changes derivation -> no cache hit. ffmpeg-full override removed (default ffmpeg has SVT-AV1, AOM, x265, NVENC).
- Try if build time hurts: stock `obs-studio` + `LD_LIBRARY_PATH=/run/opengl-driver/lib`, check NVENC encoders appear.

## 4. Hypr3D fixes not upstream
- Repo: molnixos (+ samine825/Hypr3D). Status: open.
- `pkgs/hypr3d-untextured-materials.patch`, `pkgs/hypr3d-texture-filtering.patch` rebased on upstream `1e9559c`.
- After `nix flake update hypr3d`: `nix build .#checks.x86_64-linux.hypr3d-sampling`. Patch fails -> apply rejected hunk by hand in source copy, regenerate with `diff -ruN a b`.
- Send both fixes upstream, then delete patches.

## 5. anifetch prints `trace: ... (all files in directory)` every eval
- Repo: upstream Notenlish/anifetch. Status: open (upstream).
- Issue text: "`nix/package.nix` line 13 wraps source in `fs.trace`, which prints whole file set on every evaluation of any flake using anifetch. Please drop `fs.trace` (keep `fs.toSource`)."

## 6. Old env var aliases
- Repo: molnixos. Status: remove after 2027-06.
- `modules/home/core.nix` still exports `L_PATH`, `SHARED_PATH`, `SHARED_MEDIA_PATH`. Delete those three lines then. New names: see HOWTO.md.

## 7. icons-src.nix fetches master without hash
- Repo: molnixos. Status: open (module off).
- `modules/home/apps/icons-src.nix`: `builtins.fetchTarball` of `master` = impure, refetched hourly. Pin with `fetchFromGitHub` + `rev` + `hash` before enabling `icons-custom`.

## 8. Noctalia templates write into live-linked dotfiles
- Repo: molnios-shared. Status: watch.
- Noctalia appends its lines when missing (kitty, yazi: committed). After enabling another template: `git status` in shared checkout, commit what it added, else `git pull --ff-only` may refuse.
