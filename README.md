# 📡 pihole-times

![Pi-hole](https://img.shields.io/badge/Pi--hole-v6-96060C?logo=pi-hole&logoColor=white)
![Shell](https://img.shields.io/badge/shell-bash-4EAA25?logo=gnubash&logoColor=white)
![Read only](https://img.shields.io/badge/Pi--hole-read--only-2ea44f)

⚡ Live tail of Pi-hole v6 queries, **one line per query**, with the **reply time in ms**. It reads the Pi-hole API (`/api/queries`) and never changes anything on the Pi-hole.

![pihole-times screenshot](docs/screenshot.png)

*📷 Demo data (generic names), not real traffic.*

## 🚀 Usage

```bash
pihole-times [host]
```

- 🏠 Default host: `10.0.1.3` (edit the `H=` line, or pass the host as an argument)
- ⏹️ Press `Ctrl+C` to stop
- 📐 Columns adapt to the terminal width (client, upstream, full status, reply type) and re-adjust on resize

## 🎨 Colors

| Item | Color | Meaning |
|---|---|---|
| 🟢 `FWD` | green | forwarded to an upstream |
| 🔵 `CACHE` / `STALE` | cyan | answered from cache |
| 🔴 `BLOCK` | red | blocked by a list or regex |
| ⚪ reply time ≤ 30 ms | light grey | fast |
| 🟡 reply time > 30 ms | yellow | slowish |
| 🔴 reply time > 100 ms | red | slow |

## 📦 Requirements

`bash`, `curl`, `jq`, `awk` and a Pi-hole v6 whose API is reachable without authentication from your network.
