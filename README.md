# Setup

## Repo setup
```shell
git config --local include.path .gitconfig
```

## setup new machine
```shell
git clone https://github.com/ppfenning92/setup.git
./setup/prepare.sh
ANSIBLE_EXECUTABLE=/bin/bash ansible-playbook setup/init.yml --ask-become-pass --ask-vault-pass -u $USER
```

## Shared SSH access

Setup authorizes the shared keypair’s public key on every machine. Debian systems install `openssh-server` and enable and start the `ssh` service. On macOS, enable Remote Login manually under Sharing in System Settings.

Anyone holding the shared private key can log in to every machine, so keep the vault password safe.

## Omarchy

With Ansible installed, skip `prepare.sh` and run the playbook directly from the setup checkout. If you use `prepare.sh` to install Ansible, it skips `pacman -Syu` when `/usr/share/omarchy` exists.

Run `ansible-playbook init.yml --ask-become-pass`. Each privileged task waits for the fingerprint prompt to time out, so the run is slow. After each timeout, sudo falls back to the password, which Ansible supplies automatically.

Run the Omarchy updater manually with `omarchy update`.

Setup makes zsh your login shell by default and configures the system zsh environment. Opt out with `-e omarchy_enable_zsh=false`.

These settings default to `false`. Enable each one with `-e NAME=true`.

- `omarchy_run_update` optionally runs the updater during setup and requires an interactive terminal with sudo access.
- `omarchy_enable_docker` installs Docker and adds your user to the `docker` group. This opt-in applies to other Arch systems too.

On Omarchy, Stow uses `--no-folding` and skips the selected Bash, btop, mise, Ghostty, Kitty, and Alacritty paths and the tmux plugins directory. Setup moves Omarchy's original tmux, Git, Starship, and Neovim configs to their respective `.bak` paths once, then stows those configs from the dotfiles repo. Setup clones TPM into `~/.config/tmux/plugins/tpm`.

On Omarchy, setup records the GitLab and GitHub host keys and enables and starts `sshd`. If UFW is active, it allows inbound SSH on TCP port 22 from `ssh_lan_cidr` (default `10.10.0.0/22`). With `--ask-vault-pass`, setup deploys the shared keypair to `~/.ssh` and adds its public key to `authorized_keys`. Setup skips key deployment and authorization when no vault password is supplied. It disables password authentication, keyboard-interactive authentication, and root login only after successfully authorizing the public key.

## Test
```shell
docker run -it -v "$PWD:/home/$(whoami)/$(basename $PWD)" --rm setup-ubuntu
```
