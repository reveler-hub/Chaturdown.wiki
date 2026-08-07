# Running in the Background

## tmux (recommended)

Usually preinstalled on Linux, or available via your package manager. On macOS it isn't bundled — install it first with `brew install tmux`.

```bash
# Start a new named session
tmux new-session -s chaturdown

# Run the script inside it
./Chaturdown.py

# Detach and leave it running (Ctrl+B, then D)

# Reattach later
tmux attach -t chaturdown
```

## screen

```bash
screen -S chaturdown
./Chaturdown.py

# Detach (Ctrl+A, then D)

# Reattach
screen -r chaturdown
```

## Windows

There's no native tmux/screen equivalent on Windows. Just launch Chaturdown normally (double-click `Chaturdown.py`, or run `Chaturdown_Venv\Scripts\python.exe Chaturdown.py`) and **minimize the console window** instead of closing it — it keeps running in the background while you're logged in.

Note this isn't a true detach: closing that window, logging off, or rebooting stops it, unlike tmux/screen. If you specifically want real detach/reattach, run Chaturdown inside **WSL** (Windows Subsystem for Linux) instead and follow the tmux/screen instructions above — WSL is a real Linux environment, so both work normally there.

---

See also: [Troubleshooting](Troubleshooting) · [back to README](https://github.com/reveler-hub/Chaturdown#readme)
