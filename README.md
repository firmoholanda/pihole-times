# 📡 pihole-times

![Pi-hole](https://img.shields.io/badge/Pi--hole-v6-96060C?logo=pi-hole&logoColor=white)
![Shell](https://img.shields.io/badge/shell-bash-4EAA25?logo=gnubash&logoColor=white)
![Read only](https://img.shields.io/badge/Pi--hole-read--only-2ea44f)

⚡ Live tail of Pi-hole v6 queries, **one line per query**, with the **reply time in ms**. It reads the Pi-hole API (`/api/queries`) and never changes anything on the Pi-hole.

![pihole-times screenshot](docs/screenshot.png)

*📷 Demo data (generic names), not real traffic.*

## 🛠️ Install

```bash
# 1. Get the script
git clone https://github.com/firmoholanda/pihole-times.git ~/tools/pihole-times
chmod +x ~/tools/pihole-times/pihole-times

# 2. Add it to your PATH
#    Linux (bash):          ~/.bashrc
#    macOS (zsh, default):  ~/.zshrc
echo 'export PATH="$HOME/tools/pihole-times:$PATH"' >> ~/.zshrc   # use ~/.bashrc on Linux
source ~/.zshrc                                                    # use ~/.bashrc on Linux
```

Prefer an alias? Use this instead of the `PATH` line:

```bash
echo "alias pihole-times='$HOME/tools/pihole-times/pihole-times'" >> ~/.zshrc   # or ~/.bashrc
```

## ▶️ Start

```bash
pihole-times              # uses the default host
pihole-times 192.168.1.2  # or pass your Pi-hole address
```

Press `Ctrl+C` to stop.

## 🚀 Usage

```bash
pihole-times [host]
```

- 🏠 Default host: `10.0.1.3` (edit the `H=` line, or pass the host as an argument)
- ⏹️ Press `Ctrl+C` to stop
- 📌 A fixed header stays on top (host, Pi-hole version, blocking state, totals, % blocked, % cache, average reply time, upstreams, clients, gravity size) and refreshes every ~5 s
- 📐 Columns adapt to the terminal width (client, upstream, full status, reply type) and re-adjust on resize

## 🎨 Colors

| Item | Color | Meaning |
|---|---|---|
| 🟢 `FWD` | green | forwarded to an upstream |
| 🔵 `CACHE` / `STALE` | cyan | answered from cache |
| 🔴 `BLOCK` | red | blocked by a list or regex |
| 🟣 `CLIENT` | magenta | who asked |
| ⚪ reply time ≤ 30 ms | light grey | fast |
| 🟡 reply time > 30 ms | yellow | slowish |
| 🔴 reply time > 100 ms | red | slow |

## 📦 Requirements

`bash`, `curl`, `jq`, `awk` and a Pi-hole v6 whose API is reachable without authentication from your network.

```bash
brew install jq           # macOS (curl and awk are already there)
sudo apt install curl jq  # Debian / Ubuntu
```
