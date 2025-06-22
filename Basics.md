## Prerequisites

Assuming *Debian* and derivatives: #TODO add other distro guides

1. Install prerequisites

    ``` Bash
    sudo apt install build-essential wget curl gpg apt-transport-https git
    ```

1. Unfortunately, for now also install *Flatpak* and add FlatHub repo (for Telegram 🤬)

    ``` Bash
    sudo apt install flatpak
    flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
    ```

1. Make `~/Projects`

    ``` Bash
    mkdir ~/Projects && cd ~/Projects
    ```

1. Clone this repo there

    ``` Bash
    git clone git@github.com:RayChimera/configs.git && cd ~/Projects/configs
    ```

1. Following commands assume you are running them from `~/Projects/configs`

## Shell

1. Install a shell (*zsh*/*fish*). Assuming *Debian*/*Ubuntu*:
```sudo apt install zsh fish```

1. [Install FiraCode font](https://github.com/ryanoasis/nerd-fonts/releases/download/v3.4.0/FiraCode.zip)

1. Now choose between *zsh* and *fish* (checkmark shows default)

### *zsh*

1. [Install](https://ohmyz.sh/#install) *oh-my-zsh* with *curl*:

    ``` Bash
    sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
    ```

1. Make a symlink to *zsh* config

    ``` Bash
    ln -s ~/Projects/configs/configs/zsh/.zshrc ~/.zshrc
    ```

1. Install *Powerlevel10k*

    ``` Bash
    git clone --depth=1 <https://github.com/romkatv/powerlevel10k.git> "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k"
    ```

1. Make a symlink to *Powerlevel10k* config

    ``` Bash
    ln -s ~/Projects/configs/configs/zsh/.p10k.zsh ~/.p10k.zsh
    ```

### *fish* :white_check_mark:

1. Install *fish*:

    ``` Bash
    sudo apt install fish
    ```

1. Download & install *Fisher* (run from `fish` itself, `bash` will complain about the wrong syntax):

    ``` Bash
    curl -sL https://raw.githubusercontent.com/jorgebucaran/fisher/main/functions/fisher.fish | source && fisher install jorgebucaran/fisher
    ```

1. Install Tide

    ``` Bash
    fisher install IlanCosman/tide@v6
    ```

1. Configure Tide

    Run script from `scripts/tide-config.sh`, it will set up the necessary environment

### Continue with setting up shell

1. Get all shells paths:
```cat /etc/shells```

1. Set preferred shell:

* For *zsh*: `chsh -s /bin/zsh chimera`
* For *fish*: `chsh -s /usr/bin/fish chimera`

## Helix

> Helix usage manual is [here](https://docs.helix-editor.com/usage.html)

1. [Install](https://docs.helix-editor.com/package-managers.html) *Helix*:

    * From PPA (`Ubuntu`):

    ``` Bash
    sudo add-apt-repository ppa:maveonair/helix-editor
    sudo apt update && sudo apt install helix
    ```

1. Make a symlink to configs

    ``` Bash
    ln -s ~/Projects/configs/configs/helix ~/.config/helix     
    ```

## VSCode

> Don't forget to choose an appropriate profile in VSCode! Configs are synchronized via *GitHub* profile, *NOT* *Microsoft* one

1. [Add](https://code.visualstudio.com/docs/setup/linux#_install-vs-code-on-linux) the repo:

    Run script from `scripts/vscode-repo.sh`, it will set up the repo

1. Install VSCode:

    ``` Bash
    sudo apt update && sudo apt install code
    ```

## 1Password

1. [Add](https://support.1password.com/install-linux/#debian-or-ubuntu) the repository

    Run script from `scripts/1password-repo.sh`, it will set up the repo

1. Install *1Password*

    ``` Bash
    sudo apt update && sudo apt install 1password
    ```

<!-- 1. Make a symlink to configs

    ``` Bash
    ln -s ~/Projects/configs/configs/1Password/settings.json ~/.config/1Password/settings/settings.json
    ``` -->
