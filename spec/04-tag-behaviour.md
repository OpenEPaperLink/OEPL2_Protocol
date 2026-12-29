# 4. Tag behaviour

What a tag does, from power-on to checking in. Timings are those of the reference firmwares; a tag may differ where
its hardware asks for it, as long as it keeps the network's rules (one AP at a time, rising counters, the burn-in and
battery rules).

## 1. Unpaired

1. **Show the pairing code** ([2. Security](02-security.md)) and the tag's MAC on its screen.
2. **Send JOIN_REQ** round-robin on the four channels and listen 30 ms after each.
   - Every AP that hears it answers JOIN_WAIT after 0–8 ms of jitter, or with the JOIN_ACCEPT the coordinator
     prepared for it. The tag locks onto that channel and polls every 3 s.
   - The coordinator prepares a JOIN_ACCEPT when the user enters the code. It is sealed under Kp, so only the tag
     with that code opens it.
3. **Wrong code:** a JOIN_ACCEPT that fails verification under Kp increments `rejects`, which the tag sends in every
   following JOIN_REQ. When the coordinator sees it go up after a code was entered, it withdraws the accept and asks
   for the code again.
4. **Paired:** the tag stores Kt, the network id, its channel and interval in non-volatile memory, and continues with a
   scan and its first CHECKIN (flag `paired`), without a reboot in between where it can avoid one.
   - **The screen comes after the check-in:** the tag SHOULD NOT refresh its display before that first check-in has
     been answered: a refresh takes seconds, and the coordinator (and the user waiting at it) only learns of the
     pairing from the check-in. Until then the pairing code stays on the screen.
   - After the answer it shows that it is paired, unless an image arrived with that answer: then the image replaces
     the code, and the "paired" screen is skipped. (The coordinator refuses images until it has that check-in, so an
     image only comes with it when the tag missed an earlier answer.)
   - If the first answer is REBOOT or SET_MAC, the tag shows that it is paired before it restarts or after it, as long
     as the used code doesn't stay on the screen.
   - A paired tag that boots with nothing to show (a power cut came before "paired" was drawn, or a firmware update
     left its progress screen) shows that it is paired after its first answered check-in as well.
   - **Back from power-save** (a restart is the way out): the "sleeping" screen must not stay once the tag is online
     again. After its first answered check-in it shows its stored image again, or "paired" when it has none.
   - **Icons over the image** (no signal, low battery) must not outlive a restart either: after the first answered
     check-in the tag redraws its image when it can't be sure the icons on screen are still right. Unless that answer
     is a REDRAW with icons: that one is drawn as asked, and nothing redraws over it.

Re-pairing gives a new Kt, and the tag's counter restarts low; the coordinator deletes the old key at the APs first.

## 2. Scan

1. **Send DISCOVER** on each of the four channels and listen 60 ms each, then power the radio down.
2. **Verify each AP_HERE** with Ka for that AP (an AP without the tag's key can't answer).
3. **Choose** the AP with the best round trip: the weaker of the tag's and the AP's reading.
4. **Use the channel the AP announces**, not the one it was heard on: close by, an AP on a neighbouring channel bleeds
   over into the scan.
5. **Send the identify packet** when the chosen AP is new ([7. Identify](07-identify.md)).

**When:** at boot, after 3 failed check-in rounds, every 24 hours (counted in check-in intervals), and on the SCAN
command. **Hysteresis:** a periodic or commanded scan only switches when another AP is at least 3 dB better. The chosen
AP's channel is stored for the next boot.

## 3. Check in

1. Seal the CHECKIN with the radio still off ([5. CHECKIN](05-checkin.md)).
2. Radio on, CCA, send.
3. Wait up to 40 ms for the REPLY or ACK.
4. Radio off as soon as it is in, then verify (and decrypt) it, and carry out the command it holds.
5. Sleep for the interval from the REPLY (an ACK means "unchanged").

- **After a command** (except IMAGE) the tag checks in again after 5 s, so a queue of commands drains quickly. After
  an IMAGE it checks in as soon as the picture is on screen.
- **After a wake that is not its timer** (RF wake, a button, an NFC field) it checks in 5 s later, so queued work is
  picked up.
  - **Debounced:** a button counts once it has been steady for a few tens of ms, and a bouncing contact or a phone held
    to the NFC area gives one wake, not a series. Wakes during those 5 s don't add check-ins: one check-in per burst,
    reporting the first reason (and button).
- **Intervals** are capped at 30 minutes.

## 4. Fail-over

- **3 attempts per check-in round.** 3 failed rounds lead to a scan.
- **After a missed round the next comes at most 30 s later**, whatever the interval; the configured interval applies
  again as soon as an AP answers. (Without this rule, a tag set to 30 minutes would take 1.5 h to start scanning.)
- Measured with the tag's AP switched off: 77 s to the other AP at a 30 s interval.

## 5. Lost network and power-save

| situation | tag behaviour |
|---|---|
| paired, no successful check-in for more than 30 minutes | redraw the last image with a no-signal icon; the first successful check-in redraws it without |
| paired, no AP for a week; or unpaired for 24 h | **power-save**: the radio stays off |

- **Searching before power-save:** after 3 failed rounds a scan, then a scan every 1 min (5 times), every 5 min
  (5 times), then every 10 min.
- **Power-save:** once a week the tag shows that it is sleeping and how to wake it (a reboot, by removing power).
  The text moves at every refresh, against burn-in. Only a reboot ends it.

## 6. Battery

- **Measure** at boot (so also right after joining) and then every 4 hours, and on the MEASURE command.
- **Report** in CHECKIN TLV 10, and flag `08` while the battery is low.
- **Low-battery guard:** below a firmware-specific limit, the tag stops using its radio and stops writing to flash, and
  measures again later. This stops the reboot loop a dying battery would otherwise cause. A tag that goes quiet in
  use SHOULD first send one last check-in that says why (CHECKIN TLV 08 state 2).
- **Firmware updates** are refused on a low battery ([10. Firmware update](10-firmware-update.md)).

The limits of the reference firmwares are in [../docs/features.md](../docs/features.md).
