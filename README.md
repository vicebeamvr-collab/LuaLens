# LuaLens

A Windows desktop app that tracks your Roblox Studio scripting: lines you write (pasted code isn't counted), active and scripting time, sessions, projects, streaks, achievements and recaps. Everything stays on your PC; the Studio plugin never sends your code anywhere.

## Download

Get the latest **LuaLens-x.y.z-portable.exe** from [Releases](https://github.com/vicebeamvr-collab/LuaLens/releases/latest) and run it. Windows may show "Windows protected your PC" because the app isn't code-signed yet: click **More info → Run anyway**.

Already on 1.1.0 or newer? LuaLens checks this page for new versions and offers **Update Now** inside the app.

## Verifying a download

Each release includes `lualens-release.json` with the SHA-256 of the `.exe`. The app checks it before installing an update. To check by hand in PowerShell:

```powershell
Get-FileHash .\LuaLens-1.1.0-portable.exe -Algorithm SHA256
```
