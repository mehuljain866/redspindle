<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/hero-dark.svg">
    <img src="assets/readme/hero-light.svg" width="100%" alt="Red Spindle hero banner with spinning optical disc and audio waveform">
  </picture>
</p>

<p align="center">
  <a href="#get-started"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/btn-install-dark.svg"><img src="assets/readme/btn-install-light.svg" width="32%" alt="Quick Install"></picture></a>&nbsp;
  <a href="https://github.com/mehuljain866/redspindle/releases/latest"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/btn-releases-dark.svg"><img src="assets/readme/btn-releases-light.svg" width="32%" alt="Standalone Releases"></picture></a>&nbsp;
  <a href="#cli-reference"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/btn-cli-dark.svg"><img src="assets/readme/btn-cli-light.svg" width="32%" alt="CLI and Features"></picture></a>
</p>

<p align="center">
  <strong>Offline-first Spotify playlist &amp; track downloader, universal ID3v2/TPE2 tag harmonizer, dual-layer lyrics embedder, and 300 DPI CD-R burn studio.</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg?style=flat" alt="MIT License" /></a>
  <a href="https://github.com/mehuljain866/redspindle/actions/workflows/tests.yml"><img src="https://github.com/mehuljain866/redspindle/actions/workflows/tests.yml/badge.svg" alt="Test Suite" /></a>
  <img src="https://img.shields.io/badge/Metadata-Universal%20ID3v2-007ACC?style=flat" alt="Universal ID3v2" />
  <img src="https://img.shields.io/badge/Split--Album%20Fix-TPE2%20%2F%20aART-FA2D48?style=flat" alt="Split-Album Fix" />
  <img src="https://img.shields.io/badge/Lyrics-.lrc%20%2B%20Embedded-2E7D32?style=flat" alt="Lyrics .lrc + Embedded" />
  <img src="https://img.shields.io/badge/CD--R%20Burn-700MB%20%2F%2080m-E65100?style=flat" alt="CD-R Smart Packing" />
  <img src="https://img.shields.io/badge/Sticker%20Studio-300%20DPI%20Print-00897B?style=flat" alt="CD Sticker Studio" />
</p>

---

## The details

| Area | Specification |
| :--- | :--- |
| **Audio Formats** | `mp3`, `m4a`, `flac`, `opus`, `wav` (`128k` to `320k`) |
| **Metadata & Art** | Unified `TPE2` / `aART` Album Artist, `rtng` `[E]` / `[Clean]`, 640&times;640 baseline JPEG |
| **Lyrics** | Sidecar `.lrc` files + embedded `USLT` / `©lyr` / `lyrics` (Hinglish, Devanagari, Original) |
| **Concurrency** | 4&ndash;6 parallel download threads + incremental folder sync (unlimited playlist length) |
| **CD-R / DVD Targets** | 700 MB Data CD, 80-min Audio CD (`CD-DA`), 74-min Audio CD, 4.7 GB Data DVD |
| **Disc Art Output** | 300 DPI 1:1 printable A4 sheets (Polar Fan, Concentric Tiles, R&times;C Grid, 15mm/40mm hub) |
| **Platforms** | Windows (`RedSpindle-Windows.exe`), Linux (`RedSpindle-Linux`), macOS (`Red Spindle.app`), Python 3.10+ |
| **Configuration** | Zero Spotify API key, developer account, or login required |

> [!IMPORTANT]
> **Safety & Design Boundaries**
> - **Tag Repair (`--fix-tags`)**: Supports `--dry-run` simulation and writes an automatic `.redspindle_tag_backup_<timestamp>.json` snapshot before modifying headers (`--restore-tags` reverts all changes). Audio streams are never re-encoded during tag repair.
> - **CD Burn Prep**: Exports numbered folders (`Disc 1/`, `Disc 2/`), `playlist.m3u`, and `disc_tracklist.txt`. It does not burn discs directly or write raw `.iso`/`.bin` images; burn the exported folders with Windows Media Player, CDBurnerXP, ImgBurn, or iTunes.
> - **FFmpeg**: Python installs bundle `imageio-ffmpeg` as a fallback and standalone builds include its binary, though a full system FFmpeg build is recommended for wider codec support.

