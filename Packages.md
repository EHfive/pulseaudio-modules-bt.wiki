* [Arch](#arch)
  * [AUR](#aur)
  * [archlinuxcn repo](#archlinuxcn-repo)
* [Ubuntu](#ubuntu)
  * [ppa:berglh/pulseaudio-a2dp](#ppaberglhpulseaudio-a2dp)
  * [ppa:eh5/pulseaudio-a2dp](#ppaeh5pulseaudio-a2dp)
* [Nix](#nix)
* [Fedora](#fedora)
* [Gentoo](#gentoo)
* [openSUSE](#opensuse)


***


**Don't forget to restart pulseaudio after installing if your package (manager) is not handling it.**

If you got some problems when using precompiled binaries/packages, please search exist issues or build binaries/packages from latest sources yourself or contact packagers, before open a new issue here.

## Arch
### AUR
 ~~[libldac](https://aur.archlinux.org/packages/libldac/)~~ (available in [extra])

 [pulseaudio-modules-bt-git](https://aur.archlinux.org/packages/pulseaudio-modules-bt-git/)

 [pulseaudio-modules-bt](https://aur.archlinux.org/packages/pulseaudio-modules-bt) (by [Hayao0819](https://github.com/EHfive/pulseaudio-modules-bt/issues/116))

 [fdk-aac-free](https://aur.archlinux.org/packages/fdk-aac-free) alternative library for (LC-)AAC support 

### archlinuxcn repo
https://wiki.archlinux.org/index.php/unofficial_user_repositories#archlinuxcn

https://github.com/archlinuxcn/repo/tree/master/archlinuxcn/pulseaudio-modules-bt-git

https://github.com/archlinuxcn/repo/tree/master/archlinuxcn/pulseaudio-modules-bt

By [BruceZhang1993](https://github.com/BruceZhang1993) & [archlinuxcn](https://github.com/archlinuxcn) community.

```
sudo pacman -Sy pulseaudio-modules-bt-git libldac

# stable release
sudo pacman -Sy pulseaudio-modules-bt libldac
```
## Ubuntu

### ppa:berglh/pulseaudio-a2dp

For Ubuntu 19.10, 20.04.

https://launchpad.net/~berglh/+archive/ubuntu/pulseaudio-a2dp (by [berglh](https://github.com/EHfive/pulseaudio-modules-bt/issues/85#issuecomment-624503956))

```
sudo add-apt-repository ppa:berglh/pulseaudio-a2dp
sudo apt update
sudo apt install pulseaudio-modules-bt libldac
```

### ppa:eh5/pulseaudio-a2dp

Not maintained.

For Ubuntu 18.04, 18.10, 19.04.

https://launchpad.net/~eh5/+archive/ubuntu/pulseaudio-a2dp
```
sudo add-apt-repository ppa:eh5/pulseaudio-a2dp
sudo apt-get update
sudo apt-get install pulseaudio libavcodec58 libldac pulseaudio-modules-bt
```

## Nix
https://nixos.wiki/wiki/Bluetooth#Enabling_extra_codecs

https://github.com/NixOS/nixpkgs/tree/master/pkgs/applications/audio/pulseaudio-modules-bt (by [adisbladis](https://github.com/EHfive/pulseaudio-modules-bt/issues/3#issuecomment-421677523))

## Fedora

https://github.com/EHfive/pulseaudio-modules-bt/issues/68#issue-476430537

Note: on Fedora 30 and above, the package supports LDAC and AAC (via `fdk-aac-free`). Due to licensing restrictions, it doesn't support `fdk-aac` found in the nonfree RPMFusion repos - you have to create your own build for that.

Enable the [RPMFusion](https://rpmfusion.org/Configuration) (free) repository.
Then install the package and restart Pulseaudio:

```bash
sudo dnf install pulseaudio-module-bluetooth-freeworld --allowerasing

pulseaudio -k
``` 

On Fedora Silverblue (rpm-ostree):

```bash
rpm-ostree override remove pulseaudio-module-bluetooth --install pulseaudio-module-bluetooth-freeworld
```

By https://github.com/gombosg

## Gentoo

https://packages.gentoo.org/packages/media-sound/pulseaudio-modules-bt

## openSUSE

https://github.com/EHfive/pulseaudio-modules-bt/issues/72#issuecomment-569095885