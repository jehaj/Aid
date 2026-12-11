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

- [ ] **Review backup locations in `backup.sh` `PATHS`** — `Videoklip` (videos)
  should likely be excluded from restic: huge size, little value, and videos
  can live on external storage instead. Also consider `Hentet` (Downloads —
  installers etc. are usually re-downloadable) and `com.usebottles.bottles`
  (wine prefixes can be enormous). Confirm before changing `PATHS`.
  Keep: `Sync`, `Billeder`, `Skrivebord`, `Dokumenter`, browser profiles,
  Signal, `.ssh`, `.gnupg`, kwalletd, NM dump.
- [ ] **`backup.md`: add a "testing the backup" section** — scope is level 3
  only: a one-time clean-room Fedora VM reinstall drill (fresh VM, copy in the
  restic repo, restore, walk the README setup, list kinks). Restored copies
  are verified offline and never launched while the original exists (Signal
  clone conflict); real kinks to document: KWallet password, DavMail OAuth
  re-auth, Nextcloud repo credentials.
- [ ] **DUMP_DIR in `backup.sh`** — `$HOME/.config/NetworkManager/connections-dump`
  is unconditionally listed in `PATHS` (backup.sh:43), but the directory is only
  created when `pkexec` exists (backup.sh:72-73). On a system without `pkexec`
  the path does not exist and `restic backup` fails on the missing path, which
  (with `set -e`) aborts the whole run. Fix idea: build `PATHS` dynamically and
  only include `DUMP_DIR` when it exists, or create it unconditionally.
  Note: exiting on failure is intended behaviour — do not change that.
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
