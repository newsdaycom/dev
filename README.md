# Newsday Dev Computer Setup

Bootstrap scripts for newly issued, newly imaged Newsday developer laptops.

These scripts assume modern Apple Silicon Macs managed by Newsday IT. They are designed to be safe to rerun, and they account for applications that may already be installed before the laptop is issued.

## Main macOS Setup

Installs Homebrew when missing, configures the Homebrew shell environment, installs required CLI tools, enables Corepack/Yarn support, and installs missing GUI applications.

Required CLI tools:

- `awscli`
- `node@24`
- `python`

Best-effort GUI applications:

- MySQL Workbench
- Firefox
- Sublime Text
- Postman
- Cyberduck
- Visual Studio Code
- Docker

If a GUI app is already present in `/Applications` or `/System/Applications`, the setup script skips that app instead of failing.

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
