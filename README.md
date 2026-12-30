# Photomere

**A native Windows photo app in the manner of Photos on the Mac: one long, calm grid, albums, a map, editing that never touches your files. Nothing leaves your computer.**

[中文说明](README.zh-CN.md) · [Download](../../releases) · [Changes](CHANGELOG.md) · [Report a problem](../../issues/new/choose)

> **This is a preview for trying out.** Please try it with a copy of your photos, and keep a backup elsewhere.

![The grid of a library, with the years at the right edge](docs/screenshots/grid.png)

*All pictures here were drawn by a program. None is a photograph.*

## What it promises

- **What you do to your photos can be undone**: deleting, hiding, albums, editing, titles. Ctrl + Z.
- **Your files are never changed.** Edits are kept beside them.
- **Nothing is deleted for good.** Deleted photos move to a folder of the library that you can open. If you need the room, you empty it yourself in File Explorer.
- **No account, no statistics, no internet** unless you turn on a feature that needs it. Today that is one: search by what is in the photos fetches its model once (474 MB, from huggingface.co) and then works on your computer.

## What it does

| | |
|---|---|
| Browse | years, months, all photos; zoom around the photo under the pointer; Live Photos, films, camera raw, very large pictures |
| Time | a photo shows the clock of the place where it was taken, not of your computer |
| Find | places in English and Chinese, dates, file names, titles, keywords; what is in the picture, when you turn that on |
| Organise | albums that do not move files, favourites, hidden photos, duplicates |
| Edit | light, colour, crop, turn, filters; save a copy |
| Map | without the internet |
| Bring over | a folder, or a Photos library of a Mac with its albums, favourites, titles and keywords |
| Share | through Windows, with the place taken out first; print; slide show |

English and Chinese, light and dark, by keyboard and with a screen reader.

![Filters in the editor](docs/screenshots/edit.png)
![The map](docs/screenshots/map.png)

## Start

Windows 11, 64 bit. It was not tried on Windows 10.

1. Download `Photomere-0.1.1.zip` from [Releases](../../releases). Not "Source code": that is only this page.
2. Right-click the file, **Extract all**, and open `Photomere.exe` in the new folder. Nothing is installed.
3. The first page makes a library, which is an ordinary folder, and copies the photos you choose into it. It needs as much room as the photos.
   If you close the program in the middle, it goes on at the next start. Files that could not be copied are listed under *Not added* at the left. Please keep the old folder until all is there.

**Windows will warn you**, because the program is not signed yet: *More info*, then *Run anyway*. If there is no such button, Smart App Control is on and does not let it run; please do not switch that off for a preview.
To be sure that the file is the right one, compare its SHA-256 with the one in the release: `Get-FileHash Photomere-0.1.1.zip`.

**Photos of an iPhone (HEIC)** need two parts of Windows from the Microsoft Store: *HEIF Image Extensions* and *HEVC Video Extensions*. The first page has the links when they are missing.

**A new version:** close the program, unpack the new version into a folder of its own beside the old one, and open it. The first page finds your library: *Open this library*.

To remove it, delete its folder. Your library stays.

## What is not right yet

- Photos are **copied** into the library. Opening a folder where it lies comes later.
- Dates and places cannot be changed in the program.
- A burst is shown as single photos.
- A large library was only tried with drawn pictures; with real photos about 600.
- Bringing over a real Mac library, and raw files of real cameras, were not tried. Please keep the Mac library.
- *Hide* is not safe against changes made outside the program: a hidden photo can be shown again when an earlier version of it is put back over it, or when it is edited and moved.
- A library in OneDrive or another synchronised folder does not work well yet: photos can be missing in the list, or be downloaded.
- New versions have to be downloaded by hand.
- Disputed borders on the map are drawn as they are in Natural Earth.

## Tell what goes wrong

Open an [issue](../../issues/new/choose), in English or Chinese. **Issues are public:** please add no private photo and no name. In the program, *About Photomere* copies the details that help; they contain no name and no path. After a crash there is
a report as well. Nothing is sent by itself.

## Terms

The program is free to use for yourself, as it is and without any warranty. Please pass on the link and not the file. The source code is not published, and it is not decided yet whether and under which licence it will be. The name Photomere (影忆相册)
and the icon are not free to use for other programs. **This page is the only place it is given out.**

The work of others in it, with their licences, is listed in `licences.txt` in the folder of the program. Names of places: [GeoNames](https://www.geonames.org), CC BY 4.0. Coasts and borders: [Natural Earth](https://www.naturalearthdata.com).

Photomere has nothing to do with Apple or Microsoft. macOS and Photos are names of Apple.
