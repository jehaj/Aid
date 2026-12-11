# Aid
Guide til opsætning af min PC (til mig).

## Indholdsfortegnelse
- [README.md](README.md) — denne opsætningsguide
- [backup.md](backup.md) + [backup.sh](backup.sh) + [restore.md](restore.md) — sikkerhedskopi med restic
- [video_cleaning.md](video_cleaning.md) — oprensning af video med ffmpeg
- [local_copilot.md](local_copilot.md) — lokal AI-copilot
- [TODO.md](TODO.md) — åbne opgaver og forbedringer
- [jellyfin/](jellyfin/) — docker compose til Jellyfin
- [mail/](mail/) — DavMail via docker compose
- [helper_scripts/](helper_scripts/) — transskriptionsscript (Mistral)
- [dotfiles/](dotfiles/) — Neovim konfiguration

## Setup

### Windows
#### Windows 11 N
Hvis man henter N udgaven af Windows, så skal man bagefter hente Media Feature Pack for at det fungerer optimalt. Dertil kan man bruge CLI (eller GUI). Brug
```PowerShell
DISM /Online /Get-Capabilities
```
til at få fat i navnet og
```PowerShell
Dism /Online /Add-Capability /CapabilityName:<name>
```
til at installere det.

Min foretrækne browser er i øjeblikket `Firefox`. Dens installer kan hentes
med dette direkte link 
[mozilla.org](https://download.mozilla.org/?product=firefox-latest-ssl&os=win64&lang=da). Man kan hente den i PowerShell med
```PowerShell
IWR -OutFile FirefoxSetup.exe "https://download.mozilla.org/?product=firefox-latest-ssl&os=win64&lang=da"
```

Efter man har logget ind i Firefox hentes udvidelserne automatisk via Sync.

Jeg har derudover brug for andre apps og værktøjer. Det er dejlig nemt at gøre 
med `scoop` [scoop.sh](https://scoop.sh/). Når det er sat op installeres
de nødvendige apps med

```
scoop install 7zip anaconda3 anki aria2 dark diff-pdf discord dotnet-sdk emacs ffmpeg freeplane fzf geogebra git go gradle-bin hwinfo hyperfine inkscape innounp JetBrains-Mono libreoffice mattermost mingw mumble ncspot neovim nodejs-lts obs-studio obsidian okular pnpm powertoys python qalculate qpdf raspberry-pi-imager restic ripgrep rufus rustup-gnu speedcrunch sublime-text sweethome3d syncthing syncthingtray tealdeer temurin-lts-jdk tokei typst umlet vcredist2022 vim vimtutor vlc vmware-workstation-player-np vscode wireguard-np yt-dlp zoom
```

Husk at slå automatiske opdateringer fra VLC, Zoom, Mattermost, PowerToys og VSCode.

Derudover skal jeg huske
- Generere nye ssh-nøgler
- Indstille GitHub og GitLab til at bruge disse
- Indstille `ssh-agent`, så jeg slipper for at huske koderne
Dertil henviser jeg til 
[docs.github.com](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent).

Jeg er meget glad for `JetBrains` produkter, som jeg har mulighed for at bruge
gennem studiet. En nem måde at håndtere dem på er gennem `Toolbox App` 
[jetbrains.com](https://www.jetbrains.com/toolbox-app/).

WSL



### Linux (Fedora)


## Vedligeholdelse

Da `scoop` bruges på Windows, kan programmerne også nemt opdateres med
```
scoop update *
```
og fjerne tidligere installationsprogrammer med
```
scoop cleanup *
```

### Sikkerhedskopi
Jeg bruger `restic` [restic.net](https://restic.net/), som understøtter både Windows og Linux. Selve backuppet kører med [`backup.sh`](backup.sh). Hvordan man gendanner står i [`restore.md`](restore.md), og detaljer plus hvordan backup testes, står i [backup.md](backup.md).

## Geninstallering
Du skal have gemt
- Sync mappen (indeholder vigtige billeder osv.),
  - Se [backup.md](backup.md).
- SSH nøgler (lidt iffy, nogle synes du skal lade være. Det gør det simplere at sætte op),
- mails (thunderbird kan eksportere profiler)

Test gendannelsen en gang i en VM før du har brug for den, se "Testing the backup" i [backup.md](backup.md).
