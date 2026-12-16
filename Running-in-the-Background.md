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

---

See also: [Troubleshooting](Troubleshooting) · [back to README](https://github.com/reveler-hub/Chaturdown#readme)
