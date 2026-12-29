<img src="images/icon.png" width="96" height="96" alt="Safe Merge icon">

# Safe Merge

Safe Merge by Osenpa is a Windows app that puts the files of two folders into one new folder. It is made for two sets of trip photos, or for a project that ended up on two drives. When two different files have the same name, you can keep both.

[Get Safe Merge from the Microsoft Store](https://apps.microsoft.com/detail/9PMSMBWT3LH3?cid=github-safemerge) | [Product page](https://osenpa.com/safe-merge) | [Guides](https://osenpa.com/guides)

![Two folders selected and the name of the new folder](images/two-folders.png)

## How it works

1. Choose the two folders and a place for the new one.
2. Decide what happens when two different files have the same name in the same subfolder: keep both, or keep one by date or size.
3. Run the merge and read the summary. It shows what was copied.

![Two different files with the same name, both kept](images/both-versions.png)

The two original folders stay as they are. There is an option that sends them to the Recycle Bin after the merge, and it is off until you turn it on.

![The message after a finished merge](images/merge-complete.png)

## What it does not do

It does not keep folders in sync, and it is no backup program. It does one merge each time you start it.

Files with the same name are compared only when they sit in the same place inside their folders. Two copies of a photo in different subfolders both end up in the result.

It works with folders on local NTFS drives. It does not merge network folders or folders that sync with a cloud service.

## Free trial and price model

You can do two merges for free, with no time limit. A merge counts when the app has checked and saved the new folder. After that, Safe Merge is a one-time purchase in the Microsoft Store. There is no subscription and no Osenpa account.

## Questions

### Why not just copy one folder into the other in File Explorer?

You can, and for a few files that is enough. Windows then asks what to do with files of the same name, and the files end up mixed in one of the originals. [This guide](https://osenpa.com/guides/windows-11-replace-or-skip-keep-both-folders) explains the choices in the Windows dialog.

### What about two cameras that both have an IMG_0001.JPG?

Keep both, and neither photo is lost. [The steps are here](https://osenpa.com/guides/merge-camera-folders-duplicate-filenames-windows).

### Are my files uploaded?

No. The merge happens on your PC. The Microsoft Store handles the trial, the purchase and updates.

## Requirements

Windows 10 version 2004 or later, or Windows 11, on an x64 PC. The interface is available in 12 languages.

## In the press

TecnoVortex has an [article in Spanish](https://tecnovortex.com/safe-merge-fusionar-carpetas-windows/).

## Help and bug reports

Write to support@osenpa.com, or [open an issue](https://github.com/Osenpa/safe-merge/issues) here. Say which choice you made for files with the same name and what the summary shows. Issues are public, so hide private names and paths in a screenshot.

Changes in each version are in the [release notes](https://osenpa.com/releases). What the app does online is on the [network and data page](https://osenpa.com/network-and-data).

Safe Merge is closed-source. This repository holds its description, pictures and issue tracker, and no source code. The app itself is in the Microsoft Store.

Also by Osenpa: [Folder Rules](https://github.com/Osenpa/folder-rules) sorts new files into folders. [All 11 apps](https://github.com/Osenpa)

Publisher: [Osenpa](https://osenpa.com). All rights reserved.
