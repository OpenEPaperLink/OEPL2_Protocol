# Getting started

## What you need

- **A computer for the coordinator**, always on: a Linux machine, a Raspberry Pi, a home server or a VM. It runs a
  small Python web service. (Windows support is planned.)
- **At least one access point (AP):** an ESP32-C6 or ESP32-H2 development board with a native USB port, plugged into
  that computer. More APs give more range; each gets its own channel.
- **Tags** with OEPL2 firmware: see the [feature table](features.md) for the tag firmwares, and their repositories for
  the boards they support. Tags that run OpenEPaperLink (OEPL1) firmware can often be [moved over the
  air](oepl1-migration.md).

## The steps

1. **Install and start the coordinator** ([The coordinator](coordinator.md)), and open its web page:
   `http://<computer>:8470`. The first visit creates the first account.
2. **Add an access point** ([Access points](access-points.md)): plug in the board, then *Access points → Add access
   point*. A blank board is flashed from there too (*Flash a device*).
3. **Pair a tag** ([Pairing a tag](pairing.md)): on the *Tags* page switch on *Pairing enabled*, power up the tag, and
   type the code it shows.
4. **Send a picture** ([Pictures and refresh](images.md)): drop a picture on the tag's card, or click *Test card*.

That's it. The tag checks in at its interval (30 s by default), picks up the picture, and shows it.

## What to read next

- How it works, in short: [spec/01-overview.md](../spec/01-overview.md).
- Something not working: [Troubleshooting](troubleshooting.md).
- Automating it (Home Assistant, scripts): the API in the coordinator's documentation, and an API key under
  *Settings*.
