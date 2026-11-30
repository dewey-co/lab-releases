# Lab downloads

Lab is a free Windows app that keeps track of your music sessions. It lists your DAW project folders and keeps their
status, notes and lyrics beside your project files. It is in beta. More at [d3w3y.com/apps/lab](https://d3w3y.com/apps/lab).

**Get it:** open the [latest release](../../releases/latest) and download `Lab-Setup-<version>.exe`.

## Installing

Lab is in **beta** and the installer is **not code-signed yet**, so Windows SmartScreen may warn you the first time
("Windows protected your PC"). Choose **More info**, then **Run anyway**. If you want to be sure it is the file we
published, check it first (below).

## Verifying the download

Each release lists a SHA-256 checksum for the installer. In PowerShell:

```powershell
Get-FileHash .\Lab-Setup-<version>.exe -Algorithm SHA256
```

The value must match the one on the release page.

## What's in this repo

Installers, update files and checksums only. There is no source code here.

Lab is free to use. It is proprietary software: its source code is not public, and free to use does not mean free to
copy, change or resell.

Questions or problems: lab@d3w3y.co
