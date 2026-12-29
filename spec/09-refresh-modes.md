# 9. Refresh modes

A tag describes how its display can refresh; the coordinator chooses from those descriptions only, never from a chip
or a mode number, so a new tag or mode needs no coordinator change. The presence of identify TLV 0F is the capability;
a tag without it always gets its normal full refresh (mode 0).

## Identify TLV 0F

`flags(1) entryLen(1)`, then entries of `entryLen` bytes (now 9; receivers skip any extra bytes, so entries can grow):

`id(1) caps(2) inks(1) time(2, 0.1 s) maxRow(1) tMin(1, int8 °C) tMax(1, int8 °C)`

- **flags:** bit0 REDRAW takes options too; bit1 several modes in one go (option 01 with more than one id).
- **id:** 0 is always the panel's normal full refresh, and it always clears (caps bit0). Other ids mean nothing to
  the coordinator.
- **caps:**

  | bit | meaning |
  |---|---|
  | 0 | clears ghosting |
  | 1 | flashes visibly |
  | 2 | drives only changed pixels: needs the previous picture (without it the tag runs mode 0) |
  | 3 | can be limited to a rectangle (option 02) |
  | 4 | its colours are weaker than with mode 0 |
  | 5 | pixels in an ink outside `inks` stay as they are on the screen (clear: they come out as another ink) |
  | 6 | experimental: only when chosen by hand |
  | 7 | unbalanced: leaves a net charge on the pixels, which wears the panel. A balanced full refresh clears the ghosting but does not undo the charge |
  | 8 | leaves visible shadows of the picture before |

- **inks:** bit i = colour i of identify TLV 05 comes out right.
- **time:** typical duration at room temperature. **tMin..tMax:** the temperatures it is meant for.
- **maxRow:** the tag's own hard burn-in limit: at most this many refreshes without caps bit0 in a row; 0 = no limit.

## Options in IMAGE and REDRAW

After the command's own args, as `type len value`; sent only to tags with TLV 0F (to REDRAW only with flags bit0):

| type | value | |
|---|---|---|
| 01 | 1 to 4 mode ids | run one after the other from the same stored image, for example a quick black/white one, then the full colour refresh. Without it: mode 0 |
| 02 | `x y w h` (2 bytes each) | a rectangle; reserved until a tag has caps bit3. It doesn't fit next to 01 and 03 within the AP's 24 command bytes (IMAGE uses 11): that limit has to be raised first |
| 03 | `limit` (1) | a lower burn-in limit for this refresh; 0 = the tag's own. Stateless: the coordinator sends it with every command that carries options, and the tag does not store it |

## The burn-in rule (tag side)

- `sinceClear` counts every refresh without caps bit0, the tag's own screens and icon redraws included; any mode with
  bit0 resets it.
- When the next refresh would reach min(maxRow, option 03), the tag runs mode 0 once instead of what was asked (for a
  sequence: instead of the whole sequence).
- Also mode 0 instead of the whole request when any requested mode is unknown or not possible now (temperature, no
  previous picture).
- After a power-on the count is unknown, so the first refresh is mode 0.
- CHECKIN TLV 09 reports what really ran ([5](05-checkin.md)).

## How the coordinator chooses

A per-tag default and a per-upload choice:
- **auto:** the shortest mode that renders the picture's inks (taken from the buffer) at the last reported
  temperature. Never caps bit6, bit7 or bit8 (mode 0 always fits). bit4 only for pictures with only colours 0 and 1.
  For bit5, the inks on the screen now count too; unknown counts as all.
- **best:** mode 0.
- **fastest:** as auto, but bit7 and bit8 modes are allowed.
- **preview:** the shortest mode of all, then the quickest clearing mode (bit0, not bit6/7/8) that renders the inks,
  or mode 0. Only with flags bit1.
- **mode:N:** by hand (expert mode in the web UI).
- **Clean display** and the optional cleaning schedule send REDRAW with the quickest clearing mode that renders what is
  on the screen.

## Example

A 7.5" black/white/red panel might advertise:

| id | caps | inks | time | maxRow | |
|---|---|---|---|---|---|
| 0 | clears, flashes | B W R | 30.0 s | – | the normal refresh |
| 1 | clears, flashes | B W R | 23.5 s | – | full colour, shorter |
| 2 | clears, flashes | B W | 7.6 s | – | clearing black/white |
| 3 | flashes | B W | 3.9 s | 20 | quick black/white |
| 4 | flashes, shadows | B W | 2.3 s | 5 | quickest black/white |

Auto then picks 3 for a black/white picture and 1 for one with red; fastest picks 4; preview runs 4 then 2 (or 4 then
1 with red).
