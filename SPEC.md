# EasyQuestUpdater: spec

Last updated: 2026-12-28

## Purpose

Updates the firmware on a Meta Quest headset over USB, for people whose internet is too slow for Meta's own web updater.

## Status

Working at its first release on 26 September 2026, and unchanged since. Whether it still works with Meta's current website is unknown.

## What it does

- Opens Meta's firmware page and catches the download address when Start Download is clicked.
- Downloads the file to the PC, and resumes if the connection drops.
- Installs it on the headset over USB.

## How it works

- Python: `quest_updater_gui.py` is the window and `quest_updater.py` the working part.
- It needs Google's ADB tool in `C:\platform-tools`, and Developer Mode switched on in the headset.
- `installer.iss` builds a Windows installer with Inno Setup.

## Updating and releasing

Change the code, test it with a real headset, rebuild the installer and merge to `master`.

## Known limits

- Windows only.
- It depends on Meta's website, so a change there can break it.
- Firmware updates carry some risk. Don't unplug the headset during one.
- There are no automated tests.

## What's next

Not recorded in the repository.
