# e-btc

A terminal-based Bitcoin/BIP39/BIP32 lab tool for experimenting with deterministic source material, BIP39 mnemonic generation, HD wallet derivation, direct key output, QR output, address checking, and repeat/reroll workflows.

> **Warning**
>
> Predictable source modes, custom strings, masks, Bible verse sources, and reroll experiments are for learning, debugging, and fun. Do not use predictable or experimental source material for real funded wallets.

## Current HD source flow

The normal HD source-input flow uses **one shared 256-bit source**.

```text
shared Source256
├── 24 full = Source256[0:256] + fresh 8-bit BIP39 checksum
└── 12      = Source256[0:128] + fresh 4-bit BIP39 checksum
```

This means the 12-word and 24-word reports are siblings derived from the same source material:

- the 24-word report uses the full 256-bit source
- the 12-word report uses the first 128 bits of that same source
- each report recalculates its own valid BIP39 checksum

The old experimental `12-extend` and `24-patch` report variants are no longer part of normal output.

## Summary Combined layout

`Summary Combined` shows the 24-word report first, then the 12-word report for matching fields.

```text
*03 (24 full) Binary*
*03 (12) Binary*

*08 (24 full) Mnemonic*
*08 (12) Mnemonic*
```

This makes the shared-source relationship easier to read.

## Reroll model

Reroll now works on the **shared 256-bit source**, not on finished mnemonic words.

Each roll moves the first 11 bits of the current 256-bit source to the end:

```text
old Source256 = [first 11 bits][remaining 245 bits]
new Source256 = [remaining 245 bits][first 11 bits]
```

Equivalent logic:

```bash
new_256_bits="${old_256_bits:11}${old_256_bits:0:11}"
```

After that, the tool regenerates:

```text
rolled Source256
├── 24 full = rolled Source256[0:256] + fresh 8-bit checksum
└── 12      = rolled Source256[0:128] + fresh 4-bit checksum
```

## Reroll tracking

Rerolls keep track of the current roll number.

After roll 1, the next reroll prompt defaults to roll 2. After roll 25, it defaults to roll 26.

Example:

```text
Roll to which roll number [26] current=25:
```

Auto-reroll also reads the current roll and defaults to the next roll:

```text
Start checking at roll number [26] current=25:
```

If a value at or below the current roll is entered, the tool moves to the next roll instead of going backward.

## Reroll source display

Reroll summaries preserve the original user-facing source and append the reroll state.

Example:

```text
*01 (**) Source*                          bitcoin | ROLLED_256_SOURCE | roll 1
*01 (**) Roll*                            1
```

For masked/random modes, the original source label is preserved the same way.

## Old versus current 256-bit comparison

Reroll summaries show the previous source bits above the current rolled source bits:

```text
*02 (**) Old 256 Bits*         old Source256
*03 (24 full) Binary*                     current rolled Source256
```

The `Old 256 Bits` row is intentionally shifted **11 columns left** so this relationship is easier to see:

```text
old Source256 = [first 11 bits][remaining 245 bits]
current       =                [remaining 245 bits][first 11 bits]
```

That visual offset helps confirm that the current source is `old[11:] + old[:11]`.

## After-generation menu

Typical HD after-generation menu options include:

```text
1 | Just Save To basexQR.txt & basexTXT.txt
2 | Delete basexQR.txt & basexTXT.txt
3 | Open URL(s)
4 | Open Interactive HTML Report
r | Roll shared 256 source to chosen roll number and regenerate full report
l | Loop reroll until balance or volume is found  [ask start roll]
n | Set receive address count and choose rerun mode
↵ | Normal rerun, ask new static source
. | Keep rerunning until balance or volume is found
\ | Back
```

## Auto-reroll controls

During auto-reroll, the tool gives a short control window after each checked roll.

```text
\ = leave auto
. = pause and show the current summary menu
```

From the paused auto menu:

```text
. = continue auto-reroll
\ = leave auto and stay on the current summary menu
```

## Address output

The HD wallet report can generate common Bitcoin receive paths:

```text
44 = Legacy P2PKH      m/44'/0'/0'/0/i
49 = Nested SegWit     m/49'/0'/0'/0/i
84 = Native SegWit     m/84'/0'/0'/0/i
a  = all three
```

The receive address count can be changed from the after-generation menu.

## Direct output

Direct single-key output is included where useful. It is derived from the relevant source material for that report and is shown alongside the normal HD/BIP39 output for comparison.

## Interactive HTML report

The tool can generate an interactive HTML report. The current layout keeps the main Summary Combined area full width and keeps report/direct sections organized for easier comparison.

## Files commonly written by the tool

Depending on menu choices, the tool writes output such as:

```text
~/Desktop/basexQR.txt
~/Desktop/basexTXT.txt
~/Desktop/e-btc_about.html
~/Desktop/e-btc_hd_interactive_report.html
```

## Development notes

Current important behavior:

- one shared 256-bit source drives normal source-input output
- 24 full uses all 256 bits
- 12 uses the first 128 bits
- 24 full rows appear before 12 rows in Summary Combined
- reroll rotates shared Source256 by 11 bits
- reroll does not roll 12 and 24 mnemonics independently
- reroll preserves the original source label
- reroll tracks current roll number
- reroll shows old/current 256-bit comparison
- old/current comparison is visually aligned for the 11-bit roll
