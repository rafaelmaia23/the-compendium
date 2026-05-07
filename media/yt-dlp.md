# yt-dlp

> Download videos and audio from YouTube and 1000+ other sites. Fork of youtube-dl with more features and active maintenance.

**Docs:** [github.com/yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) | **Install:** `pipx install yt-dlp` (recommended) or `sudo apt install yt-dlp`

---

## Quick Reference

```bash
# download video in best quality
yt-dlp URL

# download audio only as mp3
yt-dlp -x --audio-format mp3 URL

# download a whole playlist
yt-dlp URL_PLAYLIST

# download with custom filename
yt-dlp -o "%(title)s.%(ext)s" URL

# list available formats without downloading
yt-dlp -F URL
```

---

## Core Concepts

- **Format selection:** yt-dlp downloads the "best" format by default, but you can pick specific video/audio streams using format codes (`-f`) or selectors (`bestvideo+bestaudio`)
- **Output template:** `-o` uses placeholders like `%(title)s`, `%(uploader)s`, `%(id)s` to build filenames
- **Post-processing:** ffmpeg is required for merging streams, converting audio, embedding metadata. Install it.

---

## Syntax

```
yt-dlp [OPTIONS] URL [URL...]
```

---

## Common Flags / Options

```bash
# -F => list all available formats
yt-dlp -F URL

# -f => choose specific format
yt-dlp -f 22 URL                    # format code 22 (720p mp4)
yt-dlp -f "bestvideo+bestaudio" URL # best video + best audio merged

# -x => extract audio only
yt-dlp -x URL

# --audio-format => convert audio to specific format
yt-dlp -x --audio-format mp3 URL    # options: mp3, m4a, opus, flac, wav

# --audio-quality => audio quality (0=best, 9=worst, or bitrate like 192K)
yt-dlp -x --audio-format mp3 --audio-quality 0 URL

# -o => output filename template
yt-dlp -o "%(title)s.%(ext)s" URL

# -P => download path
yt-dlp -P ~/Videos URL

# --write-subs / --write-auto-subs => download subtitles
yt-dlp --write-subs --sub-lang en URL

# --embed-subs => embed subtitles into video file
yt-dlp --write-subs --embed-subs URL

# --embed-thumbnail => embed thumbnail as cover art
yt-dlp -x --audio-format mp3 --embed-thumbnail URL

# --embed-metadata => embed title, artist, etc.
yt-dlp -x --embed-metadata URL

# --download-archive => track downloaded videos to skip re-downloads
yt-dlp --download-archive downloaded.txt URL

# --cookies-from-browser => use cookies from browser (for age-restricted/private content)
yt-dlp --cookies-from-browser firefox URL

# -i => ignore errors (useful for playlists)
yt-dlp -i URL_PLAYLIST
```

---

## Real-World Use Cases

### Download a single video at best quality

```bash
# default behavior already picks best — just give it the URL
yt-dlp "https://youtube.com/watch?v=..."
```

### Download audio as mp3 with metadata and thumbnail (music)

```bash
# perfect for building a music library
yt-dlp -x --audio-format mp3 --audio-quality 0 \
  --embed-thumbnail --embed-metadata \
  -o "%(uploader)s - %(title)s.%(ext)s" \
  URL
```

### Download a playlist, organized in a folder

```bash
# creates a folder named after the playlist, files numbered in order
yt-dlp -o "%(playlist)s/%(playlist_index)s - %(title)s.%(ext)s" URL_PLAYLIST
```

### Download only new videos from a channel (incremental)

```bash
# keeps an archive file; next run skips what's already downloaded
yt-dlp --download-archive ~/yt-archive.txt \
  -o "~/Videos/%(uploader)s/%(title)s.%(ext)s" \
  CHANNEL_URL
```

### Download in specific resolution (e.g. cap at 1080p)

```bash
# avoids huge 4K files when you don't need them
yt-dlp -f "bestvideo[height<=1080]+bestaudio/best[height<=1080]" URL
```

### Download with subtitles burned in (or as separate file)

```bash
# embedded subs (toggleable in the player)
yt-dlp --write-subs --sub-lang "en,pt" --embed-subs URL

# separate .srt file
yt-dlp --write-subs --sub-lang en --convert-subs srt URL
```

### Download a section of a video (no full download)

```bash
# downloads only from 1m30s to 3m45s — saves bandwidth and time
yt-dlp --download-sections "*1:30-3:45" URL
```

### Download age-restricted content

```bash
# pulls cookies from your browser session
yt-dlp --cookies-from-browser firefox URL
# also works: chrome, chromium, brave, edge, safari, vivaldi
```

### Live stream recording

```bash
# records from start; --wait-for-video polls until it goes live
yt-dlp --wait-for-video 60 URL_LIVESTREAM
```

---

## Combining with Other Tools

```bash
# batch download from a list of URLs
yt-dlp -a urls.txt

# pipe URL from clipboard (Linux with xclip)
xclip -o | xargs yt-dlp

# extract audio and convert in one go (requires ffmpeg)
yt-dlp -x --audio-format mp3 --postprocessor-args "-af volume=0.8" URL

# rename downloads after the fact
yt-dlp --print after_move:filepath URL | xargs -I{} mv {} ~/Music/
```

---

## Configuration

```bash
# location (any of these work)
~/.config/yt-dlp/config
~/.yt-dlp.conf

# example config — flags here are applied to every run
-o "~/Videos/%(uploader)s/%(title)s.%(ext)s"
--embed-metadata
--embed-thumbnail
-i
--download-archive ~/.config/yt-dlp/archive.txt
```

---

## Gotchas & Notes

- **Update often:** YouTube changes things constantly and breaks yt-dlp. Run `yt-dlp -U` (or `pipx upgrade yt-dlp`) regularly.
- **ffmpeg is required** for: merging video+audio streams, audio conversion, embedding subtitles, embedding thumbnails. Install it.
- **`-x` doesn't pick the best audio source automatically** in all cases — for highest quality, combine with `--audio-quality 0`.
- **Playlist URLs vs video URLs:** if a video URL has `&list=...`, yt-dlp downloads the WHOLE playlist by default. Use `--no-playlist` to download just the video.
- **Filename templates need escaping in some shells:** wrap `-o` value in quotes always.
- **`apt` version is usually outdated.** Prefer `pipx install yt-dlp` or download the binary directly.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `ERROR: Sign in to confirm your age` | Age-restricted video | `--cookies-from-browser firefox` |
| `Requested format is not available` | Format code changed | Run `-F` to see current codes |
| `HTTP Error 403: Forbidden` | yt-dlp out of date | `yt-dlp -U` or `pipx upgrade yt-dlp` |
| Audio and video not merging | ffmpeg not installed | `sudo apt install ffmpeg` |
| Playlist downloads stop on first error | Default fail-fast behavior | Add `-i` to ignore errors |
| Slow downloads / throttling | YouTube rate limiting | Try `--throttled-rate 100K` or wait |

---

## See Also

- `ffmpeg` — required dependency, also useful standalone for video manipulation
- `aria2c` — can be used as external downloader for speed: `--downloader aria2c`
- [Output template docs](https://github.com/yt-dlp/yt-dlp#output-template) — full list of `%(...)` placeholders
- [Format selection docs](https://github.com/yt-dlp/yt-dlp#format-selection) — for advanced `-f` expressions
