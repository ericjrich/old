# e-btc.eb

`e-btc.eb` is a Bash based Bitcoin wallet lab and inspection tool by Eric J Rich / EJRCNC.

It is built for learning, testing, and exploring how source material becomes Bitcoin wallet material. It can generate and inspect BIP39 mnemonic phrases, BIP32 HD wallets, common Bitcoin address types, direct single-key output, balance and volume lookups, QR codes, and interactive HTML reports.

## Serious warning

This tool can print secrets.

Depending on the options used, the report may display:

```text
Mnemonic words
BIP39 seed
BIP32 xprv
Account xprv
Private key hex
WIF private key
```

Anyone who sees those values may be able to spend the funds for that wallet.

Do not use weak, predictable, experimental, timestamp, Bible verse, string, decimal, or weighted-randomness modes for real funded wallets. Those modes are for learning and lab work.

## High level flow

The main HD pipeline is:

```text
source material
    ↓
source bits
    ↓
BIP39 entropy, 128 bits for 12 words or 256 bits for 24 words
    ↓
SHA256(entropy bytes) checksum bits
    ↓
BIP39 mnemonic words
    ↓
BIP39 seed, PBKDF2-HMAC-SHA512
    ↓
BIP32 master wallet
    ↓
BIP44 / BIP49 / BIP84 account branches
    ↓
receive addresses
    ↓
balance and volume lookup
```

The script also includes a direct single-key output inside the HD report:

```text
source
    ↓
256-bit direct private key
    ↓
WIF and P2PKH address
```

For String Input and Bible Verse Input, the direct single-key output uses the full 256-bit SHA256 hash, even when the HD side is making only 12 BIP39 words.

## Menu overview

Main menu:

```text
1 = HD / Universal Wallet Tool
2 = Wordlist / BIP39 Tools
3 = Utility Tools
a = About / Visual Guide
p = Dependency Installer
m = About / Readme HTML
\ = Exit
```

The old separate non-HD idea is now folded into the HD report as the direct single-key section.

## HD / Universal Wallet Tool

The HD tool can:

```text
1 = Enter/Edit BIP39 Phrase
2 = HD From Input Bits
3 = Random Bible Verse HD Wallet
4 = Last Word Finder
\ = Back
```

### Enter/Edit BIP39 Phrase

Use this to inspect an existing mnemonic.

Supported inputs:

```text
12 words
24 words
11 words, then find possible valid 12th words
23 words, then find possible valid 24th words
```

### HD From Input Bits

This is the main lab source menu.

```text
1 = Random Entropy
2 = Hex Input
3 = Binary Input
4 = Decimal Input
5 = WIF Input
6 = String Input
7 = Year Offset Weak Seed
8 = Weighted randomness / 11-bit mask experiment
v = Random Bible Verse
\ = Back
```

### Random Entropy

Uses system randomness from Python `os.urandom`.

### Hex Input

Converts hex input to binary bits, then fits those bits to BIP39 entropy length.

### Binary Input

Uses typed `0` and `1` bits directly.

### Decimal Input

Converts a decimal number into binary bits.

### WIF Input

Decodes a WIF private key and uses the private key bytes as source bits.

### String Input

String Input follows this path:

```text
string
    ↓ SHA256
sha256 digest bytes
    ↓ binary
binary
    ↓ fit to BIP39 entropy and add checksum
words
```

For 12-word HD mode, the BIP39 side uses the first 128 bits of the SHA256 digest.

For 24-word HD mode, the BIP39 side uses the full 256 bits.

The direct single-key output always uses the full 256-bit SHA256 hash as the private key.

### Year Offset Weak Seed

This is a deliberate weak timestamp experiment.

The year offset is converted into a timestamp-like value, then treated as signed numeric bits, not UTF-8 text digits.

```text
negative number:
sign bit 1
then magnitude bits

positive number:
sign bit 0
then magnitude bits
```

The source bit mode shows:

```text
signed-decimal-number-bits
```

### Bible Verse Input

Bible Verse mode now follows the same style as String Input:

```text
bible verse text
    ↓ SHA256
sha256 digest bytes
    ↓ binary
binary
    ↓ fit to BIP39 entropy and add checksum
words
```

The source bit mode shows:

```text
bible-verse-sha256-bytes
```

For the direct single-key output, the full 256-bit SHA256 hash of the verse is used as the direct private key.

### Weighted randomness / 11-bit mask experiment

