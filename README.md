# 📂 downloads-organizer

[![Shell](https://img.shields.io/badge/Bash-4.0%2B-4EAA25?style=flat-square&logo=gnubash&logoColor=white)](https://www.gnu.org/software/bash/)
[![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20macOS-333?style=flat-square&logo=linux&logoColor=white)](#requirements)
[![Dependencies](https://img.shields.io/badge/Dependencies-none-success?style=flat-square)](#requirements)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

> Turn a Downloads folder of hundreds of loose files into **seven folders** — sorted by file type, with anything old tucked into a dated archive. One command, no dependencies, safe by default.

A real run on a 386-item, 6.3 GB Downloads folder left **zero loose files** at the top level:

![sort-downloads in action](docs/screenshot.png)

---

## 📖 Table of Contents

- [Why](#-why)
- [How it works](#-how-it-works)
- [Install](#-install)
- [Usage](#-usage)
- [Automate it](#-automate-it-weekly-cron)
- [File type map](#-file-type-map)
- [Safety](#-safety)
- [Undo](#-undo)
- [Configuration](#-configuration)
- [Requirements](#-requirements)
- [License](#-license)

---

## 💡 Why

Most "organize your files" schemes fail because they sort by **project**, and you never know which project a file belongs to at the moment you download it.

This sorts by **file type**, which is automatic, plus one time rule:

> **Anything older than N days moves to `_Old/<year>/`.**

The insight behind it: in a typical Downloads folder, well over 90% of files haven't been touched in months. They aren't working files — they're cold storage. So they shouldn't be competing for your attention. Get them out of sight but keep them searchable, and the folder stays readable forever.

---

## ⚙️ How it works

```
~/Downloads/
├── Images/         png jpg jpeg webp svg gif bmp tiff heic ico
├── Documents/      pdf docx xlsx pptx csv txt md odt epub
├── Media/          mp4 mkv mov avi webm mp3 m4a wav flac ogg
├── Installers/     deb rpm appimage exe msi flatpakref dmg snap
├── Compressed/     zip gz tgz bz2 xz 7z rar tar
├── Code/           json sql sh py js ts html css yml env ttf woff
├── Other/          anything unrecognised
├── Projects/       folders that were already in Downloads
└── _Old/
    ├── 2026/<bucket>/
    ├── 2025/<bucket>/
    └── 2024/<bucket>/
```

Files newer than the cutoff land in the plain buckets. Older ones land in `_Old/<year>/<bucket>/`, where the year comes from each file's own modification time.

Two axes are at work, and it's worth keeping them straight:

| | sorted by | example |
|---|---|---|
| `Compressed/`, `Images/`, … | file **type** | `backup.zip` → `Compressed/` |
| `_Old/<year>/` | file **age** | a 2025 zip → `_Old/2025/Compressed/` |

Every file gets a type bucket. Old files get that same bucket, nested one level under the year they came from. The leading underscore sorts `_Old/` away from the folders you actually use.

---

## 📦 Install

```bash
git clone git@github.com:irfanhsajid/downloads-organizer.git
cd downloads-organizer
install -Dm755 sort-downloads ~/.local/bin/sort-downloads
```

Make sure `~/.local/bin` is on your `PATH`:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
```

Verify:

```bash
sort-downloads          # dry run — prints a plan, moves nothing
```

---

## 🚀 Usage

**Preview first — this is the default.** Nothing moves until you pass `--go`.

```bash
sort-downloads            # dry run: prints exactly what would move
sort-downloads --go       # actually move the files
```

Tune the archive cutoff with `ARCHIVE_DAYS` (default `180`):

```bash
ARCHIVE_DAYS=90 sort-downloads          # preview a tighter cutoff
ARCHIVE_DAYS=90 sort-downloads --go     # commit to it
```

Point it at a different folder with `DOWNLOADS_DIR`:

```bash
DOWNLOADS_DIR=~/Desktop sort-downloads
```

Sample output:

```
=== DRY RUN — would move ===
     1  _Old/2012/Code/
    12  _Old/2024/Images/
    51  _Old/2025/Images/
   102  _Old/2026/Images/
    37  Images/
    17  Documents/
    18  Media/
     7  Projects/

Run: sort-downloads --go
```

---

## ⏰ Automate it (weekly cron)

Sorting once is satisfying; the folder rots again in a month. Run it weekly and it never does:

```bash
mkdir -p ~/.local/state
( crontab -l 2>/dev/null
  echo '# Tidy ~/Downloads every Monday 09:00'
  echo '0 9 * * 1 ARCHIVE_DAYS=90 $HOME/.local/bin/sort-downloads --go >> $HOME/.local/state/sort-downloads.log 2>&1'
) | crontab -
```

Check it took, and that the daemon is alive:

```bash
crontab -l
systemctl is-active cron    # or: crond
```

Logs land in `~/.local/state/sort-downloads.log`. Remove the job with `crontab -e`.

---

## 🗂 File type map

| Bucket | Extensions |
|---|---|
| `Images/` | `png` `jpg` `jpeg` `webp` `svg` `gif` `bmp` `tiff` `heic` `ico` |
| `Documents/` | `pdf` `docx` `doc` `xlsx` `xls` `pptx` `ppt` `csv` `txt` `md` `odt` `epub` |
| `Media/` | `mp4` `mkv` `mov` `avi` `webm` `mp3` `m4a` `wav` `flac` `ogg` |
| `Installers/` | `deb` `rpm` `appimage` `exe` `msi` `flatpakref` `dmg` `snap` |
| `Compressed/` | `zip` `gz` `tgz` `bz2` `xz` `7z` `rar` `tar` |
| `Code/` | `json` `sql` `sh` `py` `js` `ts` `html` `css` `yml` `yaml` `env` `ttf` `otf` `woff` `woff2` |
| `Other/` | everything else, including extensionless files |

Add your own by editing the `bucket_for()` case statement at the top of the script.

---

## 🛡 Safety

The script is built so a mistake costs you nothing:

- **Dry run by default.** It only moves files when you pass `--go`.
- **Never overwrites.** Uses `mv -n`, so a name collision leaves both files untouched.
- **Never deletes.** There is no `rm` anywhere in it.
- **Skips in-progress downloads.** `.part` and `.crdownload` files are left alone.
- **Skips dotfiles.** Your `.env` and friends stay put.
- **Handles spaces and unicode.** Null-delimited `find`, fully quoted throughout.
- **Won't re-sort itself.** Its own bucket folders are excluded from the folder sweep.

---

## ↩️ Undo

Take a manifest before your first real run and you can always retrace a file:

```bash
cd ~/Downloads
find . -maxdepth 1 -mindepth 1 -printf '%p\n' | sort > .sort-manifest-pre-$(date +%F).txt
```

Filenames are never changed, only locations — so finding anything afterwards is just:

```bash
find ~/Downloads -iname '*invoice*'
```

To flatten everything back to the top level:

```bash
cd ~/Downloads
find . -mindepth 2 -type f -exec mv -n -- {} . \;
find . -mindepth 1 -type d -empty -delete
```

---

## 🔧 Configuration

| Variable | Default | Meaning |
|---|---|---|
| `ARCHIVE_DAYS` | `180` | Files older than this go to `_Old/<year>/` |
| `DOWNLOADS_DIR` | `$HOME/Downloads` | Folder to organize |

---

## 📋 Requirements

- **Bash 4.0+** (associative arrays)
- **GNU coreutils** — `find`, `date`, `stat`

Works on any Linux distro out of the box. On macOS, install GNU coreutils and findutils via `brew install coreutils findutils`, since BSD `find` lacks `-printf` and BSD `date` lacks `-r`.

---

## 📄 License

[MIT](LICENSE) © Irfan H Sajid
