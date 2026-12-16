# Archivolt downloads

Finished Windows builds of the Archivolt apps. No sign-in needed. Source code is not published here.

## Install

**[Download the latest Archivolt Create Manager](https://github.com/SpandrelInteractive/archivolt-downloads/releases/tag/manager-v0.1.0-a2)** (`archivolt-create-manager-v0.1.0-a2-windows-x64.zip`).
Unzip it and run `archivolt-create-manager.exe`. It installs and updates the apps. It also has an MCP server
(`archivolt-create-manager mcp`) so Claude Code can install and use the apps.

Needs 64-bit Windows and the Visual C++ Redistributable. The files are not code signed, so Windows SmartScreen may warn.

## The apps

Each app has its own release, tagged `<app>-<version>` (for example `photo-v0.24.6-a1`). Every release holds a zip
and a `SHA256SUMS` file. To check a download, hash the zip and compare it with the line in `SHA256SUMS`:

```powershell
Get-FileHash .\archivolt-photo-v0.24.6-a1-windows-x64.zip -Algorithm SHA256
```

Apps: Ani, Anything, CAD, Deck, Design, Effect, Fig, Film, Grid, Light, Material, PDF, Photo, Sound, Texture, Vector, Word.

Based on the ArtCraft apps by the ArtCraft team, MIT OR Apache-2.0. Licences and notices are in each zip.
