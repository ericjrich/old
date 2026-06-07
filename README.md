# e-btc

`e-btc` is a Bash-based Bitcoin/BIP39/BIP32 learning lab for experimenting with entropy sources, BIP39 word/index relationships, HD wallet derivation paths, reports, QR output, and hand-drawable QR guides.

> **Safety warning**
>
> This project can display mnemonics, private keys, WIFs, xprvs, BIP39 seeds, and direct private hex. Do **not** use weak, predictable, generated, pasted, logged, screen-displayed, or experimental material from this tool for real funded wallets.

## Current version

```text
VERSION: e-btc0241
VERSION_DATE: 2026-06-06
BASE_FILE: e-btc0240.eb
```

The script includes an authoritative version header near the top, so the version remains visible even if the file is renamed.

## Core model: source256

```text
source256
  ├─ first 128 bits -> 12-word BIP39 report
  └─ full 256 bits  -> 24-word BIP39 report
```

The 12-word and 24-word phrases no longer need to match as phrases. They are related through the same 256-bit source, and each side receives its own correct BIP39 checksum.

## Main working menus

```text
Main:
1 = HD / Universal Wallet Tool
3 = HashFun / SHA256 / 11-bit Toys
4 = About / Visual Guide
5 = Dependency Installer
\ = Exit

HD:
1 = Enter/Edit BIP39 Phrase
2 = HD From Input Bits
\ = Back
```

## HD From Input Bits sources

```text
1 = Random Entropy
2 = Hex Input
3 = Binary Input
4 = Decimal Input
5 = WIF Input
6 = String Input
7 = Year Offset Weak Seed
8 = Shitty Randomness
9 = Rabbit Hole
h = Hash-Chain BIP39 Words
s = Seed Loom deterministic weave
v = Random Bible Verse
b = BIP39 terminal wordlist browser
B = BIP39 GUI/HTML wordlist browser
\ = Back
```

## Environmental random source picker

The random source picker is aimed at raw-ish 256-bit extraction where practical.

```text
1 = Current True Random
2 = Microphone raw LSB
3 = Camera noise
4 = Webcam frame differences
5 = Mouse / touch movement
6 = CPU timing jitter
7 = Disk timing jitter
8 = Network timing jitter
9 = Temperature sensor readings
0 = Battery / power stats
- = Static source, Wi-Fi/Bluetooth scan data
\ = Back
b = Back fallback
```

Microphone raw LSB mode uses a small raw audio sample:

```text
arecord 2s U8 8000Hz raw
skip startup samples
take sample_byte % 2 bits
first 256 bits -> source256
```

## Entered mnemonic behavior

### 24 words / 23 + final word

```text
decode 24-word entropy -> source256
first 128 bits -> 12-word report
all 256 bits   -> 24-word report
```

### 12 words / 11 + final word

```text
12-word BIP39 grid = 132 bits
  128 entropy bits
  4 checksum bits

source256 =
  full 132-bit grid
  + first 124 bits of same grid
```

For 11-word or 23-word partial mnemonics, the script can list valid final BIP39 words and scan all candidates using the current wallet settings.

## Interactive report

After-summary key:

```text
4 = Open Interactive HTML Report
```

Output:

```text
~/e-btc/e-btc_hd_interactive_report.html
```

Current layout:

```text
Hits
Summary Combined
Quick Mnemonic QR Codes

Detailed Report Split
┌──────────────────────┬──────────────────────┐
│ 12-word report       │ 24-word report       │
│ left pane            │ right pane           │
└──────────────────────┴──────────────────────┘
```

QR cards are kept inside their matching report sections.

## QR graph-paper drawing helper

After-summary key:

```text
g = QR graph-paper drawing helper
```

Output:

```text
~/e-btc/e-btc_qr_draw_helper.html
```

The helper extracts 12-word and 24-word mnemonic QR payloads, uses smallest QR mode `ERROR_CORRECT_L`, keeps the quiet border for scanning, ignores quiet border for chunking, and splits the QR body into nine clickable sections.

```text
1 2 3
4 5 6
7 8 9
```

Each chunk can open as an enlarged body-only popup with row/column fill guidance.

## BIP39 wordlist browsers

```text
b = terminal browser
B = GUI/HTML browser
```

The GUI browser is available from:

```text
1,2,B
```

and from the after-summary menu.

Output:

```text
~/e-btc/e-btc_bip39_wordlist_browser.html
```

Both browsers use:

```text
DEC  | HEX | BIN         | Word
-----|-----|-------------|----------------
0000 | 000 | 00000000000 | abandon
```

The GUI browser searches by word, decimal index, hex, or binary.

## Rolling / reroll model

```text
old_full264 = old source256 + checksum8
new source256 = old_full264[11:264] + 000
```

Rolling removes the leftmost 11 bits from the 264-bit source+checksum stream, keeps 253 bits, pads the right with `000`, then rebuilds both reports.

After-summary keys:

```text
r = roll shared source to chosen roll number
l = loop reroll until selected hit is found
v = toggle stop on volume/history vs balance-only
```

## Files and folders

User-facing reports:

```text
~/Desktop/basexQR.txt
~/Desktop/basexTXT.txt
```

Work/helper files:

```text
~/e-btc/e-btc_hd_interactive_report.html
~/e-btc/e-btc_qr_draw_helper.html
~/e-btc/e-btc_bip39_wordlist_browser.html
~/e-btc/hashchain_trace_last.txt
```

Wordlists/cache:

```text
~/a-me/z-share/code/bitwords.txt
~/.cache/e-btc/
```

## Dependencies

Depending on used features:

```text
bash
python3
python3-qrcode
python3-pil
curl
jq
qrencode
xdg-open
arecord / alsa-utils
fswebcam or ffmpeg
xdotool
nmcli / iw / bluetoothctl
```

## Suggested workflow

1. Generate a report.
2. Start with `SUMMARY COMBINED`.
3. Check `Hits`.
4. Open the interactive HTML report with `4`.
5. Expand only the exact 12-word or 24-word section you care about.
6. Use `g` for hand-drawable mnemonic QR guidance.
7. Use `B` for a searchable BIP39 index/hex/bin reference.

## Intent

This is a personal learning and experimentation tool. Treat all generated secrets as compromised unless you created them securely outside this tool and know exactly what you are doing.
