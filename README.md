# WideEye
[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/B0B01CJHZ5)
> [!WARNING]
>This Branch is **Work in Progress**. Everything is subject to change. Feel free to build, test and report issues.

> **Note:** These modifications apply only to the *spectator view* and do not affect the VR headset display.



**WideEye** is a BONELAB mod built to give creators full control over the spectator camera. From precise FOV tuning to post-processing effects, smoothing, and a powerful handheld camera.

WideEye enhances content creation with intuitive tools and customization options.

## Features List
  * FOV (_Field Of View_)
* Position & Rotation offset
* Smoothing  (_Stabilization_)
* Post-Processing Control.
* Handheld Camera
* Free Camera Mode
* Preset System _(Great for sharing!)_

## Requirements

- PC. _Sadly this doesn't work for Quest_
- BONELAB Patch 6
- MelonLoader 0.6
- [BoneLib 3.2.2+](https://thunderstore.io/c/bonelab/p/bonelib/BoneLib/)
- [FieldInjector 2.1.1](https://thunderstore.io/c/bonelab/p/WNP78/FieldInjector/)

## Installation, Usage and instructions
>[!WARNING]
> Docs isn't available in this branch yet. for instructions, change branch to `master`

For installation, usage guide and instructions, check out the [WideEye Docs](https://hl2h0.dev/docs/WideEye)

## Changelog

### Latest Release 4.0.0

#### Added
* Timeline compatibility
* MkGlow (Partly)
* Audio Sources
* Handheld Camera
  * Removed grip limit on the handles
  * Syncs with fusion
  * Moved to a separate SDK mod
  * Changed built-in spotlight colors to warm, neutral, and cold
* BoneMenu
  * Presets values view
  * Open Preset Folder button
  * Delete Preset button
  * Avatar Mesh Page
  * Refresh Presets button
* Head Meshes Offset Toggle

#### Changed
* Decreased built-in spotlight intensity increment to 0.5
* Removed the grip limit for the handheld camera
* Now `UserData` folder is not required
* Moved `md_resources.bundle` to an embedded resource for better installation
* Some code refactoring

#### Fixed
* Handheld camera zoom not working
* Loading Presets with a post-processing effect not applying correctly
* Loading Presets doesn't update the menu
* Saving presets wrongly

---

visit the [**Releases**](https://github.com/HL2H0/WideEye/releases) page for previous changelogs.