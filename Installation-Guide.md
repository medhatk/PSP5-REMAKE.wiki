<html>
<body>
<!--StartFragment--><h1><span>Installation Guide</span></h1><p><span>This guide explains how to install PSP5 REMAKE on your PlayStation Portable (PSP), either as a normal homebrew application or as ARK's Custom Launcher.</span></p><h2><span>Requirements</span></h2><p><span>Before installing, make sure you have:</span></p><ul><li><p><span>A PSP-1000, PSP-2000, PSP-3000, or PSP Go.</span></p></li><li><p><span>ARK-4 or ARK-5 custom firmware.</span></p></li><li><p><span>A USB cable.</span></p></li><li><p><span>A computer to download and extract the release package.</span></p></li></ul><h2><span>1. Choose the Correct Version</span></h2><p><span>First, identify your ARK version:</span></p><ol start="1"><li><p><span>Open the PSP XMB.</span></p></li><li><p><span>Press </span><strong><span>SELECT</span></strong><span>.</span></p></li><li><p><span>Check the ARK menu for the version number (ARK 4.x or ARK 5.x).</span></p></li></ol><p><span>Download the matching package from the </span><a href="https://github.com/medhatk/PSP5-REMAKE/releases"><span>Releases</span></a><span> page.</span></p>
PSP Model | ARK Version | Package
-- | -- | --
PSP-1000 / 2000 / 3000 | ARK-5 | psp5-remake-v1.0.2-ARK5.zip
PSP-1000 / 2000 / 3000 | ARK-4 | psp5-remake-v1.0.2-ARK4.zip
PSP Go | ARK-5 | psp5-remake-v1.0.2-PSPGo-ARK5.zip
PSP Go | ARK-4 | psp5-remake-v1.0.2-PSPGo-ARK4.zip

<h3><span>Restore ARK's Original Launcher</span></h3><p><span>If you want to restore ARK's original menu:</span></p><ol start="1"><li><p><span>Open </span><code><span>PSP/SAVEDATA/ARK_01234/</span></code><span>.</span></p></li><li><p><span>Delete the PSP5 REMAKE </span><code><span>VBOOT.PBP</span></code><span>.</span></p></li><li><p><span>Rename </span><code><span>VBOOT_ARKMENU.PBP</span></code><span> back to </span><code><span>VBOOT.PBP</span></code><span>.</span></p></li></ol><h2><span>8. Uninstall PSP5 REMAKE</span></h2><ol start="1"><li><p><span>If PSP5 REMAKE is configured as ARK's launcher, restore ARK's original launcher first.</span></p></li><li><p><span>Delete the following folders:</span></p><ul><li><p><code><span>PSP/GAME/PSP5</span></code></p></li><li><p><code><span>PSP5</span></code></p></li></ul></li></ol><p><span>Your PSP will then no longer use the PSP5 REMAKE installation.</span></p><!--EndFragment-->
</body>
</html># Installation Guide

This guide explains how to install PSP5 REMAKE on your PlayStation Portable (PSP), either as a normal homebrew application or as ARK's Custom Launcher.

## Requirements

Before installing, make sure you have:

- A PSP-1000, PSP-2000, PSP-3000, or PSP Go.
- ARK-4 or ARK-5 custom firmware.
- A USB cable.
- A computer to download and extract the release package.

## 1. Choose the Correct Version

First, identify your ARK version:

1. Open the PSP XMB.
2. Press **SELECT**.
3. Check the ARK menu for the version number (ARK 4.x or ARK 5.x).

