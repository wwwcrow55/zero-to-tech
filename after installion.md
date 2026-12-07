# To change sourece

sudo nano /etc/apt/sources.list.d/debian.sources

```
Types: deb
URIs: http://mirrors.ustc.edu.cn/debian
Suites: trixie trixie-updates
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg

Types: deb
URIs: http://mirrors.ustc.edu.cn/debian-security
Suites: trixie-security
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg
```

**or**

sudo bash <(curl -sSl https://linuxmirrors.cn/main.sh)

# Deb Multimedia

sudo nano /etc/apt/sources.list.d/deb-multimedia.list

```
# 默认注释了源码仓库，如有需要可自行取消注释
deb http://mirrors.ustc.edu.cn/deb-multimedia/ trixie main non-free
#deb-src http://mirrors.ustc.edu.cn/deb-multimedia/ trixie main non-free
deb http://mirrors.ustc.edu.cn/deb-multimedia/ trixie-backports main
#deb-src http://mirrors.ustc.edu.cn/deb-multimedia/ trixie-backports main
```
wget https://mirrors.ustc.edu.cn/deb-multimedia/pool/main/d/deb-multimedia-keyring/deb-multimedia-keyring_2024.9.1_all.deb

sudo apt-get install ./deb-multimedia-keyring_2024.9.1_all.deb
# To mount disk automatically

sudo blkid

sudo nano /etc/fstab

# To synchronize time between two systems

sudo timedatectl set-local-rtc 1

# NVIDIA driver

sudo apt install build-essential linux-headers-$(uname -r) dkms nvidia-detect

sudo apt install nvidia-driver firmware-misc-nonfree
