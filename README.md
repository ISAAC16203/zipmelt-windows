<div align="center">

# ZipMelt for Windows

### Unzip big files on a nearly full drive.

ZipMelt deletes the archive **while** it extracts, so you only need room for the files.

**[⬇ Download ZipMelt-Windows-x64.zip](https://github.com/ISAAC16203/zipmelt-windows/releases/latest/download/ZipMelt-Windows-x64.zip)** · Windows 10 and 11, 64-bit · free · nothing to install

[![ZipMelt website](https://img.shields.io/badge/Website-isaac16203.github.io%2Fzipmelt-F0997B?logo=googlechrome&logoColor=white)](https://isaac16203.github.io/zipmelt/) [![Support ZipMelt on Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20ZipMelt-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/isaac5353)

<img src="docs/window.png" alt="ZipMelt for Windows: drives on the left, files in the middle, and on the right the space an archive needs to melt" width="860">

</div>

| Normal unzip | ZipMelt (Melt) |
|---|---|
| 20 GB game download → 22 GB game: **needs 42 GB free** ❌ | Same download: **needs a little over 22 GB** ✅ |

▶ **Video:** [ZipMelt for Windows in 48 seconds (MP4)](docs/ZipMelt_Windows_promo.mp4)

Looking for the phone app? **[ZipMelt for Android](https://github.com/ISAAC16203/zipmelt)**.

## How it works

- **Works like File Explorer.** Drives with their free space on the left, your files in the middle, details on the right.
- **Click an archive** to see what it needs before you start, for example "Melt needs 286 MB" for a 2.8 GB archive.
- **Melt** extracts and erases the archive as it goes. **Extract** keeps it.
- **Double-click an archive** to look inside it like a folder, and extract only the files you pick.
- **Drag and drop** archives in to open them, or files and folders to pack them into a new ZIP or 7z.
- **Cut, copy and paste** files with the buttons at the top, the right-click menu, or Ctrl+X, Ctrl+C and Ctrl+V. It works to and from File Explorer too.
- **Stop any time.** Press Stop, close ZipMelt or restart the PC, then open the archive again and choose **Continue melting**. **Restore** turns what is left back into a normal archive.
- Right-click menu, Rename (F2), Delete to the Recycle Bin, and Explorer's keys: Enter, Backspace, Alt+arrows, F5, Ctrl+L, Ctrl+O.
- Your PC won't go to sleep while ZipMelt is working.

<img src="docs/cut_copy_paste.png" alt="Right-click menu in ZipMelt with Cut, Copy and Paste into this folder" width="640">

## Install

1. Download **[ZipMelt-Windows-x64.zip](https://github.com/ISAAC16203/zipmelt-windows/releases/latest/download/ZipMelt-Windows-x64.zip)** and unzip it.
2. Keep the `ZipMelt` folder together and run `ZipMelt.exe`.
3. Windows may say "Windows protected your PC", because ZipMelt is new and not code-signed. Click **More info › Run anyway**.

**Open archives from File Explorer:** right-click an archive › Open with › Choose another app › More apps › Look for another app on this PC › pick `ZipMelt.exe`.

<details>
<summary><b>What to expect for each format</b></summary>

| Archive | Melt |
|---|---|
| ZIP, tar, .tar.gz / .tar.bz2 / .tar.xz / .tar.zst | Shrinks file by file. Extra space needed: about the size of the largest single file. |
| 7z | Shrinks one compressed block at a time. A 7z made with 7-Zip's default "solid" setting is a single block, so it can't shrink until the end and needs room for both. |
| Split archives (.7z.001, .part1.rar, .zip + .z01) | Each part is deleted as soon as it's finished. |
| ISO, CAB and other formats | Extracted, then the archive is deleted once every file is checked. |

Before it starts, ZipMelt checks whether the extraction fits and tells you which mode fits. It always keeps 1 GB free on the drive.

</details>

## Support ZipMelt

ZipMelt is free. If it saved you some space, you can buy me a coffee on **[Ko-fi](https://ko-fi.com/isaac5353)**. It helps me keep improving it.

## Credits

Built on [HatchZip](https://github.com/xevrion/hatchzip), [7-Zip](https://www.7-zip.org/) and UnRAR. Licences are in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md), the [`licenses`](licenses) folder, and inside the download.