---

## How it works

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/pipeline-dark.gif">
    <img src="assets/readme/pipeline-light.gif" width="100%" alt="Animated 4-stage download, metadata, tagging, and output pipeline">
  </picture>
</p>

1. **Metadata & Lyrics Lookup**: Queries Spotify for track/album/playlist metadata and 640&times;640 cover art, and fetches timestamped lyrics from LRCLIB (with automatic Devanagari-to-Hinglish transliteration if enabled).
2. **Parallel Audio Acquisition**: Matches explicit or clean radio edit streams via YouTube / YouTube Music (`yt-dlp`) across 4&ndash;6 concurrent threads and encodes cleanly with FFmpeg. Incremental sync skips tracks already on disk.
3. **Universal Hardware-Safe Tagging**: Embeds unified `TPE2`/`aART` Album Artist tags (preventing split albums), `rtng` content ratings, baseline 640&times;640 JPEGs (preventing decode crashes on iPods and car stereos), and dual-layer lyrics (`.lrc` sidecars + `USLT`/`©lyr`/`lyrics`).

<p align="center">
  <img src="assets/screenshot.png" alt="Red Spindle Desktop Application Main Window" width="540" />
</p>

---

## Get started

### 1-Line Quick Install

**Windows (PowerShell):**
```powershell
irm https://raw.githubusercontent.com/mehuljain866/redspindle/main/install.ps1 | iex
```

**macOS / Linux (Terminal):**
```bash
curl -fsSL https://raw.githubusercontent.com/mehuljain866/redspindle/main/install.sh | bash
```

### Standalone Binaries (No Python Required)

