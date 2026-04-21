# 🐚 TMUX Cheatsheet

> **Prefix Key:** `Ctrl-A` (replaced default `Ctrl-B`)
>
> **Author:** LsM97 (LsM97)
>
> **Config:** `~/.tmux.conf`

---

## ⌨️ Quick Reference

| Action | Binding | Notes |
|--------|---------|-------|
| **Create window** | `Ctrl-A` `c` | Opens in current directory |
| **Previous window** | `Ctrl-A` `p` | Remapped from default |
| **Next window** | `Ctrl-A` `n` | Default |
| **Switch to window** | `Ctrl-A` `<number>` | Windows start at 1 |
| **List windows** | `Ctrl-A` `w` | Default |
| **Split vertical** | `Ctrl-A` `\|` | Side by side |
| **Split horizontal** | `Ctrl-A` `-` | Top / bottom |
| **Switch pane (left)** | `Alt` `←` | No prefix needed! |
| **Switch pane (right)** | `Alt` `→` | No prefix needed! |
| **Switch pane (up)** | `Alt` `↑` | No prefix needed! |
| **Switch pane (down)** | `Alt` `↓` | No prefix needed! |
| **Swap pane with prev** | `Ctrl-A` `{` | |
| **Swap pane with next** | `Ctrl-A` `}` | |
| **Kill pane** | `Ctrl-A` `x` | |
| **Break pane to window** | `Ctrl-A` `!` | |
| **Copy mode** | `Ctrl-A` `[` | Scroll & select text |
| **Toggle selection** | `Space` | Rectangle ↔ wraparound |
| **Cancel copy mode** | `q` / `Esc` | |
| **Paste** | `Ctrl-A` `]` | |
| **Reload config** | `Ctrl-A` `r` | `source-file ~/.tmux.conf` |
| **Detach** | `Ctrl-A` `d` | |
| **Rename session** | `Ctrl-A` `$` | |
| **List sessions** | `Ctrl-A` `s` | |
| **Kill session** | `Ctrl-A` `x` | |
| **Send prefix to app** | `Ctrl-A` `Ctrl-A` | |

---

## 🪟 Window Management

```
Ctrl-A c          →  Create new window (opens in current directory)
Ctrl-A p          →  Previous window (remapped)
Ctrl-A n          →  Next window
Ctrl-A <1-9>      →  Switch to window by number
Ctrl-A w          →  List all windows
Ctrl-A f          →  Find window (search by name)
Ctrl-A ,          →  Rename current window
Ctrl-A &          →  Kill current window
```

### Window Status Format

| Symbol | Meaning |
|--------|---------|
| `#I` | Window index (1-based) |
| `#W` | Window name |
| `#F` | Window flags (e.g., `*` active, `+` monitor, `!` bell) |

---

## 🧩 Pane Management

```
Ctrl-A |          →  Split window vertically (side by side)
Ctrl-A -          →  Split window horizontally (top/bottom)
Ctrl-A {          →  Swap current pane with previous
Ctrl-A }          →  Swap current pane with next
Ctrl-A x          →  Kill current pane (with confirmation)
Ctrl-A !          →  Break pane out into new window
Ctrl-A %          →  (UNBOUND - was vertical split)
Ctrl-A "          →  (UNBOUND - was horizontal split)
```

### Pane Navigation

**No prefix required** — use `Alt` + arrow keys directly:

```
Alt + ←          →  Select pane left
Alt + →          →  Select pane right
Alt + ↑          →  Select pane up
Alt + ↓          →  Select pane down
```

### Pane Borders

- **Inactive pane:** Red border
- **Active pane:** Yellow border

---

## 📋 Copy Mode (Vi Keys)

```
Ctrl-A [          →  Enter copy mode
                   →  Use vi keys: h, j, k, l, w, b, 0, $
                   →  Use / or ? to search
                   →  n / N to cycle search results
Space             →  Start selection
Space             →  Toggle between rectangle & wraparound
Esc / q           →  Exit copy mode
Ctrl-A ]          →  Paste selection
```

---

## 🔧 Settings & Features

| Setting | Value | Effect |
|---------|-------|--------|
| `prefix` | `Ctrl-A` | Remapped from `Ctrl-B` |
| `base-index` | `1` | Windows start at 1 |
| `pane-base-index` | `1` | Panes start at 1 |
| `escape-time` | `1ms` | Faster key response |
| `mouse` | `on` | Click windows, panes, resize |
| `mode-keys` | `vi` | Vi-style copy mode |
| `default-terminal` | `xterm-256color` | 256-color support |
| `focus-events` | `on` | Pass focus events to apps |
| `allow-rename` | `off` | Don't auto-rename windows |

---

## 🎨 Visual Theme

```
┌─────────────────────────────────────────────────┐
│  STATUS BAR (bottom position)                   │
│  ┌────────────┐                                 │
│  │  (red)   │  2026-04-21 23:24               │
│  └────────────┘                                 │
│                                                   │
│  WINDOW TABS:                                     │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐         │
│  │ 1 MyProj │ │ 2 Bash   │ │ 3 Vim    │         │
│  └──────────┘ └──────────┘ └──────────┘         │
│                                                   │
│  Active window:  Black bg, Red fg, Bold           │
│  Inactive:       Red fg, White name, Yellow flags │
│  Pane border:    Red (inactive) / Yellow (active) │
│  Messages:       Yellow, Bold                    │
│  Mode style:     Black bg, Red fg, Bold          │
└─────────────────────────────────────────────────┘
```

---

## ⚡ Pro Tips

1. **Smart splits** — All splits and new windows open in the **current directory**
2. **Alt-arrows** — Switch panes instantly without the prefix key
3. **Mouse support** — Click windows, click panes, drag to resize
4. **Send prefix** — Use `Ctrl-A` `Ctrl-A` to send `Ctrl-A` to your terminal app
5. **Reload config** — `Ctrl-A` `r` to apply changes without restarting
6. **Vi mode** — Copy mode uses vi keys (`h/j/k/l`, `/`, `n`)

---

## 🚫 Unbound Keys

The following default keys have been **unbound** to avoid conflicts:

| Key | Was | Reason |
|-----|-----|--------|
| `Ctrl-A "` | Horizontal split | Replaced with `Ctrl-A -` |
| `Ctrl-A %` | Vertical split | Replaced with `Ctrl-A \|` |
| `Ctrl-A p` | Previous window | Remapped to `p` for prev |

---

> _"A tmux user's life is never dull, nya~!"_ (ﾉ◕ヮ◕)ﾉ*:・ﾟ✧
