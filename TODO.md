# TODO

Open issues and planned improvements for this repo. Confirm before
implementing anything not listed here.

## Done

- [x] `server/send/` deleted entirely (send.md, docker-compose.yaml, .env) — unused.
- [x] `dotfiles/init.lua` deduplicated — second copy of "BASIC SETTINGS" removed.
- [x] `programmer` file deleted — README's scoop list is the single source.
- [x] README: fixed dangling backslash in restic command, `Geninstallering`
  demoted to `##`, dangling bullet removed. Index ("Indholdsfortegnelse")
  added to README.
- [x] `local_copilot.md` normalized to LF; `video_cleaning.md` got a title.
- [x] `.gitignore` extended with `.venv/`, `__pycache__/`, `*.log`.
- [x] `davmail.mode=O365Graph` verified against the official DavMail
  `davmail.properties` — `O365Graph` is a valid gateway mode. No change needed.
- [x] `AGENTS_EXAMPLE.md` decision: kept as a personal writing-style template,
  NOT renamed to `AGENTS.md`. Still untracked — commit or delete at your leisure.

## Open

- [x] **Backup locations reviewed** — `Videoklip`, `Hentet`, and Bottles removed
  from `PATHS` in `backup.sh` (videos on external storage, downloads
  re-downloadable, wine prefixes reinstallable). Noted in `backup.md` and as a
  comment in `backup.sh`.
- [ ] **Test the `backup.sh` changes** — run the script and verify: xdg-user-dir
  paths resolve correctly, missing paths produce the loud WARNING and are skipped
  without aborting, restic runs quiet, backup + forget succeed. Do this before
  relying on the backup.
- [ ] **Set up reMarkable and MagicQ in Bottles** — Bottles is no longer backed
  up, so these need to be set up again manually after a reinstall. Document the
  steps.
- [x] **`backup.md`: "testing the backup" section added** — level 3 only (VM
  clean-room reinstall drill), committed in 2eccecc.
- [x] **DUMP_DIR in `backup.sh` — investigated, closed as works-as-intended.** The
  dump dir is in `PATHS` unconditionally but only created when `pkexec` exists,
  so on a system without Polkit restic would abort on the missing path. Not an
  issue on the target setups: Fedora KDE and openSUSE KDE Plasma both ship
  pkexec, kwallet-query, libnotify and restic, and use the Danish XDG dirs.
  The script is not portable to Ubuntu/GNOME or English locales (no
  kwallet-query, English XDG dir names, flatpak dirs missing until apps are
  installed), but those are not target setups. No change made; exit on
  failure stays.
- [ ] **Consider where programs should live** — propose a layout (e.g. all
  scripts under `scripts/`, configs under their own dirs) and confirm before
  moving anything.
- [ ] **README empty sections** — `WSL` and `Linux (Fedora)` headings have no
  content. Fill in or remove (deliberately left in place for now).
- [ ] **`backup.md` vs `backup.sh` mismatch** — backup.md omits the extra paths
  (`Hentet`, `Skrivebord`, `Billeder`, `Videoklip`, `Dokumenter`), the retention
  policy (`forget --keep-* --prune`), and the NetworkManager dump mechanism.
- [ ] **Undocumented areas** — `jellyfin/`, `mail/` (DavMail), `helper_scripts/`
  (usage + Mistral API key handling + ffmpeg dependency), `dotfiles/`.
- [ ] **Language consistency** — docs are mixed Danish/English; pick one or
  note per-file language.
- [ ] **`helper_scripts/transcribe_to_srt_mistral.py`** — no top-level error
  handling (raw tracebacks); assumes `choices[0].message.content` is a string;
  document the ffmpeg dependency.
- [ ] **`jellyfin/compose.yaml`** — container runs as root (no PUID/PGID),
  `8096` published on all interfaces, no healthcheck.

## Explicitly NOT doing

- `server/send/.env` is gone with the directory; nothing to gitignore — personal
  repo, and it contained only public URLs anyway.
- `backup.sh` exiting on failure (`set -e`) is intended. No change to that
  behaviour.
