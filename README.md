# Alt Flow

A Geode mod targeting Geometry Dash 2.2091 and Geode 6.0.0 or newer in the 6.x line: spam the jump button fast enough and it takes over at a steady rate (ship, wave, ufo and swing can fly level). Targets Windows, Android 64-bit (ARM64) and Android 32-bit (ARMv7).

This v1.9.1 source migration has passed the Python preflight checks and has been reviewed against the Geode 6.0.0 headers and GD 2.2091 bindings. It has **not** been compiled or tested in the game in this workspace. Run the workflow to compile all three targets before installing. This package does not claim compatibility with GD 2.209 (without the final 1).

## Get the .geode (GitHub Actions)
1. Put these files in your repo, replacing the old ones. The workflow is `.github/workflows/multi-platform.yml`.
2. Add your logo image to the repo root, as `logo-source.webp` (or `.png` / `.jpg`; any name works if it is the only image there). The build turns it into `logo.png`: cropped to the icon, transparent outside the rounded corners, 336x336. A `logo.png` you commit yourself is used as it is.
3. Actions tab, "Build Alt Flow", Run workflow (pushing also starts it). When it finishes, download the **Alt Flow** artifact: `alternate.altflow.geode`, with Windows, Android 64-bit and Android 32-bit in one file.

The run summary lists what is inside. If a platform is missing, the run turns red and no final Alt Flow artifact is uploaded. All three platforms and the GD target must pass the package checks.

## Install
- Android: copy the .geode to `/storage/emulated/0/Android/media/com.geode.launcher/game/geode/mods/`. The same file works on 32-bit and 64-bit phones.
- Windows: put it in the `geode/mods` folder of your Geometry Dash folder.

Open the panel with F5 (PC) or the **alt flow** button in the pause menu. F7 turns the assist on or off on PC.

## Checks you can run on a computer
```
python3 tools/preflight.py
```
