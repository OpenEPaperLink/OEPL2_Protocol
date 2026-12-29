# Glossary

| word | meaning |
|---|---|
| **tag** | a battery-powered e-paper display with a radio, for example an electronic shelf label |
| **AP**, access point | a small radio device (ESP32-C6 or H2) between the coordinator and the tags; it answers the tags itself |
| **coordinator** | the service that holds the keys, talks to the APs, converts pictures, and serves the web UI and API |
| **pairing** | giving a tag its own key, by typing the code it shows into the coordinator |
| **check-in** | a tag waking up and telling its AP it is there (and what changed); the AP answers with a command or "nothing new" |
| **interval** | how often a tag checks in (30 s by default, at most 30 minutes) |
| **quiet hours** | a time window in which tags check in less often |
| **identify packet** | a tag's description of itself: screen size, colours, image formats, features, firmware type |
| **feature bits** | what a tag says it can do; the coordinator offers only what a tag advertises |
| **block**, **part** | images travel in blocks of 1–4 KB, each sent as a burst of parts of up to 88 bytes |
| **refresh mode** | one way of redrawing an e-paper display (full, quick, clearing, …) |
| **ghosting**, **burn-in** | traces of earlier pictures on e-paper; a full refresh clears ghosting, too many quick refreshes in a row can cause it |
| **OTA** | over the air: firmware updates sent by radio |
| **OTA type** | `oepl2-<chip>-<build>`: which firmware a tag runs, so the right update can be found |
| **Ka, Kt, Kp** | the keys: per (tag, AP), per tag, and for pairing; see [spec/02](../spec/02-security.md) |
| **OEPL1** | the original OpenEPaperLink protocol and firmware |
| **bridge** | the part of OEPL2 that talks to OEPL1 tags, so they can be moved to OEPL2 |
| **debug bundle** | a zip with versions, tag details, activity and log, without keys, for bug reports |
| **expert mode** | a browser setting of the web UI that shows diagnostic commands and raw data |
