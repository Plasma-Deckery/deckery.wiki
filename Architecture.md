# Architecture

```
/dev/input/event* (evdev)
       │
       └─ makima-deckery ──────────────────► virtual keyboard/mouse device
               │                            │                    │
               │                            ├─► KDE / apps       │
               │                            │                    │
               │                            └─► virtual trackpad MT devices
               │                                 (Deckery Left/Right Trackpad)
               │                                        │
               │                                        └─► libinput / gesture tools
               │
               ├─ /tmp/makima-state.json
               └─ /tmp/makima-control.sock (IPC)
                       │
                       └─ deckery-hud
```

## Components

**makima-deckery** reads raw evdev events from `/dev/input/event*`, applies the button config, and emits keyboard/mouse events via uinput. On every input event it writes a fully-resolved state snapshot to `/tmp/makima-state.json` for the HUD to consume.

**deckery-hud** watches `/tmp/makima-state.json` and renders a live overlay showing the current button map. It communicates back to makima via the Unix socket at `/tmp/makima-control.sock` (commands: `pause`, `resume`, `analog-state-export on/off`).

**deckery-tray** is a system tray applet that monitors service health and provides quick access to pause/resume, restart, and config — without needing a terminal.

When `LPAD/RPAD = "trackpad"` is set in the makima config, makima additionally exposes the trackpads as standard uinput MT devices (`Deckery Left Trackpad`, `Deckery Right Trackpad`, and a combined `Deckery Trackpad`), making them available to libinput and gesture tools.
