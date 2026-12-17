<a id="top"></a>

<H1 align="center">MojavLauncher</H1>

<a href="./README_RU.md">Readme на русском</a>

<img src="./app_mojo/src/main/assets/Mojav.png" align="left" width="150" height="150" alt="MojavLauncher logo">

[![Android CI](https://github.com/MojoLauncher/MojoLauncher/workflows/Android%20CI/badge.svg)](https://github.com/MojoLauncher/MojoLauncher/actions)
[![GitHub commit activity](https://img.shields.io/github/commit-activity/m/MojoLauncher/MojoLauncher)](https://github.com/MojoLauncher/MojoLauncher/actions)
[![Discord](https://img.shields.io/discord/1365346109131722753.svg?label=&logo=discord&logoColor=ffffff&color=7389D8&labelColor=6A7EC2)](https://discord.gg/VHdwQFsaGX)

MojavLauncher is a launcher, based on [PojavLauncher](https://github.com/PojavLauncherTeam/PojavLauncher) and [MojoLauncher](https://github.com/MojoLauncher/MojoLauncher), that allows you to play Minecraft: Java Edition on your Android device!

It can run almost every version of Minecraft, allowing you to use .jar only installers to install modloaders such as [Forge](https://files.minecraftforge.net/) and [Fabric](http://fabricmc.net/) and mods like [OptiFine](https://optifine.net).

<p align="center">
  &nbsp;·&nbsp;
  <a href="#mojav-opti"><img src="./app_mojo/src/main/assets/MojavOpti.png" align="center" width="30" height="30">                  Go to Mojav Opti Mod</a>
</p>

## Navigation
- [Introduction](#introduction)
- [Getting MojavLauncher](#getting-mojavlauncher)
- [Building](#building)
- [Current roadmap](#current-roadmap)
- [Known Issues](#known-issues)
- [Mojav Opti](#mojav-opti)

## Introduction
* MojavLauncher is a Minecraft: Java Edition launcher for Android based on [PojavLauncher](https://github.com/PojavLauncherTeam/PojavLauncher)
* This launcher can launch almost all available Minecraft versions ranging from rd-132211 to 26.x snapshots (including Combat Test versions).
* Modding via Forge and Fabric are also supported.

## Getting MojavLauncher

You can get MojavLauncher via four methods:

1. You can get the prebuilt app from the [releases section](http://github.com/mojolauncher/mojolauncher/releases).

2. You can get it from Google Play by clicking on this badge:
[![Google Play](https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png)](https://play.google.com/store/apps/details?id=git.artdeell.mjlaunch)

3. You can get early builds from [Github Actions](http://github.com/mojolauncher/mojolauncher/actions).

4. You can [build](#building) from source.

## Building
* Build the launcher (it will automatically download all required components)
```
./gradlew :app_mojo:assembleDebug
```
If you are building on Windows:
* Replace `./gradlew` with `.\gradlew.bat`
* Make sure `mojoexec`, `sdl`, `glfw` are symlinked into `app_mojo/src/main/jni/`

## Current roadmap
- [x] Instance system in favor of profiles
- [x] Out-of-the box 1.21.5 support
- [x] mrpack/CurseForge zip import
- [x] LTW: enable compute shader/image extensions
- [ ] LTW: resolve issues with Create
- [ ] LTW: switch to a color-renderable format for framebuffers
- [ ] Modpack/mod management tool
- [ ] MMC-compatible instance import
- [ ] Vintage Story support
- [ ] Implement common native library standard

## Known Issues
- Some physical mice may have very slow mouse speed
- On Holy GL4ES, large texture atlases may be distorted (resulting in stretched/blocky textures in modpacks)
- Probably more, that's why we have a bug tracker ;)

---

## Mojav Opti

<p align="center">
  <img src="./app_mojo/src/main/assets/MojavOpti.png" width="150" height="150" alt="Mojav Opti logo">
</p>

**Mojav Opti** is an optimization mod for Minecraft: Java Edition, created for players who want to improve performance and configure supported optimization mods from one place.

The project is being developed alongside MojavLauncher, but it is a separate Minecraft mod. Compatibility and available settings depend on the installed Minecraft version and other mods.

- **Download the mod:** [PASTE_MOJAV_OPTI_RELEASES_LINK](PASTE_MOJAV_OPTI_RELEASES_LINK)
- **Mojav Opti source code:** [PASTE_MOJAV_OPTI_REPOSITORY_LINK](PASTE_MOJAV_OPTI_REPOSITORY_LINK)

<p align="center">
  <a href="#top">⬆ Back to top</a>
</p>
