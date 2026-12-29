# Contributing

## Changing the protocol

1. **Open an issue** with the *Protocol change* form: what problem it solves, the bytes, and how older tags, APs and
   coordinators behave when they meet it.
2. **Prefer extensions** that need no version change: a new TLV type, a feature bit, a new command number, an option.
   Every receiver skips what it doesn't know. A tag advertises what it has; nothing is inferred from versions.
3. **Land it here first, then ship it:** in one pull request,
   - the numbers in [definitions/oepl2.yaml](definitions/oepl2.yaml), regenerated (`python3 definitions/generate.py`);
   - the text in the right chapter of [spec/](spec/README.md);
   - the row in [features.yaml](features.yaml): for every tag firmware, whether it has the feature (`no` until it does).
4. **Then the implementations** follow in their own repositories, each updating its cell in
   [features.yaml](features.yaml) when it ships.

## Keeping the firmwares level (feature parity)

The [feature table](docs/features.md) shows which tag firmware does what. It only stays true if every change updates
it:
- **A firmware change** that adds, changes or removes protocol behaviour (a TLV it sends, a command it handles, a
  feature bit, a refresh rule, battery limits) updates that firmware's cell in [features.yaml](features.yaml), in a pull
  request here, with the version that ships it.
- **A new feature in one firmware** gets a row with `no` for the others. That row is the to-do list for the other tag
  firmwares.
- **A new tag firmware** adds a column.

## Bug reports

Bugs in a coordinator, an AP or a tag go to that repository; see
[docs/troubleshooting.md](docs/troubleshooting.md#reporting-a-bug). Report a problem in the specification itself
(unclear, contradictory, wrong) here.

## Style

Short sentences, plain words: many readers don't have English as their first language. Tables for numbers. Say what
something is for, not only what it is.
