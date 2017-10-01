# Windows
Requires 64-bit Windows.
1. Download latest prebuilt binaries from Releases.
2. Unpack it. 
3. Execute ss-qt5.exe
# GNU/Linux
## Fedora/Red Hat Enterprise Linux
The Copr builds RPMs for latest Fedora and RHEL 7. If you're using other RHEL-based distributions such as CentOS and Scientific Linux, you can just use the EPEL repo in Copr (also, please ensure you've already enabled EPEL repository).

You can enable the repo via dnf:

***
* sudo dnf copr enable librehat/shadowsocks
* sudo dnf update
* sudo dnf install shadowsocks-qt5
***
