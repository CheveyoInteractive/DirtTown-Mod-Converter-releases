# Dirt Town Mod Converter

Turns Farming Simulator vehicle mods, and other 3D models (FBX, glTF/GLB, OBJ, DAE, STL, PLY, .blend), into Blender
files and working Dirt Town mods: wheels, tracks, steering, moving parts and their controls, pistons, dump beds,
glass, paint, lamps, sounds and the cab camera.

It comes with **Dirt Town Tools**, an add-on for Blender (4.2 or newer) for setting up and fine-tuning a machine before
it is built: wheels and tyres, tracks, moving parts, pistons, dump beds, weight and balance, cab details and more.

## Install

1. Download **[DirtTownModConverter-Setup.exe](https://github.com/CheveyoInteractive/DirtTown-Mod-Converter-releases/releases/latest/download/DirtTownModConverter-Setup.exe)**.
2. Run it. Windows may show *"Windows protected your PC"* because the installer isn't code-signed. Click
   **More info → Run anyway**.
3. Setup finds Blender (it opens Blender's free Steam page if it's missing), installs Dirt Town Tools in it and finds
   Dirt Town's mods folder. Then open the app from the Start menu.

Windows 10 or 11, 64-bit, with Blender 4.2 or newer. The app needs the .NET 8 Desktop Runtime: Windows offers to
download it the first time if it's missing. Everything installs for your Windows user only; no administrator needed.

## Updates

The app updates itself. It looks for a new version when it starts; when there is one, **Update to x.y.z** appears in
the sidebar with what changed. **Update now** closes the app, installs the new version, brings Dirt Town Tools in
Blender up to date and opens the app again. **Settings → Updates** has a **Check now** button and can turn the
start-up check off.

Each release here also has the app on its own (`DirtTownModConverter.exe`, runs without installing) and the add-on zip,
for installing by hand in Blender: **Edit → Preferences → Get Extensions → Install from Disk**.

## Uninstall

Windows **Settings → Apps → Installed apps → Dirt Town Mod Converter → Uninstall**. Your projects and the mods you
installed in Dirt Town are kept.

## Please note

Models converted from Farming Simulator mods are for your own use. The FS mod's author owns their model, and its
licence decides whether you may share what you make from it.

---
Made by Cheveyo Interactive. This repository only hosts the installer and update files.
