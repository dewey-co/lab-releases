# La8 downloads

La8 (The Lab) is the D.E.W.E.Y. producer-workflow app for Windows: organize your beats, samples, lyrics and ideas
in one studio, with your files staying where they are.

**Get it:** [d3w3y.com/download/la8](https://d3w3y.com/download/la8) always points at the latest version, or open
the [Releases](../../releases/latest) page here.

## Installing
La8 is in **beta** and the installer is **not code-signed yet**, so Windows SmartScreen may warn you the first time
("Windows protected your PC"). Choose **More info**, then **Run anyway**. Check the file against its checksum first
(below) if you want to be sure it is the file we published.

## Verifying the download
Each release lists a SHA-256 checksum next to the installer. In PowerShell:

```powershell
Get-FileHash .\La8-Setup-<version>.exe -Algorithm SHA256
```

The value must match the one on the release page.

## What's in this repo
Installers, update files and checksums only. There is no source code here. Questions or problems: deweyco.brand@gmail.com.

La8 is free to use in its current form. See d3w3y.com for what is free and what is coming.
