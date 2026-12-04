# LinnqExile — Official Downloads

Desktop companion & overlay for **Path of Exile 2** (Windows x64).

> This repository hosts **official Windows releases only** (installers, portable builds, and SHA-256 checksums).

## Download Latest Version

👉 **[Download LinnqExile Latest Release](https://github.com/BrunoFerr7/LinnqExile-releases/releases/latest)**

- **Installer (`LinnqExile-x.y.z-setup.exe`):** Recommended. Installs to your user folder with Start Menu shortcut and silent 1-click auto-updates.
- **Portable (`LinnqExile-x.y.z-portable.exe`):** No installation required; run directly from any folder.

## Features

- **Build Helper ("PoB Lite"):** PoE 2 paperdoll, Item Stash live DPS/eHP/Resistance swap preview, per-skill DPS selection, Support Gem swapper, real PoE 2 0.5 Passive Skill Tree, interactive Spirit Planner, and `pobb.in` / PoB 2 import.
- **Craft Simulator & Monte Carlo Cost Estimator:** All 24 PoE 2 weapon & equipment classes, Essences, Omens, Runes, and `< 1s` **Craft vs Buy** Monte Carlo cost simulation.
- **Instant Item Evaluator & Waystone Checker (`Ctrl+C` / `Ctrl+Alt+C`):** Open affix slots, mod synergies, Waystone Profitability Score, and Lethal Combo alerts.
- **Profit / Farm Session Tracker & League Dashboard:** Automatic `Client.txt` map/hideout/death tracking, live `poe.ninja` drop pricing, daily Div/h trends, strategy comparison, and upgrade history.
- **Anoint Finder, Cheat Sheets & HUD Price Alerts:** Distilled Emotion anoint recipes, Runes & Soul Cores, Omens, Trial of Sekhemas & Chaos guides, and in-game HUD price triggers.
- **Built-in Auto-Updater:** Automatically checks this repository on startup and verifies mandatory **SHA-256** integrity before installing any update.

## Security & GGG Compliance

- **Zero memory reading, zero code injection, zero screen capture.**
- Only reads Path of Exile 2's public `Client.txt` log file and clipboard text copied by the player.
- Every release includes `SHA256SUMS.txt` so you can verify file integrity:

```powershell
Get-FileHash -Algorithm SHA256 .\LinnqExile-1.0.0-setup.exe
```
