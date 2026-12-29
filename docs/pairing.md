# Pairing a tag

Pairing gives a tag its own key. You prove you have the tag in hand by typing the code it shows on its screen; the
code never travels over the air.

## Pairing

1. On the *Tags* page, switch on **Pairing enabled**. The window stays open for 5 minutes.
2. Power up the tag (or insert its battery). An unpaired OEPL2 tag shows **"OEPL2 – pair this tag"**, a code like
   `zntc-xqdw-bttu-vzza`, and its MAC.
3. The tag appears, and a pop-up asks for its code. Type it (dashes and capitals don't matter). The last letter is a
   check letter: a typing error is caught before anything is sent.
4. Within a few seconds the tag shows that it is paired, and its card turns *Online*.

If you closed the pop-up, the code can also be typed on the tag's card. Several tags can be paired in one window.

## When it doesn't work

- **The tag doesn't appear:** is pairing enabled, and is an AP connected? While the window is closed, unknown tags are
  ignored; the *Tags* page says how many asked.
- **"The tag could not verify the code":** a typing error that the check letter didn't catch, or the code of another
  tag. Type it again.
- **The tag shows "Paired" but stays offline:** see [Troubleshooting](troubleshooting.md).

## Unpairing and forgetting

- **Unpair** (on the tag's page) tells the tag to forget its key at its next check-in. It then shows a new code.
- **Forget** removes the tag from the coordinator only. A tag that still has its key keeps trying to check in, and
  can't be paired again until its key is erased. So **unpair first**, and forget only a tag that is already unpaired
  or gone.

## Re-pairing

A tag that is paired again gets a new key. Its pictures and settings in the coordinator stay with its MAC.

## A tag that was unpaired for long

An unpaired tag stops searching after 24 hours, to save its battery (it shows that it is sleeping). Remove and reinsert
its battery to start again.
