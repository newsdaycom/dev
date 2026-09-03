# Newsday Dev Computer Setup

Bootstrap scripts for newly issued, newly imaged Newsday developer laptops.

These scripts assume modern Apple Silicon Macs managed by Newsday IT. They are designed to be safe to rerun, and they account for applications that may already be installed before the laptop is issued.

## Main macOS Setup

Runs from a simple Bash invocation, installs Oh My Zsh first when missing, then continues the remaining setup in zsh. The zsh phase installs Homebrew when missing, configures the shell environment, installs required CLI tools, enables Corepack/Yarn support, and installs missing GUI applications.

Required CLI tools:

- `awscli`
- `node@24`
- `python`

Best-effort GUI applications:

- MySQL Workbench
- iTerm2
- Firefox
- Google Chrome
- Spotify
- Sublime Text
- Postman
- Cyberduck
- Visual Studio Code
- Docker
- ChatGPT
- Zoom
- Adobe Creative Cloud
- Microsoft Office 365

If a GUI app is already present in `/Applications` or `/System/Applications`, the setup script skips that app instead of failing. Package-style installers such as Zoom, Adobe Creative Cloud, and Microsoft Office 365 also use known installed app or folder paths to avoid reinstalling IT-provided software.

Additional best-effort developer tools:

- Codex CLI

Run:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/newsdaycom/dev/master/osx_setup/dev_setup)"
```

## GitHub Keys

Generates a dedicated `ed25519` SSH key for GitHub at `~/.ssh/github`, adds a `github.com` block to `~/.ssh/config`, and prints the public key.

The script will not overwrite an existing `~/.ssh/github` key.

Run:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/newsdaycom/dev/master/osx_setup/github-keygen)"
```

Copy the public key printed by the script and add it to your GitHub account.

## Notes

These commands execute scripts directly from this repository's `master` branch. Review the scripts first when making changes or troubleshooting setup behavior.

The setup script uses Node 24 and Corepack. Yarn is activated through Corepack instead of being installed globally with `sudo npm`.

ChatGPT is installed as the desktop app. Codex is installed as the terminal CLI exposed through the `codex` command.

The setup script starts in Bash only long enough to install Oh My Zsh, then hands off to zsh for the rest of the workstation setup.

The zsh phase writes Homebrew and Node path setup to `~/.newsday-dev-env`, then sources that file from both `~/.zprofile` and `~/.zshrc` so login shells and Oh My Zsh interactive shells get the same environment.
