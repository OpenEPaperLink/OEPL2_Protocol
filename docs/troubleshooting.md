# Troubleshooting and bug reports

## Common problems

**A new tag doesn't appear when pairing.**
- Is *Pairing enabled* switched on, and is at least one AP connected (*Access points*)?
- Does the tag show "OEPL2 – pair this tag"? An unpaired tag stops searching after 24 hours: remove and reinsert its
  battery.

**A tag is offline.**
- Look at its page: when was it last seen, through which AP, with what signal?
- Is its AP connected, and its radio on? When the coordinator was down for more than 30 s, the APs went quiet and the
  tags started looking elsewhere; they come back by themselves within a few minutes.
- A tag far from every AP shows a no-signal icon after 30 minutes, and goes to sleep after a week without an AP (it then
  shows that it is sleeping). Bring an AP closer, then remove and reinsert its battery.
- "Battery empty, the tag switched itself off": replace the battery.

**A picture doesn't arrive, or arrives slowly.**
- The tag fetches it at its next check-in: up to its interval, or longer during quiet hours.
- A weak signal means retries. A tag on channel 25 or 26 near a Wi-Fi network on channel 12 or 13 can lose frames.
- On the AP's page, `link_bad` should stay 0; if it rises, the link between the coordinator and that AP loses data.

**A firmware update is refused.**
- The file must be for the tag's chip and build (the tag's page shows both). *Other build (force)* overrides the build
  check, deliberately.
- A low battery refuses updates: the tag would be stuck if it lost power halfway.

**OEPL1 tags show "No AP found".** *Show OEPL1 tags* is off: your APs then don't answer them. See
[Moving tags from OEPL1](oepl1-migration.md).

## Reporting a bug

Open an issue in the repository of the part that misbehaves:
- the coordinator or web UI: [OEPL2_Coordinator](https://github.com/OpenEPaperLink/OEPL2_Coordinator/issues);
- an AP: [OEPL2_AP_Firmware](https://github.com/OpenEPaperLink/OEPL2_AP_Firmware/issues);
- a tag: its firmware's repository, for example
  [Tag_FW_ZBS243](https://github.com/OpenEPaperLink/Tag_FW_ZBS243/issues);
- the protocol itself: [OEPL2_Protocol](https://github.com/OpenEPaperLink/OEPL2_Protocol/issues).

The issue forms ask for what helps most. Please include:

1. **Versions:** coordinator (*Settings → About*), AP firmware (*Access points*), tag firmware and build (the tag's
   page).
2. **The debug bundle** (below).
3. **For a tag problem: the tag's serial log** (below), from before the problem until after it.
4. **How the tag is powered:** battery, a flasher, a lab supply. A flasher or serial adapter connected to a tag can
   power it through its pins and hide battery problems.
5. **What happened, what you expected, and whether it happens again.** Steps to make it happen are gold.

### The debug bundle

A zip with what a bug report needs, **with every key left out**:
- for one tag: the **Debug bundle** link next to *Status* on the tag's page;
- for the whole system: **Debug bundle** in *Settings → About*.

It holds the versions of the coordinator and every AP with their counters, the tag's details (identify packet, last
check-in, queue, refresh modes, battery), its recent activity including every check-in, and the coordinator's recent
log lines about it. MACs are kept: they are needed to read the logs.

Never attach the data folder (`state.json` and the others): it holds your network's keys.

### A tag's serial log

Tags print what they do on a debug UART: **115200 baud, 8N1** on the reference ZBS243 firmware (see the tag firmware's
repository for its pins and settings).
- Connect **TX, RX and GND** of a 3.3 V USB-serial adapter (never 5 V) to the tag's debug pads, or use a flasher that
  passes the UART through.
- Log to a file with timestamps, for example `picocom -b 115200 --logfile tag.log /dev/ttyUSB0`, or
  `python3 -m serial.tools.miniterm /dev/ttyUSB0 115200 | ts | tee tag.log` (`ts` is in moreutils).
- Keep it running across the problem, including a reboot of the tag if one happens: the lines before a reboot say why.

### The coordinator's log

`journalctl -u oepl2` when it runs as a service, or the terminal it runs in. The debug bundle has the recent lines
already.