Download portable single-file builds from [**Latest Releases**](https://github.com/mehuljain866/redspindle/releases/latest):

| Platform | Binary | Launch |
| :--- | :--- | :--- |
| **Windows** | `RedSpindle-Windows.exe` | Double-click directly |
| **Linux** | `RedSpindle-Linux` | `chmod +x RedSpindle-Linux && ./RedSpindle-Linux` |
| **macOS** | `Red Spindle.app` (`RedSpindle-macOS.zip`) | Unzip and open `Red Spindle.app` |

### Running from Source

- **Desktop App**: Double-click the **Red Spindle** desktop shortcut, or run `python gui.py`.
- **Command Line**:
  ```powershell
  # Download a playlist with 4 parallel threads (skips existing tracks automatically)
  python spotify_dl.py https://open.spotify.com/playlist/<id> -o "C:\Music\MyPlaylist" --threads 4

  # Download clean radio edits with embedded lyrics
  python spotify_dl.py https://open.spotify.com/playlist/<id> -o "C:\Music\MyPlaylist" --explicit-mode clean
  ```

<a id="cli-reference"></a>
<details>
<summary><strong>Full CLI Flags &amp; Command Examples</strong></summary>

#### Common CLI Commands

```powershell
# Single track download
python spotify_dl.py https://open.spotify.com/track/4cOdK2wGLETKBW3PvgPWqT -o "C:\Music"

# Download with Hinglish transliteration (default)
python spotify_dl.py https://open.spotify.com/playlist/<id> --lyrics-script hinglish

# Downsize existing library to 192k while keeping art & ID3 tags
python spotify_dl.py --downsize "C:\Music\MyPlaylist" --bitrate 192k

# Dry-run split-album tag repair, apply with backup, or restore from snapshot
python spotify_dl.py --fix-tags "C:\Music\MyPlaylist" --dry-run
python spotify_dl.py --fix-tags "C:\Music\MyPlaylist"
python spotify_dl.py --restore-tags "C:\Music\MyPlaylist\.redspindle_tag_backup_<timestamp>.json"

# Switch existing library between Clean and Explicit (or tags/lyrics only)
python spotify_dl.py --update-explicit "C:\Music\MyPlaylist" --explicit-mode clean
python spotify_dl.py --update-explicit "C:\Music\MyPlaylist" --explicit-mode explicit --no-redownload --lyrics-script hinglish

# Launch interactive CD Burn Prep & Song Curator
python spotify_dl.py --cd-prep
```

#### All CLI Options

| Flag | Description | Default |
| :--- | :--- | :--- |
| `-o`, `--output` | Destination folder for downloads | `~/Music/Spotify Downloads` |
| `-t`, `--threads` | Number of parallel song downloads | `4` |
| `--format` | Output audio format (`mp3`, `m4a`, `flac`, `opus`, `wav`) | `mp3` |
| `--bitrate` | Audio bitrate (`128k`, `160k`, `192k`, `256k`, `320k`) | `320k` |
| `--explicit-mode` | Audio version: `explicit` (uncensored) or `clean` (radio edit) | `explicit` |
| `--no-lyrics` | Do not fetch or embed lyrics into audio files | `False` |
| `--lyrics-script` | Preferred script for Hindi lyrics (`hinglish`, `devanagari`, `original`) | `hinglish` |
| `--force` | Re-download songs even if already present | `False` |
| `--limit` | Limit download to first N tracks | `None` (all) |
| `--downsize` | Downsize/transcode all songs in a folder to target bitrate | `None` |
| `--fix-tags` | Harmonize Album Artist tags to fix fragmented albums | `None` |
| `--dry-run` | Simulate tag repairs without writing to disk | `False` |
| `--no-recursive` | Scan only the specified folder, skipping subdirectories | `False` |
| `--no-backup` | Skip creating a safety tag backup JSON snapshot | `False` |
| `--restore-tags` | Restore original audio tags from a backup JSON snapshot | `None` |
| `--update-explicit` | Update existing songs in a folder to Explicit or Clean | `None` |
| `--no-redownload` | Update tags/lyrics only without re-downloading audio | `False` |
| `--cd-prep` | Launch interactive CD Burn Prep &amp; Song Curator tool | `False` |

</details>

---

## Explicit vs Clean & Dual-Layer Lyrics

Choose uncensored tracks or official clean radio edits with profanities filtered from embedded lyrics. Red Spindle writes standard `.lrc` sidecars for desktop/Android players (Poweramp, Musicolet, Foobar2000, VLC) **and** embeds lyrics inside container tags (`USLT` for MP3, `©lyr` for M4A, `lyrics` for FLAC) for Apple Music, iOS, iPods, and car stereos.

For Hindi/Bollywood songs, **Hinglish (English Letters)** is enabled by default to convert Devanagari lines (such as `नैना थके थके`) into Romanized lyrics (`naina thake thake`) while keeping all timestamps intact.

<p align="center">
  <img src="assets/screenshot-explicit.png" alt="Explicit and Clean Audio / Lyrics Manager" width="540" />
</p>

---

## Library Tag Repair & Storage Downsizing

| Split-Album Repair (`--fix-tags`) | Audio Downsizing (`--downsize`) |
| :---: | :---: |
| <img src="assets/screenshot-split-albums.png" alt="Fix Split Albums Tool" width="420" /> | <img src="assets/screenshot-downsize.png" alt="Downsize and Adjust Audio Quality" width="420" /> |
| Unifies `TPE2`/`aART` across guest-featured tracks and clusters distinct releases sharing identical titles (e.g., *Greatest Hits*) with dry-run preview and `.json` backup. | Inspects actual source bitrates and shows only valid lower bitrates (`192k`, `160k`, `128k`) with calculated storage savings while keeping art and tags intact. |

> [!NOTE]
> Re-encoding a lower-bitrate file upward cannot restore lost frequencies. To upgrade low-bitrate tracks to 320 kbps, enable **Overwrite existing tracks (force re-download)** in the main window and click **Start Download**.

<details>
<summary><strong>Player-Specific Metadata Refresh Notes (Windows Media Player, Apple Music / iTunes)</strong></summary>

- **Windows Media Player / Media Player**: Automatically detects updated `TPE2` tags and regroups tracks under a single album tile.
- **Apple Music &amp; iTunes**: For already-imported tracks, select the affected songs, open **Get Info** (`Ctrl + I` on Windows, `Cmd + I` on macOS), and click **OK** to force a metadata cache reload before re-syncing an iPhone or iPod.

</details>

---

## CD Burn Prep & 300 DPI Sticker Studio

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/cd-studio-dark.gif">
    <img src="assets/readme/cd-studio-light.gif" width="100%" alt="Animated CD Burn Prep curator, Data/Audio CD packing meters, and 300 DPI Polar Fan sticker preview">
  </picture>
</p>

Curate tracks rapidly with SDL2 playback and keyboard shortcuts, pack discs automatically into `Disc 1/`, `Disc 2/` folders with `playlist.m3u` and `disc_tracklist.txt`, and print 1:1 scale 300 DPI disc labels or jewel-case inserts.

| Feature | Data CD (MP3 CD) | Standard Audio CD (Red Book CD-DA) |
| :--- | :--- | :--- |
| **Format** | Filesystem storage (ISO 9660 / Joliet / UDF) | Red Book audio sectors (IEC 60908, 16-bit 44.1 kHz PCM) |
| **Capacity Metric** | **File size** (up to ~700 MB per CD-R) | **Running time** (up to **80 minutes** per CD-R, or 74 min) |
| **Song Count** | ~100 to 180+ tracks (varies with bitrate) | ~15 to 20 tracks (compression does not increase capacity) |
| **Player Support** | MP3 CD players, modern car stereos, DVD/Blu-ray, PCs | Standalone CD players, vintage Hi-Fi systems, all car stereos |

<p align="center">
  <img src="assets/screenshot-cd-prep.png" alt="CD Burn Prep and Song Curator" width="540" />
</p>

<details>
<summary><strong>Curator Keyboard Shortcuts &amp; Multi-Disc Packing Details</strong></summary>

- **Up Arrow**: Keep / Select current song
- **Down Arrow**: Skip / Reject current song
- **Right Arrow**: Seek forward (`+5s` single-tap, `+10s` double-tap)
- **Left Arrow**: Seek backward (`-5s` single-tap, `-10s` double-tap)
- **Spacebar / P**: Play / Pause toggle
- **Backspace / Z**: Undo last decision
- Progress auto-saves to `cd_curation_session.json` and exports via `ThreadPoolExecutor`. Supported targets: **700 MB Data CD** (~690 MB cap), **80 Min Audio CD** (78 min cap), **74 Min Audio CD** (72 min cap), and **4.7 GB Data DVD** (4.6 GB cap).

</details>

### CD & Grid Art Studio (300 DPI Printable Layouts)

| Style 1: Curved Polar Fan | Style 2: Concentric Tiles | Style 3: Any-by-Any Grid |
| :---: | :---: | :---: |
| <img src="assets/screenshot-art-curved.png" alt="Style 1: Curved Polar Fan" width="280" /> | <img src="assets/screenshot-art-tiles.png" alt="Style 2: Concentric Tiles" width="280" /> | <img src="assets/screenshot-art-grid.png" alt="Style 3: Any-by-Any Grid" width="280" /> |
| Full-bleed annular wedges curving to disc rim | Square covers rotated tangentially in rings | R&times;C grids for jewel cases (120&times;120 mm), tray cards (150&times;118 mm), posters |

Includes automatic album-art deduplication, custom center hub typography, 15&ndash;20 mm or 40 mm spindle cutouts, alignment crosshairs, 1:1 printable A4 sheets, and 1-click clipboard copy.

<p align="center">
  <img src="assets/cd-player.gif" alt="Printed 1:1 scale CD sticker loaded in a CD player tray" width="320" /><br />
  <em>Printed 1:1 scale disc sticker loaded in a CD player tray.</em>
</p>

---

## Changelog & License

- Release history: [CHANGELOG.md](CHANGELOG.md)
- License: [MIT License](LICENSE)
