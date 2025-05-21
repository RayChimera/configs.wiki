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
    mkdir ~/Projects
    ```

1. Clone this repo there

    ``` Bash
    git clone git@github.com:RayChimera/configs.git && cd ~/Projects/configs
    ```

1. Following commands assume you are running them from `~/Projects/configs`

## Shell

1. Install a shell (*zsh*/*fish*). Assuming *Debian*/*Ubuntu*:
```sudo apt install zsh fish```

2. Now choose between *zsh* and *fish* (checkmark shows default)

### *zsh* :white_check_mark:

1. [Install](https://ohmyz.sh/#install) *oh-my-zsh* with *curl*:

    ``` Bash
    sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
    ```

1. Make a symlink to *zsh* config

    ``` Bash
    ln -s ~/Projects/configs/configs/zsh/.zshrc ~/.zshrc
    ```

1. [Install fonts](https://github.com/romkatv/powerlevel10k#meslo-nerd-font-patched-for-powerlevel10k)
1. Install *Powerlevel10k*

    ``` Bash
    git clone --depth=1 <https://github.com/romkatv/powerlevel10k.git> "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k"
    ```

1. Make a symlink to *Powerlevel10k* config

    ``` Bash
    ln -s ~/Projects/configs/configs/zsh/.p10k.zsh ~/.p10k.zsh
    ```

### *fish*

1. Install *fish*:

    ``` Bash
    sudo apt install fish
    ```

1. Download & install *Fisher*:

    ``` Bash
    curl -sL https://raw.githubusercontent.com/jorgebucaran/fisher/main/functions/fisher.fish | fisher install jorgebucaran/fisher
    ```

1. Install Tide

    ``` Bash
    fisher install IlanCosman/tide@v6
    ```

1. Configure Tide

    ``` Bash
    tide configure --auto --style=Rainbow --prompt_colors='True color' --show_time='24-hour format' --rainbow_prompt_separators=Round --powerline_prompt_heads=Round --powerline_prompt_tails=Round --powerline_prompt_style='Two lines, character and frame' --prompt_connection=Dotted --powerline_right_prompt_frame=No --prompt_connection_andor_frame_color=Lightest --prompt_spacing=Sparse --icons='Many icons' --transient=No
    ```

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

    ``` Bash
    wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > packages.microsoft.gpg
    sudo install -D -o root -g root -m 644 packages.microsoft.gpg /etc/apt/keyrings/packages.microsoft.gpg
    echo "deb [arch=amd64,arm64,armhf signed-by=/etc/apt/keyrings/packages.microsoft.gpg] https://packages.microsoft.com/repos/code stable main" |sudo tee /etc/apt/sources.list.d/vscode.list > /dev/null
    rm -f packages.microsoft.gpg
    ```

1. Install VSCode:

    ``` Bash
    sudo apt update && sudo apt install code
    ```

## 1Password

> #TODO Check if this way of porting configs work at all

1. [Add](https://support.1password.com/install-linux/#debian-or-ubuntu) the repository

    ``` Bash
    curl -sS https://downloads.1password.com/linux/keys/1password.asc | sudo gpg --dearmor --output /usr/share/keyrings/1password-archive-keyring.gpg
    echo 'deb [arch=amd64 signed-by=/usr/share/keyrings/1password-archive-keyring.gpg] https://downloads.1password.com/linux/debian/amd64 stable main' | sudo tee /etc/apt/sources.list.d/1password.list
    sudo mkdir -p /etc/debsig/policies/AC2D62742012EA22/
    curl -sS <https://downloads.1password.com/linux/debian/debsig/1password.pol> | sudo tee /etc/debsig/policies/AC2D62742012EA22/1password.pol
    sudo mkdir -p /usr/share/debsig/keyrings/AC2D62742012EA22
    curl -sS <https://downloads.1password.com/linux/keys/1password.asc> | sudo gpg --dearmor --output /usr/share/debsig/keyrings/AC2D62742012EA22/debsig.gpg
    ```

1. Install *1Password*

    ``` Bash
    sudo apt update && sudo apt install 1password
    ```

1. Make a symlink to configs

    ``` Bash
    ln -s ~/Projects/configs/configs/1Password/settings.json ~/.config/1Password/settings/settings.json
    ```
