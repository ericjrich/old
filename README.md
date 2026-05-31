# e-btc.eb

`e-btc.eb` is a Bash based Bitcoin wallet lab, BIP39/BIP32 inspector, source-to-wallet experiment tool, direct single-key comparison tool, and interactive HTML report generator.

## Serious warning

This tool can print private wallet material including mnemonic words, passphrases, BIP39 seeds, xprv values, WIF keys, and Direct private-key output. Do not use predictable source modes for real funded wallets.

## Main menu

```text
1 = HD / Universal Wallet Tool
2 = Wordlist / BIP39 Tools
3 = Utility Tools
a = About / Visual Guide
p = Dependency Installer
m = About / Readme HTML
\ = EXIT
```

## HD From Input Bits

Source modes:

```text
1 = Random Entropy
2 = Hex Input
3 = Binary Input
4 = Decimal Input
5 = WIF Input
6 = String Input
7 = Year Offset Weak Seed
8 = Shitty Randomness / weighted 11-bit mask experiment
9 = Rabbit Hole
v = Random Bible Verse
\ = Back
```

String Input and Rabbit Hole default to:

```text
correct horse battery staple
```

when left blank.

## Current generated report layout

HD From Input Bits generates four report variants where combined output makes sense:

```text
12-WORD BIP39 REPORT
24-WORD FULL SOURCE REPORT
24-WORD SAME-FIRST-12 REBUILT REPORT
24-WORD SAME-FIRST-12 PATCHED REPORT
Direct P2PKH sections inside their matching reports
Summary Combined
```

The normal 12-word and normal 24-word full-source reports preserve the original method. The same-first-12 reports are experimental comparison variants.

## Same-first-12 rebuilt method

The rebuilt variant uses the complete 12-word BIP39 bitstream as the start of the 24-word entropy, then appends more bits to finish 256-bit entropy.

```text
24 rebuilt entropy:
[12-word entropy bits 000-127][12-word checksum bits 128-131][new/expanded bits 132-255]
```

Words 1 through 12 match the 12-word phrase exactly.

## Same-first-12 patched method

The patched variant starts from the normal 24-word full-source entropy and changes only bits 128-131.

```text
24 full entropy:
[bits 000-127][bits 128-131][bits 132-255]

24 patched entropy:
[bits 000-127][12-word checksum bits][bits 132-255]
```

The goal is:

```text
words 1-12 match the normal 12-word phrase
words 13-24 stay as close as possible to the normal 24-word full-source phrase
```

## Four Direct P2PKH sections

Combined HD source reports include four Direct sections:

```text
Direct P2PKH From 12-word source
Direct P2PKH From full source
Direct P2PKH From same-first-12 rebuilt source
Direct P2PKH From same-first-12 patched source
```

## Summary Combined

The bottom summary includes rows for:

```text
12
24 full
24 rebuilt
24 patched
```

Example:

```text
*08 (12) Mnemonic*
*08 (24 full) Mnemonic*
*08 (24 rebuilt) Mnemonic*
*08 (24 patched) Mnemonic*
```

## Interactive HTML report

From the after-generation menu:

```text
4 = Open Interactive HTML Report
```

The generated file is:

```text
~/Desktop/e-btc_hd_interactive_report.html
```

Current HTML layout:

```text
12-WORD column
  Direct P2PKH From 12-word source

24-WORD FULL SOURCE column
  Direct P2PKH From full source

24-WORD SAME-FIRST-12 REBUILT column
  Direct P2PKH From same-first-12 rebuilt source

24-WORD SAME-FIRST-12 PATCHED column
  Direct P2PKH From same-first-12 patched source

Summary Combined
  full-width below the columns
```

The HTML parser recognizes:

```text
12-WORD BIP39 REPORT
24-WORD FULL SOURCE REPORT
24-WORD SAME-FIRST-12 REBUILT REPORT
24-WORD SAME-FIRST-12 PATCHED REPORT
```

Direct QR routing is value-based. Each Direct section gets its matching Direct Address, Direct URL, and Direct WIF QR codes inside the correct column.

## QR code policy

Kept QR codes:

```text
Mnemonic
Address
URL
Account xpub
Account xprv
Direct WIF
Direct Address
Direct URL
```

Dropped QR codes:

```text
Path
Master Fingerprint
BIP32 Master PrvHex
Entropy Hex
Binary
Checksum/hash
Balance/volume
Report metadata
Derived address WIF/PrvHex, except Direct WIF
```

## Rerun behavior

The after-generation menu shows:

```text
1 = Save report to Desktop text files
2 = Delete Desktop text files
3 = Open URL(s)
4 = Open Interactive HTML Report
n = Set receive address count and choose rerun mode
↵ = Rerun once
. = Keep rerunning until balance or volume is found, dynamic sources only
\ = Back
```

Plain Enter reruns once. The `n` option can rerun the same saved source or use normal rerun behavior, which asks for a new static source.

## Terminal color policy

Yellow is reserved for positive balance or positive volume hits. Normal summary and report lines use calmer colors so hit lines stand out.

## Dependencies

```bash
sudo apt install -y bash curl wget jq xclip xdg-utils qrencode zbar-tools python3 python3-pip python3-venv
pip3 install base58 ecdsa mnemonic pycryptodome pyperclip qrcode
```

## Run

```bash
chmod +x e-btc.eb
./e-btc.eb
```

## Development checklist

Keep these in sync when editing:

```text
terminal behavior
interactive HTML behavior
About HTML heredoc
README.md
QR keep/drop policy
combined summary format
hit reminder behavior
rerun behavior
```
