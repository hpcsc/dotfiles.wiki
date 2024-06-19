### To generate a Brewfile for backup

```
./bundle-dump.sh
```

### To backup list of VSCode extensions

```
./others/common/vscode-backup-extensions.sh
```

### Setup a new machine

1. Update macOS to the latest version with the App Store
2. Install Xcode from the App Store, open it and accept the license agreement
3. Install macOS Command Line Tools by running `xcode-select --install`
4. Install Mac GPG/GnuPG for OS X from https://gnupg.org/download/ . This is to fix the issue of gpg not found during asdf installation (https://stackoverflow.com/questions/39494631/gpg-failed-to-sign-the-data-fatal-failed-to-write-commit-object-git-2-10-0)
5. Execute `sudo vim /etc/shells`, append `/opt/homebrew/bin/zsh` at the end of the file and save. `/opt/homebrew/bin/zsh` is the symlink created by Homebrew and in order to be able to change default shell to this, it needs to be in the list of valid shells (`/etc/shells`)
6. Install [HomeBrew](https://brew.sh/)
7. Execute `git clone https://github.com/hpcsc/dotfiles ~/dotfiles && cd ~/dotfiles && ./up.sh`
8. Make ZSH the default shell environment: `chsh -s $(which zsh)`
9. Install VSCode
10. Execute `./others/macos/vscode/setup.sh` to configure VSCode
11. Setup SSH
- Copy public and private SSH keys to `~/.ssh` and make sure they're set to `600`
- Execute

```
cp ./others/common/git/.gitconfig-personal.template ~/.gitconfig-personal
cp ./others/common/git/.gitconfig-personal.template ~/.gitconfig-work   # if this is a work machine
```

Update above `~/.gitconfig-personal` and `~/.gitconfig-work` with correct settings (.i.e. key id, email)

12. Setup GPG
- If moving GPG from another computer over:
    - In the other computer, execute `./others/common/backup-gpg.sh` to back up GPG to `./tmp/gpg` folder
    - Copy above `./tmp/gpg` from the other computer over to the new computer
    - Execute `./others/common/restore-gpg.sh path/to/gpg/folder` to restore GPG keys in the new computer
- If generating new GPG keys, follow instructions at https://docs.github.com/en/authentication/managing-commit-signature-verification/generating-a-new-gpg-key
13. Restart computer to finalize the process

### Checklist after setup

- Install Dropbox
- Install Alfred, set preferences folder to Alfred folder in Dropbox
- Install Obsidian, open Obsidian folder in Dropbox as vault
- Install Jetbrains Toolbox
    - Import settings from Dropbox: File -> Manage IDE Settings -> Import Settings
- Install [Rectangle](https://rectangleapp.com/), import settings from Dropbox
- Docker, .NET, Rust, KeepingYouAwake, Bartender, Kap, Flameshot
- Enable `Use F1, F2, etc keys as standard function keys` in Keyboard settings
- Remap Capslock to Ctrl (Keyboard settings -> Modifier Keys)
