<p align="center">
  <img src="assets/cover.png" alt="FlashFiles. Files in a flash. The file manager for macOS and Windows that never freezes." width="100%">
</p>

<h1 align="center">FlashFiles</h1>

<p align="center">
  <b>The file manager for macOS and Windows that never freezes.</b><br>
  Tabs, two panes, archives that open like folders, a preview on Space and fast transfer between your computers.<br>
  Written in Rust. Free.
</p>

<p align="center">
  <a href="https://cdavio.github.io/FlashFiles/"><b>Website</b></a> ·
  <a href="#terminal"><b>Terminal</b></a> ·
  <a href="#github"><b>GitHub</b></a> ·
  <a href="#application"><b>Application</b></a>
</p>

<p align="center">
  <img src="assets/app-window.png" alt="The FlashFiles window on macOS: sidebar, toolbar and a folder listing." width="92%">
</p>

## Why it is fast

<table>
  <tr>
    <td width="50%"><img src="assets/feature-1.png" alt="2 panes, side by side. Each with its own tabs, history and view."></td>
    <td width="50%"><img src="assets/feature-2.png" alt="0 waits on the window. Listing, thumbnails and copies run beside the interface."></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/feature-4.png" alt="Fast transfer over your own network. Mac to PC, no cloud in between."></td>
    <td width="50%"><img src="assets/feature-3.png" alt="49 languages. The same app on macOS and on Windows."></td>
  </tr>
</table>

The window never waits on the disk. Listing, icons, thumbnails, searches and every copy run
beside the interface instead of inside it, so a slow network share or a folder of 100,000
files cannot stall it.

## Fast transfer, measured

<p align="center">
  <img src="assets/speed-test.png" alt="Speed example on an Apple M4 Pro: 5,000 small files in 0.47 seconds; a 1 GB file at 184 MB/s; the link alone at 196 MB/s." width="92%">
</p>

Two FlashFiles devices on one Mac (Apple M4 Pro), talking the real protocol over the loopback
address: QUIC, TLS 1.3, every file verified on arrival. The middle of three runs.

| Example | Result |
| --- | --- |
| 5,000 small files, 4 KB each | 0.47 s, about 10,700 files a second |
| One 1 GB file | 5.8 s, 184 MB/s |
| The link alone, no disk | 196 MB/s up, 190 MB/s down |

No cable or Wi-Fi is in the way in this test, so it shows the engine's ceiling. Between two
computers the network sets the speed: a gigabit cable carries about 118 MB/s.

## Get FlashFiles

Three ways in. All three lead to the same release.

> FlashFiles 1.0.2 is out for macOS. The Windows version is not released yet, so the Windows
> command and installer below do not work for now.

### Terminal

macOS:

```sh
curl -fsSL https://github.com/CDAVIO/FlashFiles/releases/latest/download/install.sh | sh
```

Windows (PowerShell), not released yet:

```powershell
irm https://github.com/CDAVIO/FlashFiles/releases/latest/download/install.ps1 | iex
```

### GitHub

Every release, with its notes, is listed under [Releases](https://github.com/CDAVIO/FlashFiles/releases).
Found a bug or want a feature? Open an [issue](https://github.com/CDAVIO/FlashFiles/issues).

### Application

| System | File | Needs |
| --- | --- | --- |
| macOS | [`flashfiles-mac.dmg`](https://github.com/CDAVIO/FlashFiles/releases/latest/download/flashfiles-mac.dmg) | macOS 26, Apple silicon or Intel |
| Windows | `flashfiles-win-Setup.exe`, not released yet | Windows 11, x64 or ARM64 |

Open the disk image and drag FlashFiles onto Applications. It asks for no administrator rights.

FlashFiles is not yet signed with an Apple Developer ID. The first time you open a copy
downloaded in a browser, macOS says it cannot check it: open System Settings › Privacy &
Security and choose Open Anyway, once. A copy installed with the terminal command opens
straight away.

From 1.0.2 on, FlashFiles updates itself: it looks for a new release soon after it starts and
every two hours, downloads it, checks it, and puts it in place when you quit or restart the app.
Settings › About has the switch and a Check for updates button.

## What is inside

| | |
| --- | --- |
| **Two panes and tabs** | Each pane keeps its own tabs, history and view. Drag across the middle to copy or move. |
| **Fast transfer (Ferry)** | Files and folders go straight to FlashFiles on your other computers on the same network, encrypted with QUIC and TLS 1.3. Pair once with a six-digit code; a broken transfer resumes from the same byte. |
| **Archives open like folders** | ZIP, 7z, RAR, tar and ISO: browse, extract and edit in place. Compressing shows its progress and can be stopped. |
| **Preview on Space** | It runs as its own program, so a heavy video never slows the file manager down. |
| **Command palette** | Every command a few keystrokes away, and every shortcut can be changed. |
| **Updates by itself** | A new version is downloaded in the background, checked against its checksum and signature, and installed when you quit. |
| **Undo almost anything** | Renames, copies, moves and deletes can be taken back, in order. |
| **Tags, bulk rename, Git** | Colour tags, a rename tool for hundreds of files at once and a Git status column. |
| **Converter** | Pictures, sound, video, documents and archives into other formats from the right-click menu. |
| **Servers as folders** | Network shares, FTP and SFTP sit in the sidebar like any other place. |

<p align="center">
  <img src="assets/site.png" alt="The FlashFiles website: the icon above the line Files in a flash, with a Dock of sections at the bottom." width="92%">
</p>

## Licence

FlashFiles is free to use. It contains open-source software used under the MIT licence: the
licence text and its copyright notice are in [LICENSE](LICENSE) and travel inside every copy of
the app (Settings › About › Third-party libraries › Licence).

<p align="center"><sub>© 2026 CDAV.IO</sub></p>
