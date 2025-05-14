> Installing important non-directly coding-related programs

## Firefox

> Configs are synchronized automatically

1. [Add](https://support.mozilla.org/en-US/kb/install-firefox-linux#w_install-firefox-deb-package-for-debian-based-distributions-recommended) the repo:

    ``` Bash
    sudo install -d -m 0755 /etc/apt/keyrings
    wget -q https://packages.mozilla.org/apt/repo-signing-key.gpg -O- | sudo tee /etc/apt/keyrings/packages.mozilla.org.asc > /dev/null
    gpg -n -q --import --import-options import-show /etc/apt/keyrings/packages.mozilla.org.asc | awk '/pub/{getline; gsub(/^ +| +$/,""); if($0 == "35BAA0B33E9EB396F59CA838C0BA5CE6DC6315A3") print "\nThe key fingerprint matches ("$0").\n"; else print "\nVerification failed: the fingerprint ("$0") does not match the expected one.\n"}'
    echo "deb [signed-by=/etc/apt/keyrings/packages.mozilla.org.asc] https://packages.mozilla.org/apt mozilla main" | sudo tee -a /etc/apt/sources.list.d/mozilla.list > /dev/null
    echo '
    Package: *
    Pin: origin packages.mozilla.org
    Pin-Priority: 1000
    ' | sudo tee /etc/apt/preferences.d/mozilla
    ```

1. Install Firefox

    ``` Bash
    sudo apt update && sudo apt install firefox
    ```

## Telegram

> Settings sync #TODO (is it even needed?)

1. Install via Flatpak

    ``` Bash
    flatpak install flathub org.telegram.desktop
    ```

## Spotify

> Not officially available in Russia, so I had to use [OMGUbuntu](https://www.omglinux.com/how-to-install-spotify-on-linux/). Configs sync is not required

1. Install the repo

    ``` Bash
    curl -sS https://download.spotify.com/debian/pubkey_C85668DF69375001.gpg | sudo gpg --dearmor --yes -o /etc/apt/trusted.gpg.d/spotify.gpg
    echo "deb <http://repository.spotify.com> stable non-free" | sudo tee /etc/apt/sources.list.d/spotify.list
    ```

2. Install Spotify

    ``` Bash
    sudo apt update && sudo apt install spotify-client
    ```

