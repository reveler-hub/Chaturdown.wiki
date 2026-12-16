# Troubleshooting

**`❌ No cookie file for Chaturbate found`** — Export your Chaturbate cookies from your browser and save them as `Chaturdown_Cookies.txt` in the same folder as the script (see [Add cookies and set your User-Agent](https://github.com/reveler-hub/Chaturdown#add-cookies-and-set-your-user-agent) in the main README).

**`❌ Error: No usernames found`** — Add at least one Chaturbate username to `models.txt`, one per line (see [Live Model List](https://github.com/reveler-hub/Chaturdown#live-model-list)).

**`interval=...` or `stop_removed=...` appears as a row in the TUI** — You're running an older version of `Chaturdown.py` that doesn't recognize that directive yet. Update the script to the latest version (see [Live Model List](https://github.com/reveler-hub/Chaturdown#live-model-list)).

**Status bar shows "Cloudflare blocked" / 403 Forbidden** — Almost always a missing or mismatched User-Agent: it's required, and must exactly match the browser you exported cookies from — not the OS actually running the script. Run setup again (`./setup.sh` or `setup_windows.bat`) to check or change it — it shows the one currently saved (see [Add cookies and set your User-Agent](https://github.com/reveler-hub/Chaturdown#add-cookies-and-set-your-user-agent)). If it's already set correctly and the cookies are freshly exported, see [Proxy](Proxy) next — you may also need one.

**A room shows as live but the recording fails straight away with 403 Forbidden** — This is Chaturbate's video servers rejecting the connection, not your cookies or User-Agent. From December 11 to 16, 2026 they only accepted connections that looked like a real browser, and this could happen again. On Linux/macOS, make sure you're on V5.3 or newer and have run `./setup.sh` again so `curl_cffi` is installed, and that `USE_NATIVE_FETCHER` hasn't been turned off. If it still fails, try a different browser to impersonate: add `IMPERSONATE = chrome` (or `safari`) to `Chaturdown_Settings.txt`. See [Advanced Mode](Advanced-Mode#fixing-fragmented-recordings-on-flaky-connections) for details. On Windows, which records with yt-dlp, update yt-dlp (`Chaturdown_Venv\Scripts\pip install --upgrade yt-dlp`) and check [yt-dlp#18231](https://github.com/yt-dlp/yt-dlp/issues/18231) for a fix.

**TUI shows blank squares instead of emoji** — Run `sudo apt install fonts-noto-color-emoji && fc-cache -fv`, then restart your terminal.

**`ffmpeg not found` or no audio in recordings** — ffmpeg must be a system package, not a pip install. Run setup again (`./setup.sh` or `setup_windows.bat`) — it offers to install ffmpeg for you — or install it with your OS's package manager (see [Installation](https://github.com/reveler-hub/Chaturdown#installation)). Verify with `ffmpeg -version`. On Windows, if ffmpeg was only just installed, close and reopen any terminal windows first.

**Windows setup fails with `Could not find a version that satisfies the requirement windows-curses`** — Your Python is a version `windows-curses` (which draws Chaturdown's screen on Windows) doesn't support yet: newer than 3.14, an ARM64 build, or a "free-threaded" build. Get the latest `setup_windows.bat` and run it again — it detects this, leaves your Python alone, offers to install uv (which brings its own supported Python), and offers to recreate the `Chaturdown_Venv` folder the failed run left behind. Or install Python 3.14 or older yourself, delete `Chaturdown_Venv`, and run setup again.

**Downloads stall immediately** — First check the 403 entry above. If you're on Windows or have switched back to the yt-dlp engine (`USE_NATIVE_FETCHER = False`), yt-dlp may be outdated. On Linux/macOS, activate the venv (`source Chaturdown_Venv/bin/activate`) and run `pip install --upgrade yt-dlp`; on Windows, run `Chaturdown_Venv\Scripts\pip install --upgrade yt-dlp`. Or set `YTDLP_UPDATE_INTERVAL` in the config to have Chaturdown handle this automatically.

---

See also: [Advanced Mode](Advanced-Mode) · [Proxy](Proxy) · [back to README](https://github.com/reveler-hub/Chaturdown#readme)
