# The coordinator

The coordinator is a Python web service: it holds the tag keys, talks to the APs, converts pictures, and serves the web
UI and the API on port 8470. Its code and developer documentation:
[OEPL2_Coordinator](https://github.com/OpenEPaperLink/OEPL2_Coordinator).

## Installing (Linux)

You need Python 3 (tested with 3.12) and git.

```sh
git clone https://github.com/OpenEPaperLink/OEPL2_Coordinator.git
cd OEPL2_Coordinator
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python coordinator/web.py
```

Then open `http://<computer>:8470`. The first visit offers **Create the first account**.

- **USB access:** the user running the coordinator needs access to the APs' USB serial ports (on most distributions:
  member of the `dialout` group; log out and in again after adding yourself).
- **Options:** `--port 8470`, `--host 0.0.0.0`, `--data DIR` (where keys and pictures are kept; default `data/`).

## Running it as a service

A systemd unit, for example `/etc/systemd/system/oepl2.service` (adjust the user and path):

```ini
[Unit]
Description=OEPL2 coordinator
After=network.target

[Service]
User=oepl2
WorkingDirectory=/opt/OEPL2_Coordinator
ExecStart=/opt/OEPL2_Coordinator/.venv/bin/python coordinator/web.py
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

`sudo systemctl enable --now oepl2`; the log: `journalctl -u oepl2 -f`.

## Accounts and API keys

- **Users** and **API keys** are under *Settings*. An API key acts as the user who made it; send it as
  `Authorization: Bearer <key>`. It is shown only once.
- **Recovery** from the command line (works while the server runs):

  ```sh
  .venv/bin/python coordinator/users.py add NAME       # asks for a password
  .venv/bin/python coordinator/users.py passwd NAME
  .venv/bin/python coordinator/users.py addkey NAME --label homeassistant
  .venv/bin/python coordinator/users.py list
  ```

## The data folder

Everything the coordinator knows is in its data folder (`data/` by default):

| file | content |
|---|---|
| `state.json` | the tags, **with their keys**, queues, settings |
| `aps.json` | the APs, **with their link keys** |
| `users.json` | users (password hashes), sessions, API key hashes |
| `images/` | the pictures sent to tags, and their previews |
| `firmware/` | firmware files downloaded or uploaded |

- **Back it up.** Without `state.json` the coordinator can't talk to your tags any more. A paired tag keeps its key
  through reboots and firmware updates, so each tag then needs its key erased (on a ZBS243 tag: with a programmer,
  erasing its infopage) before it can be paired again.
- **Keep it private.** It holds every key of your network. Never attach it to a bug report: use the
  [debug bundle](troubleshooting.md#the-debug-bundle), which leaves the keys out.

## Firmware

*Settings → Firmware sources* lists where the coordinator looks for AP and tag firmware: GitHub repositories (their
releases), manifest `.json` URLs or `.bin` URLs, https only. A new installation starts with the official repositories.

- **Checking:** *Check now*, and once a day unless you switch that off. Tag firmware is downloaded only for the boards
  in your network.
- **Nothing installs by itself.** A tag with newer firmware available shows **Update to …** on its page; an AP shows it
  under *Access points → Firmware…*. A release can need newer APs or a newer coordinator first: then the button says so.
- **Your own builds:** upload them in *Settings → Tag firmware library*, or send a file straight to one tag with
  *Firmware update…*.
- **Tags that bring their own source:** a tag can tell the coordinator where its maker publishes firmware. Those
  addresses are listed under the sources, and are used only after you allow the domain, and only for that tag's own
  board.

## Expert mode

The web UI hides diagnostic tag commands (identify, scan, reboot, redraw, change MAC, RF wake), the battery type and
raw data unless you
tick *expert* on a tag's page or in *Settings*. It is a setting of your browser, not of the account; the API offers
everything either way.

## Updating

```sh
cd OEPL2_Coordinator
git pull
.venv/bin/pip install -r requirements.txt
sudo systemctl restart oepl2
```

A restart takes a few seconds. Tags notice nothing: the APs keep answering from what they have, and get everything
again when the coordinator is back. (While the coordinator is down for longer than 30 s, the APs go quiet and the tags
start looking for another AP; they come back by themselves.)

## Reaching it from elsewhere

The web UI uses plain HTTP and is meant for your own network. To reach it from outside, put a reverse proxy with TLS
(for example Caddy or nginx) in front of it, or use a VPN.
