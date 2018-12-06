## AUR
 [libldac](https://aur.archlinux.org/packages/libldac/)<sup>AUR</sup>  [libldac-git](https://aur.archlinux.org/packages/libldac-git/)<sup>AUR</sup>

 [pulseaudio-modules-bt-git](https://aur.archlinux.org/packages/pulseaudio-modules-bt-git/)<sup>AUR</sup>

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

## Fedora COPR

**aptX, aptX HD**

https://copr.fedorainfracloud.org/coprs/gombosg/pulseaudio-modules-bt-aptx/ ( [by gombosg](https://github.com/EHfive/pulseaudio-modules-bt/issues/20#issue-388240943) )
