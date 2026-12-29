# 1. Overview

OEPL2 is a network for electronic shelf labels and other e-paper tags. A tag is paired once, with a code shown on its
own screen, and from then on every frame between it and the network is authenticated, and image data can be encrypted.

## The three parts

```
 tags  --IEEE 802.15.4, ch 15/20/25/26-->  access points (APs)  --USB / UART / TCP, PSK-sealed-->  coordinator
```

- **Tags** run on a battery for years. They wake at an interval, check in, and sleep. They describe themselves
  (screen size, colours, image formats, features), so the network needs no table of tag types.
- **Access points** are small radio devices, for example an ESP32-C6 or ESP32-H2, connected to the coordinator.
  Several APs work together for range; each has its own channel.
- **The coordinator** is the only holder of pairing secrets and tag keys. It converts pictures for each tag, keeps the
  command queues, and offers a web UI and an API.

## The AP answers the tags itself

A tag's radio costs most of its battery, so a tag listens only a few milliseconds per check-in. A round trip to the
coordinator can take much longer (USB scheduling, a network in between, a busy host), so **everything a tag waits for
is answered by the AP itself**, from keys and state the coordinator pushed to it in advance:
- check-in replies (with the next command, or an authenticated "nothing new");
- discovery answers;
- image bursts, from a chunk cache the coordinator fills;
- answers to joining tags, from frames the coordinator prepared.

The coordinator link's latency therefore never reaches a tag. A check-in is answered in about 3 ms.

## Several APs

- **Each AP gets its own channel**, assigned by the coordinator. A tag talks to one AP at a time and picks it by
  scanning ([4. Tag behaviour](04-tag-behaviour.md)).
- **Each AP gets its own key per tag** (Ka), derived from the tag key, and never sees the tag key itself. One
  compromised AP can't speak for the others ([2. Security](02-security.md)).
- **The coordinator gives every AP every paired tag's key and pending command**, so a tag can move to another AP at
  any time. Image data goes only to the AP the tag uses; another AP asks for it when the tag shows up there.

## Coordinator duties

- **Key distribution:** every AP gets every paired tag's Ka (TAG_SET) and its pending command (CMD_SET). An AP with a
  small table gets keys on demand ([12. Coordinator <-> AP link](12-ap-link.md)).
- **Following tags:** the coordinator follows each tag's AP from its check-ins and identify packets, and shows the
  signal both ways.
- **Failure detection:** an AP that answers DISCOVER without knowing a tag, or refuses a frame for lack of a key, is
  given the key at once.
- **Quiet hours:** in a time window (by default 23:00–07:00) every tag gets max(its own interval, the quiet interval,
  by default 30 minutes). Intervals are capped at 30 minutes, by the coordinator and by the tag. Images and commands
  queued during the window wait for the tag's next check-in.

## Versions

- **Protocol version 2** is the generation: JOIN_REQ carries `proto = 2`.
- **Revision 3** added several APs with their own channels. Everything since then has been extensions that need no
  version change (new TLVs, feature bits, commands).
- Version 1, where the AP was a plain radio pipe and the host answered every frame, is retired.
