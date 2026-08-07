# Advanced Mode

**You almost certainly don't need this page.** Chaturdown works completely fine, indefinitely, without touching anything below — everyone starts on plain `models.txt` watching, and that's a perfectly good place to stay. This page exists for a handful of specific situations: you're watching a lot of rooms and hitting rate limits, you want long recordings automatically split into smaller files, you're tight on disk space, or you just want a more detailed dashboard. If none of that sounds like you, head back to [Usage](https://github.com/reveler-hub/Chaturdown#usage) in the main README.

Every setting below lives in the same configuration block near the top of `Chaturdown.py`, further down from the basics covered in [Configure](https://github.com/reveler-hub/Chaturdown#configure). Every one of them defaults to being **off** — an unmodified `Chaturdown.py` behaves identically with or without this whole page existing.

## Checking many rooms without hitting rate limits

```python
USE_FOLLOWED_ROOMS_BULK_CHECK = False
```

By default, Chaturdown checks each `models.txt` username one at a time. If you're watching a lot of rooms, that's a lot of individual requests every poll cycle, which can occasionally trip Chaturbate's rate limiting. Setting this to `True` switches to a single request instead — the same one `chaturbate.com/followed-cams/` itself uses — that reports every currently-online room the account behind `Chaturdown_Cookies.txt` **follows**.

The catch, and the reason this isn't the default: it only reports rooms that account actually follows. A `models.txt` username that isn't followed there will never be detected as online under this mode — it'll just look permanently offline, with no error to warn you. Only turn this on if every username in `models.txt` is followed on that account, or use it together with the next setting instead.

## Watching everyone you follow, without listing them

```python
AUTO_WATCH_FOLLOWED_ONLINE = False   # only does anything if USE_FOLLOWED_ROOMS_BULK_CHECK is also True
```

This solves the catch above a different way: instead of requiring `models.txt` to match your follow list, it automatically watches *any* followed room the bulk check above finds online — whether or not it's in `models.txt` — and stops watching it again once it's no longer online-and-followed. Nothing is ever written to `models.txt`; this only affects what Chaturdown watches in memory for the current run. Anything you *do* list in `models.txt` still works normally alongside it, followed or not.

Practical guidance — pick one of these two setups, not something in between:

- **Manual control:** both settings `False`. List exactly who you want in `models.txt`. No following required.
- **Set-and-forget:** both settings `True`. Follow whoever you want watched on the account behind `Chaturdown_Cookies.txt`; Chaturdown finds and records them automatically the moment they go live, and `models.txt` is only needed for anyone you want watched *without* following them.

Turning on `AUTO_WATCH_FOLLOWED_ONLINE` alone, without bulk-check, does nothing — there's no "who's followed" data to work from without it.

## Splitting long recordings into multiple files

```python
MAX_RECORDING_DURATION = 0    # seconds, 0 = unlimited (today's behavior: one continuous file)
MAX_RECORDING_SIZE_MB   = 0    # megabytes, 0 = unlimited
```

By default, a recording runs as one file for as long as the room stays live — that can mean a single multi-hour, multi-gigabyte file. Setting either of these starts a fresh, sequentially-numbered file (`username_002.mkv`, `_003.mkv`, …) once the current one hits the limit, with no gap in recording — useful if huge single files are awkward to move, edit, or upload. You can set one, the other, or both; whichever is hit first triggers the split. Note that the size limit can overshoot by a small amount — it's checked periodically, not on every byte written, so it can't cut off at the exact number.

## Custom filenames

```python
FILENAME_FORMAT = "{username}_{index:03d}"   # default naming, unchanged
```

Change how recordings are named. Available placeholders: `{username}`, `{index}` (auto-incrementing segment number — `{index:03d}` zero-pads it to 3 digits, e.g. `007`), `{date}` (`YYYY-MM-DD`), and `{time}` (`HH-MM-SS`), all usable in any order. The only rule: `{index}` must always appear somewhere in the template, or every segment would render to the same filename and overwrite each other.

Example: `FILENAME_FORMAT = "{username}_{date}_{index:03d}"` → `some_model_2026-08-06_001.mkv`, numbering restarting fresh each new date automatically.

## Stopping before you run out of disk space

```python
LOW_DISK_SPACE_MB = 0    # megabytes, 0 = disabled (never checks free space)
```

Once free space on the drive holding your `Videos/` folder drops below this many megabytes, Chaturdown stops starting new downloads (shown as `LOW_DISK` in the dashboard) *and* stops any download already in progress, gracefully — same as a normal stall. Recovers automatically once space frees up again. A typical real-world value is somewhere around `5000`–`10000` (5–10 GB) — enough headroom to avoid actually filling the disk, adjust to taste for how much buffer you want.

## Dashboard extras

```python
HIDE_OFFLINE_MODELS   = False   # hide offline rows entirely instead of showing them in red
SHOW_DOWNLOAD_SPEED   = False   # show an estimated MB/s next to each active download
SPEED_SAMPLE_INTERVAL = 2       # how often (seconds) the speed estimate re-samples; only matters if the above is True
```

Two independent cosmetic toggles for the TUI, useful once `models.txt` (or your follow list, under auto-watch) gets long — hiding offline rows keeps the dashboard to just what's actually recording, and the speed estimate gives a rough sense of transfer rate. The speed number is *estimated* from how fast the file on disk is growing, sampled every `SPEED_SAMPLE_INTERVAL` seconds — yt-dlp doesn't report a real speed figure with the downloader Chaturdown uses, so treat it as a useful approximation, not an exact reading.

---

See also: [Proxy](Proxy) · [Troubleshooting](Troubleshooting) · [back to README](https://github.com/reveler-hub/Chaturdown#readme)
