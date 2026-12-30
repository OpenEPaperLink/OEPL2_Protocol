# Moving tags from OEPL1

Tags that run OpenEPaperLink (OEPL1) firmware can be moved to OEPL2 over the air, through your OEPL2 APs. No
programmer, no opening the tag.

## Steps

1. On the *Tags* page switch on **Show OEPL1 tags**. The APs now answer OEPL1 tags, and tags that lost their OEPL1 AP
   (or whose AP you switched off) find them within minutes.
2. The tags appear in an OEPL1 list with their board, firmware and battery. Where the coordinator has OEPL2 firmware
   for the board, there is a **Migrate to OEPL2** button.
3. Click it. At the tag's next OEPL1 check-in (at most 5 minutes) it fetches the OEPL2 firmware (about 15 s for a
   ZBS243 tag), applies it and reboots.
4. It then shows an OEPL2 pairing code: [pair it](pairing.md) as usual. The coordinator expects it, so this works with
   the pairing window closed.

## Which tags

- **ZBS243 (OEPL M2 family):** 1.54", 2.2", 2.6", 2.9" and 4.2" SSD, 2.7" and 4.2" UC.
- **Solum M3 (nRF52811):** the 4.3" and 2.2" BWR (OEPL types 2F and 31), with
  [Tag_FW_nRF52811](https://github.com/OpenEPaperLink/Tag_FW_nRF52811). An 11.6" BWR (type 37) works with 0224, but its
  picture is 180 degrees off. Moved over the air so far: a 2.2" and an 11.6".
- **Not possible:** tags without an OEPL2 firmware (for example Gicisky/Telink tags). They are listed, so you can see
  them, but have no button.

## Good to know

- **Keep the switch off when you don't need it.** While it is on, your APs answer every OEPL1 tag in range, including a
  neighbour's whose own AP is down.
- **Battery:** OEPL1 firmware's battery reading isn't reliable, so it is shown as approximate and doesn't block a
  migration. The tag reports a proper value after it joined OEPL2.
- **Check the address against the label before you migrate or pair.** Some OEPL1 firmware builds for the 88MZ100
  7.5" were made with a fixed address, so several of those tags can share one. A shared address can't be told apart on
  air; give such a tag its own address (its label's) first.
- **Solum M3 tags keep their OEPL1 bootloader** after moving over the air (a new bootloader, which checks its copy,
  only comes with a wired installation). Give them a fresh battery before moving them, and before their later updates.
- **It is a firmware update:** don't remove the battery while the tag is fetching or applying it.
