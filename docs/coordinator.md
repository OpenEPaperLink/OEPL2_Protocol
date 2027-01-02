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
- **Options:** `--port 8470`, `--host 0.0.0.0`, `--data DIR` (where keys and pictures are kept; default `data/`),
  `--public-url http://192.168.1.10:8470` (how other devices reach it, only needed behind NAT or a port mapping). Each
  can also be set in the environment: `OEPL2_PORT`, `OEPL2_HOST`, `OEPL2_DATA`, `OEPL2_PUBLIC_URL`.

## Installing on Windows

For Windows 10 and 11 (64-bit) there is an installer: `OEPL2-Coordinator-Setup-<version>.exe` on the coordinator's
[releases page](https://github.com/OpenEPaperLink/OEPL2_Coordinator/releases). It brings its own Python, so nothing
else is needed.

1. Download the installer and run it. It isn't signed yet, so Windows shows *Windows protected your PC*: click *More
   info*, then *Run anyway*. It asks for administrator rights (it installs a service).
2. Leave *Let other computers on the network open the web UI* ticked if you want to use the coordinator from your
   phone or another computer (it adds a Windows Firewall rule for port 8470).
3. At the end it opens `http://localhost:8470`: create the first account. Later: Start menu, *OEPL2 Coordinator*.

What to know:

- **It runs as a Windows service**, "OEPL2 Coordinator": it starts with Windows, also when nobody is logged in, and
  starts again if it stops. *Services* (services.msc) can stop or restart it.
- **Your data** (tag keys, users, pictures, firmware) is in `C:\ProgramData\OEPL2 Coordinator\data`, readable only by
  administrators (Windows asks for permission the first time you open it; the Start menu has a shortcut). Back it up:
  without it every tag has to be paired again. The logs are in `C:\ProgramData\OEPL2 Coordinator\logs`.
- **Updating:** run the installer of the new version. It stops the service, replaces the program and starts it again;
  your data stays.
- **Uninstalling** (Settings, Apps) asks whether to delete the data too; the default is to keep it.
- **Access points on USB** show up as COM ports; Windows 10 and 11 need no driver for the ESP32-C6 and -H2. The
  coordinator knows them by their serial number, so the USB port doesn't matter.
- **Another port:** edit `OEPL2_PORT` in `C:\Program Files\OEPL2 Coordinator\oepl2-service.xml` (as administrator),
  then restart the service. An update replaces this file, so note your change.

## Installing with Docker

The coordinator also comes as a container image, `ghcr.io/openepaperlink/oepl2-coordinator`, for 64-bit PCs and
64-bit Raspberry Pis (4 and 5, with a 64-bit OS). You need Docker with its Compose plugin
([docs.docker.com](https://docs.docker.com/engine/install/)).

1. Make a folder, for example `oepl2`, and put the project's
   [docker-compose.yml](https://github.com/OpenEPaperLink/OEPL2_Coordinator/blob/main/docker-compose.yml) in it.
2. Set your time zone in it (`TZ`, for example `Europe/Amsterdam`): quiet hours follow it.
3. Start it, in that folder: `docker compose up -d`
4. Open `http://<computer>:8470` and create the first account.

What to know:

- **Your data** (tag keys, users, pictures, firmware) is in the Docker volume `oepl2-data`. Without it the tags have
  to be paired again, so back it up. One way: `docker compose stop`, then
  `docker run --rm -v oepl2-data:/data -v "$PWD":/backup busybox tar czf /backup/oepl2-data.tgz -C /data .`, then
  `docker compose start`.
- **Access points over the network** (an OEPL1 access point moved to OEPL2, a Zigbee gateway with the OEPL2 AP
  firmware) work as they are.
- **Access points on USB** work on a Linux computer only (Docker Desktop on Windows and macOS can't pass USB devices
  through). Uncomment the USB lines in `docker-compose.yml`: they give the container `/dev` and the right to open USB
  serial devices. That way an AP keeps working when it comes back as a new device after a firmware update. The
  coordinator knows its APs by their serial number, so the port they are in doesn't matter.
- **Host networking** (the default in the file) gives the coordinator your computer's own address. Without it, map
  the port and set `OEPL2_PUBLIC_URL` to the address the rest of the network uses for this computer (the file
  shows how): an OEPL1 access point that you move to OEPL2 downloads its firmware from there.
- **Updating:** `docker compose pull`, then `docker compose up -d`. Your data stays in the volume.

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
