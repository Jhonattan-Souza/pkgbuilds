# Arch Linux PKGBUILDs

This repository contains PKGBUILD files for Arch Linux packages.

## Build and Install

```bash
cd <package-name>
makepkg -si
```

## Rebuild (if needed)

```bash
cd <package-name>
rm -rf src pkg *.pkg.tar.zst
makepkg -si
```

## Update Version

Edit `pkgver=` in the PKGBUILD and rebuild.

## Uninstall

```bash
sudo pacman -R <package-name>
```
