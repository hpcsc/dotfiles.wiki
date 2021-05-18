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
5. Execute `sudo vim /etc/shells`, append `/usr/local/bin/zsh` at the end of the file and save. `/usr/local/bin/zsh` is the symlink created by Homebrew and in order to be able to change default shell to this, it needs to be in the list of valid shells (`/etc/shells`)
6. Execute `git clone https://github.com/hpcsc/dotfiles ~/dotfiles && cd ~/dotfiles && ./up.sh`
7. Make ZSH the default shell environment: `chsh -s $(which zsh)`
8. Run `./others/macos/iterm/setup.sh` to let iterm load settings from dotfiles
9. Execute `./others/macos/install-gui-apps.sh` to install GUI applications
10. Execute `./others/macos/vscode/setup.sh` to configure VSCode
11. Install Path Finder and execute `./others/macos/PathFinder/setup.sh` to configure Path Finder
12. Install Spectacle and execute `./others/macos/Spectacle/setup.sh` to configure Spectacle
13. Restart computer to finalize the process

### Checklist after setup

- Install .NET Core, Authy, Boostnote, Jetbrains Toolbox, Path Finder, KeepingYouAwake, Spectacle, Bartender, Flux, Kap, Alfred
- Enable "Use F1, F2, etc keys as standard function keys" in Keyboard settings
- Copy public and private SSH keys to `~/.ssh` and make sure they're set to `600`
- Remap Capslock to Ctrl (Keyboard settings -> Modifier Keys)
