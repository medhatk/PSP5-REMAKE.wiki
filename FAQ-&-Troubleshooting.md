# FAQ & Troubleshooting

This page covers common questions, known limitations, and troubleshooting steps for PSP5 REMAKE.

## Frequently Asked Questions

### 1. Which PSP models are supported?

PSP5 REMAKE supports:

- PSP-1000
- PSP-2000
- PSP-3000
- PSP Go

It requires ARK-4 or ARK-5 custom firmware.

**PSP Vita is not supported.**

### 2. Can I use PSP5 REMAKE as my default launcher?

Yes. You can configure PSP5 REMAKE as ARK's Custom Launcher.

See the [[Installation Guide](https://github.com/medhatk/PSP5-REMAKE/wiki/Installation-Guide)](Installation-Guide) for the complete instructions.

### 3. Where should I put my games?

- PSP games: `ISO`
- Homebrew, PSN and PS1 games: `PSP/GAME`

ISO files can be placed one subfolder deep.

### 4. Does PSP5 REMAKE play MP4 videos?

No. MP4 videos can appear in the Videos list, but they are played through the XMB Video column.

PMF videos can be played from PSP5 REMAKE.

### 5. Can I customize the appearance?

Yes. PSP5 REMAKE includes themes and wallpaper options.

You can explore them under **Settings → Theme**.

### 6. Will updating remove my settings or covers?

No. Following the update instructions in the Installation Guide preserves your settings and covers.

## Troubleshooting

### PSP5 REMAKE gets stuck during startup

Hold **SELECT** while turning on the PSP.

This allows ARK to skip its settings and boot into the normal XMB.

### A game does not appear

Check the following:

1. Make sure the game is in the correct folder.
2. Check that the file format is supported.
3. Make sure ISO files are not nested more than one subfolder deep.

### Game artwork is missing or incorrect

Open:

**△ → PSP5 REMAKE → Clear image cache**

### A setting does not take effect

Some ARK settings, including CPU speed and plugin settings, require a PSP restart.

### PSP5 REMAKE starts in Safe Start mode

Safe Start is triggered when the previous startup did not finish successfully.

In this mode, PSP5 REMAKE starts without the startup screen and music. If the safe startup also fails, the PSP returns to the XMB.

### The HOME menu does not respond inside a game

The HOME menu is handled by the PSP and ARK, not PSP5 REMAKE.

Try disabling plugins:

**△ → Plugins**

Then restart the PSP.

To exit a game, use:

**L + R + START + ↓**

### How can I restore ARK's original launcher?

1. Open `PSP/SAVEDATA/ARK_01234/`.
2. Delete the PSP5 REMAKE `VBOOT.PBP`.
3. Rename `VBOOT_ARKMENU.PBP` back to `VBOOT.PBP`.

## Reporting Bugs

If you encounter a problem that is not covered here, please report it through [[GitHub Issues](https://github.com/medhatk/PSP5-REMAKE/issues)](https://github.com/medhatk/PSP5-REMAKE/issues).

When reporting a bug, include:

- PSP model.
- PSP5 REMAKE version.
- ARK version and firmware environment.
- Steps to reproduce the problem.
- Expected behavior and actual behavior.

Please do not upload copyrighted Sony system files, private keys, or personal data in issue reports.

## Need More Help?

- [[Installation Guide](https://github.com/medhatk/PSP5-REMAKE/wiki/Installation-Guide)](Installation-Guide)
- [[Controls & Navigation](https://github.com/medhatk/PSP5-REMAKE/wiki/Controls-&-Navigation)](Controls-&-Navigation)
- [[Features & Roadmap](https://github.com/medhatk/PSP5-REMAKE/wiki/Features-&-Roadmap)](Features-&-Roadmap)
- [[GitHub Issues](https://github.com/medhatk/PSP5-REMAKE/issues)](https://github.com/medhatk/PSP5-REMAKE/issues)