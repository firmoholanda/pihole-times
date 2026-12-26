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
- 📌 A fixed header stays on top (host, Pi-hole version, totals, % blocked, % cache, average reply time, upstreams) and refreshes every ~5 s
- 🔢 The upstreams line is sorted by usage (most used first) and kept to one line, ending with `…` when there are more
- ⏱️ `avg` is the average reply time of **all** queries since the oldest log entry (the `log age`), computed once a minute by the optional [`times-avg`](#-average-since-log-age-optional) job; without it, it falls back to the last 100 queries
- 🧾 One line per query (long domains end with `…`), up to 50 lines, filling the terminal height
- 📐 Columns adapt to the terminal width (client, upstream, full status, reply type) and re-adjust on resize

## 🎨 Themes

Three color themes, in the terminal and on the web page:

| Theme | Look | Use |
|---|---|---|
| 🌫️ `calm` (default) | soft greys, color only for highlights | easy on the eyes all day |
| ✈️ `cockpit` | glass-cockpit palette on black | green = normal, cyan = reference, amber = caution, red = alert, magenta = client |
| 🖥️ `classic` | the original colors | |

```bash
PIHOLE_TIMES_THEME=cockpit pihole-times     # or classic
# web: http://<pihole-address>/times/?theme=cockpit   (or ?theme=classic)
```

Highlights in every theme: reply time `> 30 ms` (amber/yellow), `> 100 ms` (red), blocked queries, and `blocking disabled` (red). A reply of zero (and empty fields) is shown as a centered `-`.

## 🌐 Web version

The same live view in your browser, served by the Pi-hole itself and available only on your local network.

| Desktop | Mobile |
|---|---|
| ![web desktop](docs/web-desktop.png) | <img src="docs/web-mobile.png" width="260" alt="web mobile"> |

*📷 Demo data (generic names), not real traffic.*

Features: the same header and themes, 50 lines (one per query, the page scrolls with an invisible scrollbar), centered REPLY and UPSTREAM columns (long domains end with `…`, full name on hover), a compact layout on phones, a `log age` counter (time since the oldest log entry), and polling that stops while the tab is hidden. All text is inserted with `textContent` (no `innerHTML`).

### 📲 Install on the Pi-hole (v6)

```bash
# 1. Copy the page into the Pi-hole web root
sudo mkdir -p /var/www/html/times
sudo cp web/index.html /var/www/html/times/index.html

# 2. Let the Pi-hole web server serve files outside /admin (keep a backup of the config first)
sudo cp /etc/pihole/pihole.toml /etc/pihole/pihole.toml.bak
sudo pihole-FTL --config webserver.serve_all true
```

Then open `http://<pihole-address>/times/`.

- ⚠️ Anyone on your network can open the page and see which devices ask for which domains. Do not expose it to the internet.
- 🔁 It survives reboots (the setting lives in `pihole.toml`). Pi-hole updates only replace `/admin`.
- ↩️ To undo it:

```bash
sudo rm -r /var/www/html/times
sudo pihole-FTL --config webserver.serve_all false
```

### 📈 Average since log age (optional)

`times-avg` is a tiny job that reads the Pi-hole FTL database **read-only** once a minute, averages the reply time of every query since the oldest log entry, and writes `/var/www/html/times/avg.json`. Both `pihole-times` and the web page read that file for the `avg` figure (they fall back to the last 100 / 30 queries without it).

```bash
# on the Pi-hole (needs sqlite3, curl, jq)
sudo cp times-avg/times-avg /usr/local/bin/times-avg && sudo chmod 755 /usr/local/bin/times-avg
sudo cp times-avg/times-avg.service times-avg/times-avg.timer /etc/systemd/system/
sudo systemctl daemon-reload && sudo systemctl enable --now times-avg.timer
```

- ↩️ To undo it: `sudo systemctl disable --now times-avg.timer && sudo rm /usr/local/bin/times-avg /etc/systemd/system/times-avg.* /var/www/html/times/avg.json`

## 📦 Requirements

`bash`, `curl`, `jq`, `awk` (plus `sqlite3` on the Pi-hole only for the optional `times-avg`) and a Pi-hole v6 whose API is reachable without authentication from your network.

```bash
brew install jq           # macOS (curl and awk are already there)
sudo apt install curl jq  # Debian / Ubuntu
```
