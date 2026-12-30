# comus3: an apt repository

Signed packages for Debian 13 and Ubuntu 24.04 or newer (amd64): tapebox.
Each one is built from the public release tag of its own repository, by its `packaging/deb/build.sh`.

## Use it

    sudo apt install curl
    sudo curl -fsSL -o /etc/apt/keyrings/comus3.gpg https://raw.githubusercontent.com/comus3/apt-repo/main/comus3.gpg
    gpg --show-keys /etc/apt/keyrings/comus3.gpg      # must show 4BDE3930551EC3D27840CE0A7702B773B70EA306
    echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/comus3.gpg] https://raw.githubusercontent.com/comus3/apt-repo/main ./" | sudo tee /etc/apt/sources.list.d/comus3.list
    sudo apt update

Then `sudo apt install` by name. Updates come with `sudo apt upgrade`.

On Arch, use the pacman repository instead: https://github.com/comus3/arch-repo

This branch is rewritten at each publication (one commit, no history of old packages).
