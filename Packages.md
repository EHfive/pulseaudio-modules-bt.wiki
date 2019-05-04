**Don't forget to restart pulseaudio after installing.**

If you got some problems when using precompiled or outdated binaries/packages, search exist issues or build binaries/packages from latest sources yourself or contact packagers, before open a new issue here.

## Arch
### AUR
 [libldac](https://aur.archlinux.org/packages/libldac/)

 [pulseaudio-modules-bt-git](https://aur.archlinux.org/packages/pulseaudio-modules-bt-git/)

 [fdk-aac-free](https://aur.archlinux.org/packages/fdk-aac-free) alternative library for AAC(-LC) support 

### archlinuxcn repo
https://wiki.archlinux.org/index.php/unofficial_user_repositories#archlinuxcn
```
sudo pacman -Sy pulseaudio-modules-bt-git libldac
```
## Ubuntu 18.04, 18.10
https://launchpad.net/~eh5/+archive/ubuntu/pulseaudio-a2dp
```
sudo add-apt-repository ppa:eh5/pulseaudio-a2dp
sudo apt-get update
sudo apt-get install libavcodec-dev libldac pulseaudio-module-bluetooth
```

## Nix
https://nixos.wiki/wiki/Bluetooth#Enabling_extra_codecs

https://github.com/NixOS/nixpkgs/tree/master/pkgs/applications/audio/pulseaudio-modules-bt ( [by adisbladis](https://github.com/EHfive/pulseaudio-modules-bt/issues/3#issuecomment-421677523) )

## Fedora
https://github.com/EHfive/pulseaudio-modules-bt/issues/20#issuecomment-461503659 (by @gombosg)

The RPMFusion build doesn't support the AAC codec due to licensing restrictions. Please build your own if you need AAC support.
Enable the [RPMFusion](https://rpmfusion.org/Configuration) (free) repository.
Then install the package and restart Pulseaudio:
```
sudo dnf install pulseaudio-module-bluetooth-freeworld --allowerasing
pulseaudio -k
``` 

## Gentoo