BIP39 words come from 11-bit chunks.

The weighted mask is also 11 characters long, so each mask character lines up with one bit position inside a BIP39 word chunk.

Current defaults:

```text
weight #1 = 70 percent toward 1
weight #2 = 90 percent toward 1
mask A    = 01212121210
```

Mask meaning:

```text
0 = random, leave it alone
1 = use weight #1
2 = use weight #2
```

The script displays a bit-value guide above the mask prompt:

```text
1
0521
2152631
42684268421
```

That lines up with:

```text
1024 512 256 128 64 32 16 8 4 2 1
```

Second mask options:

```text
Enter = no second mask
1     = swap 1/2 weights from Mask A into Mask B
2     = enter Mask B manually
3     = reverse Mask A into Mask B
```

Swap mode:

```text
0 -> 0
1 -> 2
2 -> 1
```

Reverse mode reverses the mask string end to end without changing the digits.

## BIP39 checksum rule

Every BIP39 path should follow this rule:

```text
ent_bits
    ↓ int(ent_bits, 2).to_bytes(...)
entropy bytes
    ↓ SHA256(entropy bytes)
checksum hash
    ↓ first ENT/32 bits
checksum bits
    ↓ append
full_bits = ent_bits + checksum bits
    ↓ split into 11-bit chunks
BIP39 words
```

Important:

```text
Binary + Checksum = original entropy bits + checksum bits
```

It is not the SHA256 hash itself.

The script hashes the actual entropy bytes, not the printed binary text and not the printed hex string.

## Direct single-key section

Each HD report includes a direct single-key P2PKH section.

That section is useful for comparing:

```text
HD path:
source -> entropy -> mnemonic -> BIP39 seed -> BIP32 master -> derived addresses

Direct path:
source -> 256-bit direct private key -> WIF/address
```

For String Input and Bible Verse Input, the direct key uses the full 256-bit SHA256 hash. That means the direct address should stay the same whether the HD side creates 12 words or 24 words.

## Address types

The script supports the common Bitcoin account types:

```text
BIP44 = Legacy P2PKH       m/44'/0'/0'/0/i   usually starts with 1
BIP49 = Nested SegWit      m/49'/0'/0'/0/i   usually starts with 3
BIP84 = Native SegWit      m/84'/0'/0'/0/i   usually starts with bc1q
```

Menu mapping:

```text
1 = Legacy / BIP44
2 = Nested SegWit / BIP49
3 = Native SegWit / BIP84
0 = all
```

## Balance and volume

The script checks address history using mempool.space.

```text
Balance = current BTC held by the address
Volume  = total BTC ever received by the address
```

An address can have:

```text
Balance = 0
Volume > 0
```

That means it was used before but is currently empty.

A failed lookup is not the same as zero. It means unknown.

## HD after-generation menu

After an HD report prints, the script shows an after-generation menu.

```text
1 = Save report to Desktop text files
2 = Delete Desktop text files
3 = Open URL(s)
4 = Open Interactive HTML Report
/ = Rerun once
. = Auto-rerun until balance or volume is found, dynamic sources only
\ = Back
```

The report is not saved unless you choose the save option.

### Rerun behavior

Slash rerun is available for HD source modes.

For dynamic sources, slash rerun reuses source settings and generates another source.

```text
Dynamic sources:
Random Entropy
Year Offset Weak Seed
Bible Verse
Weighted randomness
```

For static sources, slash rerun asks for the source again but keeps wallet settings.

```text
Static sources:
Hex
Binary
Decimal
WIF
String
```

The kept wallet settings include:

```text
word count
passphrase setting
address type
address count
```

Dot auto-rerun is dynamic-only because static sources would either repeat the same wallet forever or require user input.

## Interactive HTML report

Option `4` in the HD after-generation menu writes and opens:

```text
~/Desktop/e-btc_hd_interactive_report.html
```

The interactive report includes:

```text
collapsible sections
expand all
collapse all
filter/search
QR codes placed in the related sections
flashing 💰 for positive balance
flashing 📈 for positive volume/history
highlighted positive balance/volume lines
```

All sections start collapsed.

The interactive report is only written when you choose option `4`.

## QR code policy

QR codes are intentionally limited to useful recovery, watch-only, and lookup values.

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

## Summary output

The bottom summary is intended to show the source-to-wallet flow.

For String Input and Bible Verse Input, the summary uses a pipe-style view:

