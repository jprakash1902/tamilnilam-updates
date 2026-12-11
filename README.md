# Tamil E-Nilam Desktop Updates

Public release feed for the Windows x64 Tamil E-Nilam Citizen Portal installer. This repository contains release installers and updater metadata only; application source code is not included.

## First update

Install version 0.7.22 once using the setup installer. Versions before 0.7.22 do not have the updater, so they cannot install this transition update automatically. Keep the existing app data; the installer updates the application in place.

## Later updates

New releases are checked automatically after the app starts. Downloads run in the background and install when TamilNilam exits, or immediately via Help → Restart to install update. Users can check manually through Help → Check for updates.

## Supported package

- Windows x64, NSIS per-user installer
- Update feed: GitHub Releases for this repository