# iMusic DB

**iMusic DB** is a fast, lightweight desktop music library manager, metadata tagger, and media downloader built with **Rust + Tauri**.

> Developed by **Fumino Shiiori** · **Saisuit Studio**  
> Current Release: **V1.2.8**

---

## Key Features

- **Smart Metadata & Cover Art Tagging**
  - Search albums and tracks across Apple iTunes Store regions (US, JP, TH, GB, KR, and more).
  - Write high-resolution album covers (`500px` up to `3000px`) and clean ID3v2.3 / MP4 / FLAC tags while preserving Windows Explorer thumbnails.
  - Batch **Auto-match** and **Audio fingerprint verification** against iTunes 30s previews to confirm accurate track matches.

- **Multi-Source Downloader & Queue**
  - Built-in search and download queue with concurrent download support.
  - Supports **SoundCloud**, **YouTube** (audio & music videos up to 8K), and custom external **Plugins** (e.g. QQ Music, NetEase, Spotify).
  - Live search autocomplete with recent history and suggestions.

- **Export Presets (e.g. iPod Preset)**
  - One-click preset selector in the bottom-right footer (`Off`, `iPod preset`, `Lossless`, `Custom`, or user-defined presets).
  - Convert downloads automatically to **ALAC (.m4a lossless)**, **FLAC**, **AAC**, **MP3**, **Opus**, or **WAV** with configurable sample rate, bit depth, and cover max size.
  - Option to output a **single converted file** directly or keep the original file alongside a **separate preset folder**.

- **Name for Car & Auto Karaoke / Romaji**
  - Converts Thai titles/artists/albums/filenames to readable ASCII karaoke and Japanese (Kanji / Hiragana / Katakana) to accurate context-aware Romaji (`lindera` + IPADIC).
  - Can be toggled independently via **Name for car** or configured per-preset via **Auto karaoke and romaji**.

- **Built-in Tools & Auto-Updater**
  - Automatic detection and per-tool updating for `yt-dlp`, `ffmpeg`, `ffprobe`, plus support for custom CLI tools.
  - Automatic update check on startup and one-click **Update this app** via GitHub Releases (`tauri-plugin-updater`).

---

## How to Use

1. **Tagging Existing Local Files**
   - Drag and drop audio files or a folder into the **Files** panel (or use **Choose folder / Choose files**).
   - Enable **Auto-match new files** to automatically match tracks with iTunes metadata, or double-click any file to search manually.
   - Toggle **Replace cover**, **Replace metadata**, and **Name for car** as needed, then click **Write to files**.

2. **Downloading Music & Music Videos**
   - Type a song, artist, or album in the top search bar and choose a tab (**Albums**, **Songs**, **YouTube**, or an enabled **Plugin**).
   - Click a result to preview, compare sources/formats, and click **Download**.
   - Use the **Convert** selector in the bottom-right footer to switch between normal downloads (`Off`) and automatic preset conversion (e.g. `iPod preset`).

3. **Customizing Settings**
   - Click the gear icon (**Settings**) to configure download folders, file naming templates (`{artist} - {title}`), audio sources, export presets, plugins, and CLI tools.
   - Clicking outside the Settings window automatically saves your latest changes.

---

## Application Architecture

```text
iMusic DB
├── Frontend (HTML / CSS / Vanilla JS)
│   ├── Search bar, autocomplete & region/source tabs
│   ├── Local file matcher, metadata review & footer controls
│   └── Download queue drawer, source picker & settings modal
│
└── Backend (Rust + Tauri v2)
    ├── iTunes Search & Audio Fingerprint Verification
    ├── Download Queue Manager (yt-dlp / custom plugins)
    ├── Tag & Cover Writer (ffmpeg ID3v2.3 + lofty)
    ├── Audio Converter & Export Presets (ALAC / FLAC / AAC / MP3)
    ├── Thai Karaoke & Japanese Romaji Engine (kham-core + lindera IPADIC)
    └── Signed Auto-Updater (tauri-plugin-updater)
```

---

## License & Copyright

Copyright © 2026 **Saisuit Studio**. All rights reserved.  
Developed by **Fumino Shiiori**.

