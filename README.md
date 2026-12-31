# Photomere

**A native Windows photo app in the manner of Photos on the Mac: a photo grid, albums, a map and editing. Your photos stay on your computer.**

[中文说明](README.zh-CN.md) · [Download](../../releases/latest) · [Changes](CHANGELOG.md) · [Send feedback](../../issues/new/choose)

> **This is a preview.** Try it with a copy of your photos first, and keep a backup.

![The photo grid](docs/screenshots/grid.png)

*The pictures shown here were drawn by a program. None is a real photo.*

## Features

| | |
|---|---|
| Add photos | Use an existing folder and leave photos where they are, or import them to a library. Mac photo libraries are supported |
| Browse | Years, months, all photos; Live Photos, motion photos, videos, HEIC, camera RAW |
| Search | Places, dates, names, keywords, colours; optionally by photo content and by text in photos |
| Organise | Albums, smart albums, favourites, ratings, bursts, duplicates, memories |
| Edit | Light, colour, curves, levels, crop, perspective, filters; compare side by side; collages |
| Information | Change dates and locations, with times shown as local time where the photo was taken; optionally saved to XMP files |
| Hide | Hide photos and lock them with Windows Hello or your password |
| Map | A basic map is included; online maps are optional |
| Share | Share through Windows, with the option to remove the location; print; slide shows |

English and Chinese, light and dark, with keyboard and screen reader support.

![Editing](docs/screenshots/edit.png)
![The map](docs/screenshots/map.png)

## Your files and privacy

- **Editing doesn’t change original files.** Edits are saved separately. Press Ctrl+Z to undo.
- **Folders you add are read-only by default.** When you remove photos from Photomere, the files don’t move. If you turn off read-only, removed photos move to “Photomere deleted” in that folder.
- **Deleting originals has to be confirmed twice.** Files go to the Recycle Bin. On drives without one they are permanently deleted, and you are told first.
- **No account and no usage data.** These features go online only after you turn them on:

| Feature | Connects to | What is sent |
|---|---|---|
| Online maps | openfreemap.org | Your IP address and the area you view, to within about 2 km. If you view the place where your photos were taken, it may be possible to infer it. No photos are sent |
| Search by photo content | huggingface.co | Your IP address. A model is downloaded once (474 MB); photos are analysed on your computer |
| Check for updates | github.com | Your IP address |

## Get started

Requires 64-bit Windows 11.

1. Download `Photomere-0.2.0.zip` from [Releases](../../releases/latest). Don’t download “Source code”.
2. Right-click the file, choose **Extract All**, then open `Photomere.exe`. No installation is needed.
3. Choose a folder. If you have no photos at hand, start with the sample photos.

**Windows may show a warning** because the app isn’t signed yet. Choose *More info*, then *Run anyway*. If that option is missing, Smart App Control is on and the app can’t run on this computer; please don’t turn it off for a preview.

**Updating from 0.1:** close the app, extract the new version to a new folder next to the old one, open it and choose *Open library*. Version 0.1 can’t update itself. From 0.2.0 on, you can check for updates in Settings.

**Uninstall:** delete the app folder. Your library and photos are kept.

## Known issues

- Tested with about 600 real photos only. Real Mac photo libraries, Lightroom catalogs, OneDrive, removable drives and network drives haven’t been tested. Keep your original library and a backup.
- **Don’t rely on Hide to protect sensitive photos.** In rare cases, a hidden photo that was edited, moved or copied in another app can be shown again. The lock applies only in Photomere.
- Removing a location only affects Photomere. The original file still contains it. Choose to remove the location when you share.
- Playing HEVC videos requires “HEVC Video Extensions” from the Microsoft Store.
- Handwriting and vertical text often can’t be recognised.
- Some editing tools may be slow on computers without a dedicated graphics card.
- Disputed borders on the map are drawn as in the source data.

## Feedback

In the app, open Settings > Send feedback, or create an [issue](../../issues/new/choose) in English or Chinese.

**Issues are public.** Please don’t include private photos, names, or paths that contain names. When you report a problem, add the text from “Copy diagnostic info” in Settings > About; it contains no photos and no paths. Photomere never sends anything by itself.

## Terms

Free for personal use, provided as is, without any warranty. Please share the link to this page, not the file; this page is the only place to download it. The source code is not published. The names Photomere and 影忆相册 and the icon may not be used for other programs.

Third-party work and its licences are listed in `licences.txt` in the app folder. Place names: [GeoNames](https://www.geonames.org) (CC BY 4.0). Borders: [Natural Earth](https://www.naturalearthdata.com). Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors (ODbL), provided by [OpenMapTiles](https://openmaptiles.org) and [OpenFreeMap](https://openfreemap.org).

Photomere is not affiliated with Apple or Microsoft.
