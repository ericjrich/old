# e-btc

`e-btc` is a terminal Bitcoin/BIP39 learning lab. It is built for experimenting with entropy, BIP39 word grids, BIP32 HD wallets, direct single-key addresses, deterministic source transformations, rerolling, and address balance/volume lookups.

This is a **learning / testing / toy-lab** script. Do not use weak, predictable, generated, pasted, logged, or screen-displayed material for real funded wallets.

## Current core model

Most HD source modes now normalize into one 256-bit source.

```text
source256
  ├─ first 128 bits -> 12-word BIP39 report
  └─ full 256 bits  -> 24-word BIP39 report
```

The 12-word and 24-word phrases no longer need to match as phrases. They are related by source bits. Each report gets a fresh BIP39 checksum.

## Entered mnemonic behavior

Menu `1,1` accepts full or partial mnemonic input.

For 24 words, or 23 words plus final-word completion:

```text
decode 24-word BIP39 entropy -> source256
first 128 bits of source256  -> 12-word report
all 256 bits of source256    -> 24-word report
```

For 12 words, or 11 words plus final-word completion:

```text
completed 12-word BIP39 grid = 132 bits
  128 entropy bits
  4 checksum bits

source256 = full 132-bit grid + first 124 bits of same grid
```

Then the normal rule applies:

```text
source256 first 128 bits -> 12-word report
source256 full 256 bits  -> 24-word report
```

This avoids the old MD5/SHA256 companion path for entered 12-word mnemonic input.

## Partial final-word scanning

For 11-word or 23-word input, the script can list valid final words.

```text
number = choose that final word
a      = scan all valid final words
```

Scan mode uses the already-selected wallet settings and can stop on balance or volume/history depending on the `v` toggle.

## Rolling / reroll

Rolling works from the shared `source256`.

Current roll rule:

```text
old_full264 = old source256 + checksum8
new source256 = old_full264[11:264] + 000
```

Meaning:

```text
256 source bits + 8 checksum bits = 264 bits
remove left 11 bits              = 253 bits
right pad 000                    = 256 bits
```

Then the normal source rule rebuilds the report:

```text
first 128 bits -> 12-word report
full 256 bits  -> 24-word report
```

Summary menu controls:

```text
r = roll to chosen roll number
l = loop reroll until selected hit
v = toggle whether loop stops on volume/history or only balance
```

## HashChain BIP39 source

HashChain converts a seed string into chained BIP39 words:

```text
seed string
sha256(seed)
first 11 bits -> BIP39 word
next input = that word
repeat
```

The main terminal report stays clean. The full HashChain trace is saved separately:

```text
~/e-btc/hashchain_trace_last.txt
```

The report summary keeps only headline values:

```text
HashChain Seed
HashChain Raw 24 Words
HashChain Valid 24 Words
HashChain Final Checksum 8 Bits
HashChain Raw 264 Bits (shortened)
HashChain Trace count
```

## Direct single-key sections

Each report can include a direct P2PKH section.

```text
12-word report direct = 12-word entropy padded to 256-bit private key
24-word report direct = full 256-bit source entropy
```

Direct sections stay inside their parent report so hits can be traced as `12 D` or `24 D`.

## Interactive HTML report

Summary menu item `4` writes the interactive report to:

```text
~/e-btc/e-btc_hd_interactive_report.html
```

It does not clutter Desktop.

The interactive page has:

```text
Hits visible first
Raw combined summary open
Parsed summaries collapsed
12/24 account cards collapsed with hints
QR codes attached to matching sections
All QR codes in a collapsed drawer
Search/filter box
Expand all / collapse all buttons
```

Collapsed account cards only show `BAL` or `VOL` badges when that specific card has a numeric nonzero balance or volume line.

## Files and folders

User-facing reports still go to Desktop:

```text
~/Desktop/basexQR.txt
~/Desktop/basexTXT.txt
```

Working files and generated helper output go to:

```text
~/e-btc/
```

Examples:

```text
~/e-btc/e-btc_hd_interactive_report.html
~/e-btc/hashchain_trace_last.txt
~/e-btc/bip39_parts_of_speech.txt
~/e-btc/bip39_parts_of_speech.json
```

BIP39 wordlist path used in this setup:

```text
~/a-me/z-share/code/bitwords.txt
```

## Summary menu behavior

The after-summary menu prints once and stays active instead of redrawing after every key.

```text
1 = save report
2 = delete report files
3 = open URL(s)
4 = open interactive HTML report
b = browse BIP39 wordlist
r = roll shared source
l = loop reroll
v = toggle stop-on-volume/history
n = change receive address count
Enter = normal rerun
\\ = back
q = back fallback
```

## BIP39 word browser

The BIP39 browser labels words by the real zero-based BIP39 index:

```text
0000 abandon
0001 ability
...
2047 zoo
```

The column view asks how many columns to show and defaults to 6 on Enter.

## Dependencies

Common packages:

```bash
sudo apt install -y \
  bash coreutils sed awk grep xxd curl \
  python3 python3-pip python3-venv \
  python3-qrcode python3-pyperclip python3-pycryptodome \
  dialog xclip
```

## Safety

This script displays sensitive data:

```text
mnemonics
BIP39 seeds
xprv values
private keys
WIFs
direct private hex
```

Do not use generated or experimental phrases for real money. Do not paste real wallet mnemonics into logs, terminals, screenshots, or shared reports.
