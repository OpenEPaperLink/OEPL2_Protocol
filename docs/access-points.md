# Access points

An access point (AP) is the radio between the coordinator and the tags. It answers the tags itself, from keys and data
the coordinator gives it in advance. Firmware and developer documentation:
[OEPL2_AP_Firmware](https://github.com/OpenEPaperLink/OEPL2_AP_Firmware).

## Hardware

- **ESP32-C6** or **ESP32-H2** development boards with a native USB port (the "USB" connector, not only a USB-UART
  chip). The C6 has more memory (it caches more image data and holds more tag keys); both work well.
- **Experimental:** Silicon Labs EFR32MG24 (Seeed XIAO MG24) and EFR32MG21 (Sonoff ZB-GW03). The ZB-GW03 suits small
  networks only (about 16 tags, a slow link); see the [AP firmware's EFR32 page](https://github.com/OpenEPaperLink/OEPL2_AP_Firmware/blob/main/platforms/efr32/README.md#experimental).
- An AP is connected to the coordinator by USB. A UART, or TCP through a separate TCP-to-UART bridge, is possible too.

## Adding an AP

*Access points → Add access point*, then one of:
- **USB (set up):** a board that already runs OEPL2 AP firmware. It gets a new link key and a free channel.
- **Flash a device:** a blank board, or one with other firmware. The coordinator writes the OEPL2 AP firmware to it
  (from the firmware library: local builds, release sources or an upload), then sets it up as an AP. Flashing erases
  the board.
- **By path:** an AP behind a UART or a TCP bridge (`/dev/ttyUSB0`, `socket://192.168.1.20:4732`). Either with the link
  key it got when it was set up on USB, or, for an AP without a key, by **setting it up over the network** (below).

### Setting up an AP over the network

An AP that has no link key yet can get one over its UART or TCP connection: leave the link key empty in *By path*.
The coordinator asks the AP for its address and offers *Set up over the network*.

- **Check the address** it shows against the AP's label, so you set up your own AP.
- **Do it right after switching the AP on:** an AP accepts this only in the first 10 minutes after power-on, and only
  while it has no key. Too late? Switch it off and on again.
- **What is safe and what isn't:** the coordinator and the AP agree on the key by a key exchange, so someone who only
  listens on the network learns nothing. Someone who can intercept the connection during the setup, or who sets the
  AP up before you do, could take the AP over, and with it the keys of the tags it serves. Do it on a network you
  trust. Where the AP has USB, setting it up over USB is safer.
- **Afterwards** the AP keeps its key; it can't be set up over the network again until its coordinator releases it
  (below), it is reflashed, or it gets a new key over USB.

### Moving an AP to another coordinator

An AP works for the coordinator that holds its link key. To move it: on the old coordinator, *Remove* it and tick
**Release it, so another coordinator can claim it**. The AP erases its key and restarts. Then, within 10 minutes, add
it on the new coordinator *By path*, without a link key, and set it up over the network (above).

- Releasing needs AP firmware 0312 or later, and the AP must be connected.
- Missed the 10 minutes? Switch the AP off and on (an OEPL1 AP moved to OEPL2: *Restart the radio* on its own web
  page), and add it again.
- Without releasing, *Remove* only makes the coordinator forget the AP: the AP keeps its key, and no other
  coordinator can use it.
- Its tags stay paired with the old coordinator: they move to its other APs.

This needs AP firmware that supports it: ESP32 APs from the release after 030C. The EFR32 APs (experimental) have it
too.

## Channels and several APs

- **Every AP gets its own channel** (15, 20, 25 or 26), picked automatically: 20 first, then the channel farthest from
  the ones in use.
- **Tags choose their AP** by scanning all channels and taking the best signal both ways. They move to another AP when
  theirs stops answering (in about a minute and a half at a 30 s interval), and check for a better one once a day.
- **Placement:** spread APs over the area. A tag shows its signal on its page; *Scan for best AP* (expert mode) makes it
  look again now.
- **Wi-Fi:** channel 26 overlaps Wi-Fi channel 13, and 25 overlaps 12–13. If a tag on such a channel has trouble, move
  your Wi-Fi off channels 12–13, or give the AP another channel.

## Choosing a quiet channel

Other 2.4 GHz equipment shares the air with your APs: Wi-Fi, Bluetooth, Zigbee and Thread devices (smart home
gateways, border routers), even a microwave oven. A busy channel costs your tags retries and battery.

- **A new AP measures by itself:** at its first connection it listens on every channel for a few seconds, then on
  the four usable ones three more times a minute apart, and takes the quietest one that no other AP of yours uses.
- **Over time, not one snapshot:** traffic comes and goes over minutes, so the advice uses all measurements of the
  last day and counts the busier moments. A channel that is busy nearly all the time without 802.15.4 frames (a
  constant signal near that AP) is marked *always busy* and never recommended. When channels are about equally quiet,
  the AP keeps the one it has: a move costs its tags a search.
- **Channels…** on an AP's card measures again on request, and shows a bar per channel: how much of the time the
  channel was busy, split into *Zigbee-like* and *Thread-like* 802.15.4 traffic, *other OEPL2 networks* nearby, and
  *something else* (busy without 802.15.4 frames: Wi-Fi, Bluetooth and the like). The kinds of traffic are a guess from
  what the AP hears; the table under the graph has the numbers. With tags, the AP keeps serving them while it
  measures, so it takes a few minutes.
- **Only 15, 20, 25 and 26 can be used** for OEPL2; the other channels are shown for context. If another channel is
  clearly quieter, the dialog offers to move the AP there. Its tags find it again by themselves within a minute or
  two. Nothing moves an AP with tags without you; a channel you set stays.
- This needs AP firmware 030D or later (ESP32-C6/H2, and the experimental EFR32).

## On the AP's page

- **Radio:** switch an AP's radio off (it stops transmitting at once) and on.
- **Pause link:** the coordinator closes its connection to the AP and doesn't try again until you resume it, while
  the AP keeps its key and settings. Use it when another program needs the AP's port, such as a bootloader recovery
  through a network bridge: the coordinator's reconnect attempts would otherwise land in the middle of it. Its tags
  move to another AP meanwhile.
- **TX power:** the transmit power, in dBm.
- **Statistics:** tag keys, image cache, free memory, and counters such as dropped link frames (`link_bad`, which should
  stay 0).
- **Firmware…:** update the AP over its link, from the firmware library. It takes about 5 s, the new firmware boots on
  trial, and if it doesn't reach the coordinator within 120 s the AP goes back to its previous firmware by itself.

## Firmware sources

*Settings → Firmware sources*: where the coordinator looks for AP firmware, one per line (https): a GitHub repository
(its releases), a manifest `.json`, or a `.bin` URL. *Check now* fetches new files into the firmware library. The
official releases are at [OEPL2_AP_Firmware/releases](https://github.com/OpenEPaperLink/OEPL2_AP_Firmware/releases).
