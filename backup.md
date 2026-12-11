# Backup

The backup script [`backup.sh`](backup.sh) simplifies my backup process. It uses `restic`. It allows for multiple repositories in different locations if they use the same password. The password must live in your kde wallet under `restic` > `backup`.

The script backs up the following:
- Personal files from `$HOME/Sync`, `Skrivebord`, `Billeder`, `Dokumenter`
- Browser data: Firefox, Brave
- Flatpak apps: Brave, Chatterino, Signal
- SSH keys, GPG keys, KWallet
- NetworkManager connections

Videos (`Videoklip`), downloads (`Hentet`), and Bottles are intentionally not
backed up: videos live on external storage, downloads are re-downloadable, and
Bottles wine prefixes are huge and reinstallable.

Run [`backup.sh`](backup.sh).

For restoring the backup see [`restore.md`](restore.md).

## Testing the backup

Run this once, outside of any emergency, to find kinks in the setup. It is not a routine check.

1. Create a fresh Fedora VM and copy the restic repository into it, from the external drive or from Nextcloud. Keep the KWallet password handy.
2. Install restic in the VM and list the snapshots to unlock the repository:
   ```sh
   restic -r <repo> snapshots
   ```
3. Restore the latest snapshot as described in [`restore.md`](restore.md).
4. Follow the setup guide in [`README.md`](README.md) step by step and write down everything that is missing or does not work.
5. Verify the restored data offline: SSH keys with `ssh -T git@github.com`, GPG keys with `gpg --list-secret-keys`, and spot-check personal files.

Never launch a restored, account-bound app such as Signal while the original installation still exists. The two clones share one identity and can conflict. Verify such data offline instead, for example by inspecting Signal's sqlite database. In a real disaster the original is gone, so launching the restore is then safe.

Known kinks to expect: KWallet is encrypted with the old wallet password, DavMail OAuth tokens are not part of the backup so mail needs re-authentication, and the Nextcloud repository needs working credentials.