```text
01 Source
02 SHA256
03 Binary
04 SHA256 entropy hash for checksum
05 Checksum Bits
06 Binary + Checksum
07 Entropy Hex Used
08 Mnemonic
09 Passphrase Used
10 BIP39 Seed 512 bit
11 BIP32 Master PrvHex
12 Master Fingerprint
```

For general source modes, the summary follows:

```text
01 Source Type
02 Source Transform, when relevant
03 Mask Mode, weighted only
04 Mask A, weighted only
05 Mask B, weighted only when different
06 Weight #1, weighted only
07 Weight #2, weighted only
08 Origin
09 Source Bit Mode
10 Source Bits Available
11 Entropy Fit
12 Binary Used
13 Entropy Hex Used
14 Hash For Last Word
15 Mnemonic
16 Passphrase Used
17 BIP39 Seed 512 bit
18 BIP32 Master PrvHex
19 Master Fingerprint
```

Mask and weight lines only appear for weighted-mask source runs.

Long summary strings are kept as one actual line. Your terminal may visually wrap them if the window is narrow, but the script does not insert line breaks into those values.

## What to use to recreate results

To recreate the same HD address list:

```text
Mnemonic words
same passphrase setting
same derivation path/address type
same address count/indexes
```

Other useful recovery/export values:

```text
Account xprv = recreate that account branch with private keys
Account xpub = watch-only address generation for that account branch
Address WIF = one derived address only
Direct WIF = direct single-key output only
```

`BIP32 Master PrvHex` alone is not enough to recreate the full HD wallet because it does not include chain code and extended key metadata.

## Local files and online fallbacks

The script uses local files first.

Default local paths:

```text
bitwords:
~/a-me/z-share/code/bitwords.txt

bible:
~/a-me/z-share/words/bible.txt
```

If missing, the script can download fallback copies into:

```text
~/.cache/e-btc/
```

Fallback URLs:

```text
bitwords:
https://raw.githubusercontent.com/ericjrich/btc2026/refs/heads/main/bitwords.txt

bible:
https://raw.githubusercontent.com/ericjrich/btc2026/refs/heads/main/bible.txt
```

The BIP39 wordlist fallback is checked to make sure it has 2048 non-empty lines.

## Files written by the script

Depending on selected actions, the script may write:

```text
~/Desktop/basexQR.txt
~/Desktop/basexTXT.txt
~/Desktop/e-btc_hd_interactive_report.html
~/Desktop/e-btc_about.html
~/Desktop/bip39_parts_of_speech.txt
~/Desktop/bip39_parts_of_speech.json
~/.cache/e-btc/last_hd_input_bits.conf
~/.cache/e-btc/bitwords.txt
~/.cache/e-btc/bible.txt
```

Reports are not saved unless you choose the save option.

The interactive HTML report is not written unless you choose the interactive report option.

## Dependencies

The script is Bash based and uses inline Python.

Common package needs include:

```bash
sudo apt install -y \
  curl wget jq xclip xdg-utils qrencode zbar-tools \
  python3 python3-pip python3-venv
```

Useful Python packages include:

```bash
pip3 install base58 ecdsa mnemonic pycryptodome pyperclip qrcode
```

Some distros may prefer apt packages:

```bash
sudo apt install -y \
  python3-base58 python3-ecdsa python3-mnemonic \
  python3-pycryptodome python3-pyperclip python3-qrcode
```

The script also includes dependency/helper menus for installing broader optional tooling.

## Development notes

The script mixes:

```text
Bash menus and flow control
inline Python for BIP39/BIP32/report generation
mempool.space lookups
local file fallback helpers
interactive HTML report generation
QR code generation
```

When changing user-facing behavior, update:

```text
the changelog at the top of the script
the About HTML heredoc
README.md
```

## Safety checklist

Before using anything with real money:

```text
Use real secure randomness
Do not use weak source modes
Do not use Bible verse, timestamp, string, decimal, or weighted experiments
Do not expose mnemonic, WIF, private hex, xprv, or seed
Verify the derivation path
Verify address type
Prefer trusted wallet software for real funds
```

## Project links

GitHub:

```text
https://github.com/ericjrich/btc2026
```

Project fallback files:

```text
https://raw.githubusercontent.com/ericjrich/btc2026/refs/heads/main/bitwords.txt
https://raw.githubusercontent.com/ericjrich/btc2026/refs/heads/main/bible.txt
```
