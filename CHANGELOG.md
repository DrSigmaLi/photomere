# Changes

## 0.2.0, preview

**New**

- Use a photo folder where it is, without copying. Folders you add are read-only by default.
- HEIC photos open without extensions from the Microsoft Store. Motion photos from Google and Samsung phones play.
- Search for text in photos, by colour, and for cats and dogs.
- Change dates and locations, rate photos, and save details to XMP files.
- Smart albums, album folders, bursts, On This Day and memories.
- Lock hidden photos with Windows Hello or your password.
- Curves, levels, single colours and perspective in the editor; compare photos side by side; collages.
- A world map is included. Online maps with streets are optional.
- Automatic backups of albums, favourites and edits.
- A new welcome guide, a settings page, and a window with a single top bar.
- Check for updates from Settings.

**Changed**

- Removing a photo from a folder you added no longer moves the file, unless you turn off read-only.
- Original files can be deleted from the list of removed photos, after two confirmations.
- Hidden photos stay hidden in many more cases when they are edited, moved or renamed in another app.

**Before you update**

- Photos edited with the new tools appear unedited in 0.1.
- Photos deleted in 0.1 have to be restored and removed again before their originals can be deleted.
- Version 0.1 can’t update itself. Extract 0.2.0 next to the old version and choose *Open library*.

**中文**

**新功能**

- 直接使用现有的照片文件夹，无需复制。添加的文件夹默认只读。
- 无需安装 Microsoft Store 组件即可查看 HEIC 照片；支持播放谷歌和三星手机的动态照片。
- 搜索照片中的文字，按颜色搜索，搜索猫和狗。
- 更改日期和位置，为照片评分，并可保存到 XMP 文件。
- 智能相册、相册文件夹、连拍、那年今日和回忆。
- 使用 Windows Hello 或密码锁定已隐藏的照片。
- 编辑新增曲线、色阶、单独调色和透视；并排比较；拼图。
- 自带世界地图，可选带街道的在线地图。
- 自动备份相册、收藏和编辑。
- 全新的欢迎引导和设置页，窗口顶部合为一行。
- 在“设置”中检查更新。

**变化**

- 从添加的文件夹中移除照片时，不再移动文件，除非你关闭只读。
- 可以在已移除照片的列表中删除原件，需要确认两次。
- 在其他软件中编辑、移动或重命名隐藏照片后，更多情况下会保持隐藏。

**更新前请注意**

- 用新工具编辑过的照片，在 0.1 中显示为未编辑。
- 在 0.1 中删除的照片，需要先恢复再移除一次，才能删除原件。
- 0.1 无法自动更新。请将 0.2.0 解压到旧版本旁边，打开后选择“打开图库”。

## 0.1.1, preview

Repairs only. Nothing new to learn, and your library stays as it is. Please change to this version: close the program, unpack it into a folder of its own beside the old one, open it, *Open this library*.

- Added photos are compared with the originals and written to the disk before the program says that they were added.
- A destroyed file of albums and favourites is no longer emptied. The library does not open then, and the program says what to do. Destroyed files of titles, captions, keywords and joined photos are left as they are as well, and you are told.
- An open menu and the question before sharing stay with the photos they were opened for. Before, a new photo that came in meanwhile could make them work on another photo.
- While the list of photos is being updated, the map no longer shows a wrong photo, which could be a hidden one, and searching for a place no longer finds wrong photos. A photo you have just hidden no longer stays on the map of an album.
- The program no longer closes by itself when the monitors wake from sleep.
- A slide show and the question before sharing leave out photos that are hidden meanwhile, for example by bringing photos over from a Mac again.
- A film stops when the slide show ends or its photo is hidden meanwhile. Before, it could go on and be drawn over another photo.
- If adding photos was interrupted, another card in the same drive is no longer copied in place of the first one.
- Hidden and deleted photos are no longer seen in *Duplicates*, under *Joined*.
- Esc or *Cancel* in the editor no longer loses what you did: the program says that the changes were dropped, and Ctrl + Z gives them back.
- One file with an impossible date no longer keeps other photos from being shown.
- A damaged list of photos is made again by itself. In some cases the program asks to be started once more.
- When you empty the folder of deleted photos in File Explorer, *Recently Deleted* follows at once.
- The program says when a folder cannot be opened and its photos are therefore missing.
- Files with a damaged name are left out and named, instead of making the list change all the time.

Not repaired yet, the same as in 0.1.0:

- If you put an earlier version of a photo back over it while a copy of that version is also in the library, the photo loses its favourite mark and its albums, and a hidden photo is shown again. Please do not rely on *Hide* for photos that other programs replace or move.
- Photos in some OneDrive folders are not shown; the files stay where they are. In other synchronised folders, photos that are only on the internet are downloaded when the program looks through the library. Please keep the library in a folder that is not synchronised.

**中文**

只有修复，没有新功能，图库不用动。建议换到这一版：关掉程序，把新版本解压到旧版本旁边的新文件夹，打开它，点“打开这个图库”。

- 添加照片时，会先和原文件比对并写进硬盘，然后才告诉你“已添加”。
- 记录相册和收藏的文件损坏时，不再被清空；图库会暂时打不开，程序会说明怎么办。记录标题、说明、关键词和已合并照片的文件损坏时，也会原样保留并告诉你。
- 菜单和分享前的提问，只对打开时的那些照片起作用。以前如果中途有新照片进来，可能会操作到别的照片。
- 照片列表更新时，地图不再显示错误的照片（可能是已隐藏的），按地点搜索也不再找出错误的照片。刚隐藏的照片，也不会再留在相册的地图上。
- 显示器从睡眠中唤醒时，程序不再自己关闭。
- 照片中途被隐藏时（例如又从 Mac 搬了一次照片），正在放的幻灯片和分享前的提问会马上去掉它。
- 幻灯片结束，或者影片中途被隐藏时，影片会停下来。以前它可能继续播放，盖在别的照片上。
- 添加照片中断后，如果同一盘符换成了另一张存储卡，不会再接着复制那张卡。
- 隐藏和删除的照片，不再出现在“重复项目”的“已合并”里。
- 编辑时按 Esc 或“取消”，刚做的修改不会就此丢掉：程序会说已放弃修改，按 Ctrl + Z 可以找回来。
- 一个日期异常的文件，不会再让其他照片显示不出来。
- 照片列表损坏后会自动重新生成；有时需要重新打开一次程序。
- 在文件资源管理器里清空已删除的照片后，“最近删除”会马上更新。
- 有文件夹打不开、里面的照片没有显示时，程序会告诉你。
- 名字损坏的文件不再让列表变来变去；程序会告诉你是哪个文件。

还没修好，和 0.1.0 一样：

- 如果图库里还有旧版本的副本，把照片换回那个旧版本后，会丢掉收藏和相册，隐藏的照片会重新显示出来。会被其他软件替换或移动的照片，请不要依赖“隐藏”。
- 有些 OneDrive 文件夹里的照片不会显示，文件还在原处。在另一些同步文件夹里，程序查看图库时，会把只在网盘上的照片下载到这台电脑。请把图库放在不同步的文件夹里。

## 0.1.0, preview

The first version for others to try. What it does and what is not right yet: [README](README.md).
