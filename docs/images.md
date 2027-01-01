# Pictures and refresh

## Sending a picture

- **Drop a picture** on a tag's card, or click *Image…*. The preview shows exactly the dots the tag will show: the
  coordinator renders it with the same code that makes the tag's data.
- **Adjust** fit (fill, fit, stretch), zoom, position, rotation, brightness, contrast, saturation and dithering; untick
  *use the colour ink* for a black/white picture on a colour tag.
- **Send to tag.** The tag picks it up at its next check-in and shows it; the card says *sending* and *refreshing* while
  that happens.
- **Test card:** a frame, a diagonal and text in each colour, so orientation and colours are easy to check.

Pictures are always authenticated (a tag only shows data from your network). Tick *encrypt* to encrypt them as well;
that is a little slower.

## Refresh choices

Some tags can refresh their display in more than one way: a full refresh that flashes and cleans the screen, and quicker
ones (see [spec/09-refresh-modes.md](../spec/09-refresh-modes.md)). For those tags, the tag's page has a *Refresh*
setting, and the upload dialog can override it per picture:

| choice | |
|---|---|
| Automatic | the quickest refresh that shows this picture's colours right, without wearing the panel or leaving shadows |
| Best quality | always the full refresh |
| Fastest | the quickest that shows the colours right, including ones that wear the panel or leave shadows: use sparingly |
| Quick preview, then full | a fast refresh first, then a clean one |

- **Clean display** redraws the picture with a refresh that clears ghosting; **Clean the display every …** does that on
  a schedule.
- **The tag protects itself:** after a number of quick refreshes in a row it does a full one, whatever was asked, and
  after every power-on its first refresh is a full one.
- In expert mode you can also pick a mode by hand, and set a lower limit for quick refreshes in a row.

## Other commands on a tag's page

- **Measure battery** (tags that support it): measures now, at rest and with the radio on.
- **Update to …** appears when the firmware library has a newer version for the tag's board; **Firmware update…**
  sends a file of your own. See [Firmware](coordinator.md#firmware).
- **LED pattern…** (tags with an LED the coordinator can drive): flashes of colour with pauses, from presets or your
  own. Drag colours onto the strip, set each flash's length (a few ms) and the pause after it (up to 30 s), choose how
  long it runs and whether a button press stops it. The battery hint shows how often the tag wakes for it; short pauses
  "until stopped" cost battery.
- **NFC content…** (tags with an NFC chip): a URL, text, contact card, Wi-Fi network and more, for a phone to read.
- **Battery life** (tags that report what they use): the tag's average current and how many mAh it uses in a year,
  from its check-ins and the pictures of the last two weeks; with a capacity (expert mode, below) how long a battery
  lasts. An estimate from the maker's measurement at room temperature: cold weather and coin cells under the refresh's
  current peaks give less, and LED patterns are not counted.
- **Battery** (expert mode; tags with firmware that knows battery types): primary cells (alkaline, lithium, coin cells,
  the default) or NiMH. Any tag can be fitted with NiMH cells; choosing NiMH gives it lower thresholds for its
  low-battery icon, since two NiMH cells give about 2.4 V for most of their charge. Choose what is really in the tag.
  The tag keeps the setting itself, also when it is paired again. *Capacity* is only for the battery-life estimate.
- **Check in every …**: the tag's interval. Quiet hours (*Settings*) make every tag check in less often at night;
  pictures and commands queued then wait for the next check-in.

## The API

Everything in the web UI is in the API too. Make a key under *Settings → API keys*, then for example:

```sh
KEY=oepl2_...
# all tags
curl -H "Authorization: Bearer $KEY" http://coordinator:8470/api/tags
# a picture
curl -H "Authorization: Bearer $KEY" -F file=@picture.png http://coordinator:8470/api/tags/<mac>/image
# the test card
curl -H "Authorization: Bearer $KEY" -F testcard=1 http://coordinator:8470/api/tags/<mac>/image
```

The full reference is in the coordinator repository: `docs/API.md` in
[OEPL2_Coordinator](https://github.com/OpenEPaperLink/OEPL2_Coordinator).