Download the matching package from the [[Releases](https://github.com/medhatk/PSP5-REMAKE/releases)](https://github.com/medhatk/PSP5-REMAKE/releases) page.

| PSP Model | ARK Version | Package |
|---|---|---|
| PSP-1000 / 2000 / 3000 | ARK-5 | `psp5-remake-v1.0.2-ARK5.zip` |
| PSP-1000 / 2000 / 3000 | ARK-4 | `psp5-remake-v1.0.2-ARK4.zip` |
| PSP Go | ARK-5 | `psp5-remake-v1.0.2-PSPGo-ARK5.zip` |
| PSP Go | ARK-4 | `psp5-remake-v1.0.2-PSPGo-ARK4.zip` |

Extract the downloaded ZIP file on your computer.

## 2. Copy PSP5 REMAKE to Your PSP

1. On your PSP, open **Settings → USB Connection**.
2. Connect the PSP to your computer using a USB cable.
3. Open the PSP storage drive on your computer.
4. Copy the **`PSP` folder** from the extracted package to the root of the PSP storage.
5. If prompted, allow the folders to merge.
6. Safely eject the PSP storage.
7. Disconnect the USB cable and press **Circle (○)** on the PSP.

## 3. Launch PSP5 REMAKE

Open the application from the XMB:

- **PSP-1000 / 2000 / 3000:** Game → Memory Stick → PSP5 REMAKE
- **PSP Go:** Game → System Storage → PSP5 REMAKE

The first launch may take a little longer while PSP5 REMAKE scans for games. Subsequent launches should be faster.

## 4. Optional: Set PSP5 REMAKE as ARK's Custom Launcher

This step replaces ARK's default Custom Launcher with PSP5 REMAKE. The original ARK menu is preserved as a backup.

1. Connect the PSP to your computer using USB.
2. Open `PSP/SAVEDATA/ARK_01234/`.
3. Rename the existing `VBOOT.PBP` to `VBOOT_ARKMENU.PBP`.
4. Open the extracted release package and locate the `ARK_LAUNCHER` folder.
5. Copy its `VBOOT.PBP` into `PSP/SAVEDATA/ARK_01234/`.
6. Launch PSP5 REMAKE.
7. Press **Triangle (△) → PSP5 REMAKE**.
8. Enable **Boot into PSP5 REMAKE**.
9. Restart the PSP.

To return to the normal XMB from PSP5 REMAKE:

**△ → Power and USB → Exit to XMB**

## 5. Where to Put Your Games and Media

Place your files in the following folders:

| Content | Folder |
|---|---|
| PSP games (`.iso`, `.cso`, `.zso`, `.dax`) | `ISO` |
| Homebrew, PSN and PS1 games | `PSP/GAME` |
| Music (`.mp3`, `.m4a`) | `MUSIC` |
| UMD Video movies (`.iso`) | `ISO/VIDEO` |

Music can also be organized into subfolders.

**PSP Go:** PSP5 REMAKE searches these locations on both internal storage and Memory Stick Micro.

## 6. Updating PSP5 REMAKE

To update an existing installation:

1. Download the new release package matching your PSP model and ARK version.
2. Extract the ZIP file.
3. Repeat the steps in **Copy PSP5 REMAKE to Your PSP**.
4. If you use PSP5 REMAKE as ARK's Custom Launcher, copy the new `ARK_LAUNCHER/VBOOT.PBP` into `PSP/SAVEDATA/ARK_01234/` as well.

Your settings and game covers are preserved during the update.

## 7. Troubleshooting

| Problem | Suggested Solution |
|---|---|
| PSP gets stuck during startup | Hold **SELECT** while turning on the PSP to bypass ARK settings and reach the normal XMB. |
| A game does not appear | Check that it is in the correct folder. ISO files can be one subfolder deep, but no more. |
| Incorrect or missing artwork | Open **△ → PSP5 REMAKE → Clear image cache**. |
| A setting does not seem to take effect | Some ARK settings, such as CPU speed and plugins, require a restart. |
| PSP5 REMAKE starts in Safe Start mode | The previous startup did not finish. Safe Start disables the startup screen and music. If that also fails, PSP5 REMAKE returns to the XMB. |
| HOME menu does not respond inside a game | Try disabling plugins through **△ → Plugins**, then restart. To leave a game, press **L + R + START + ↓** together. |

### Restore ARK's Original Launcher

If you want to restore ARK's original menu:

1. Open `PSP/SAVEDATA/ARK_01234/`.
2. Delete the PSP5 REMAKE `VBOOT.PBP`.
3. Rename `VBOOT_ARKMENU.PBP` back to `VBOOT.PBP`.

## 8. Uninstall PSP5 REMAKE

1. If PSP5 REMAKE is configured as ARK's launcher, restore ARK's original launcher first.
2. Delete the following folders:
   - `PSP/GAME/PSP5`
   - `PSP5`

Your PSP will then no longer use the PSP5 REMAKE installation.