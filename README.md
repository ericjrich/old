# e-btc.eb

`e-btc.eb` is a Bash based Bitcoin wallet lab, BIP39/BIP32 inspector, source-to-wallet experiment tool, and interactive report generator.

It is meant for learning, testing, demonstrations, and controlled experiments. It shows how different kinds of source material become BIP39 entropy, mnemonic words, BIP39 seeds, BIP32 HD wallets, derived Bitcoin addresses, and direct single-key output.

## Serious warning

This tool can print private wallet material.

Depending on the selected options, output may include:

```text
Mnemonic words
BIP39 passphrase
BIP39 seed
BIP32 master private key material
Account xprv
Private key hex
WIF private key
Direct private key output
```

Anyone who sees private values may be able to spend funds from those wallets.

Do not use predictable source modes for real funded wallets. That includes string input, Bible verse input, timestamp/year-offset input, decimal input, weighted/randomness experiments, Rabbit Hole experiments, or any source that someone else could guess.

For real funds, use secure wallet software and real secure randomness.

## What the script does

At a high level:

```text
source material
    ↓
source bits
    ↓
BIP39 entropy
    ↓
BIP39 checksum
    ↓
mnemonic words
    ↓
BIP39 seed
    ↓
BIP32 HD wallet
    ↓
BIP44 / BIP49 / BIP84 derived addresses
    ↓
balance and volume lookups
    ↓
terminal report and optional interactive HTML report
```

The script also includes a direct single-key comparison:

```text
source / sha256 material
    ↓
256-bit direct private key
    ↓
Direct P2PKH address, WIF, and private hex
```

## Main menu

Current high level menu:

```text
1 = HD / Universal Wallet Tool
2 = Wordlist / BIP39 Tools
3 = Utility Tools
a = About / Visual Guide
p = Dependency Installer
m = About / Readme HTML
\ = Exit
```

The older separate Non-HD idea has been folded into HD reports as the `Direct P2PKH From sha256` section.

## HD / Universal Wallet Tool

The HD tool supports:

```text
1 = Enter/Edit BIP39 Phrase
2 = HD From Input Bits
3 = Random Bible Verse HD Wallet
4 = Last Word Finder
\ = Back
```

### Enter/Edit BIP39 Phrase

Use this when you already have a mnemonic.

Supported input:

```text
12 words
24 words
11 words, then find possible valid 12th words
23 words, then find possible valid 24th words
```

### HD From Input Bits

This is the main universal source-to-wallet lab.

Source modes:

```text
1 = Random Entropy
2 = Hex Input
3 = Binary Input
4 = Decimal Input
5 = WIF Input
6 = String Input
7 = Year Offset Weak Seed
8 = Weighted randomness / 11-bit mask experiment
9 = Rabbit Hole
v = Random Bible Verse
\ = Back
```

Universal source tools generate both BIP39 sizes automatically:

```text
12-word report = 128 bits of entropy
24-word report = 256 bits of entropy
```

For 256-bit sources, the 12-word report uses the first 128 bits, and the 24-word report uses the full 256 bits.

## Source modes

### Random Entropy

Uses one 256-bit system-random source.

```text
12-word report uses first 128 bits
24-word report uses all 256 bits
```

### Hex Input

Uses hex characters as source material, converts them to bits, then fits the bits to BIP39 entropy length.

### Binary Input

Uses typed `0` and `1` bits directly.

### Decimal Input

Converts a decimal number to binary bits.

### WIF Input

Decodes WIF private key input and uses the private key bytes as source bits.

### String Input

String input follows:

```text
string
    ↓ SHA256
sha256 digest bytes
    ↓ binary
BIP39 entropy
    ↓ checksum
mnemonic words
```

For 12-word output, the BIP39 side uses the first 128 bits of the SHA256 digest.

For 24-word output, the BIP39 side uses the full 256 bits.

The direct P2PKH section uses the full 256-bit SHA256 value.

### Rabbit Hole

Rabbit Hole starts like String Input, but repeat behavior is different.

First run:

```text
input string
    ↓ optional starting iteration pre-hash loop
RabbitHole Source
    ↓ SHA256
binary source
    ↓
12-word and 24-word reports
```

The script asks:

```text
Enter Rabbit Hole input:
Start at which Rabbit Hole iteration? [0]:
```

Iteration meaning:

```text
iteration 0 = original input
iteration 1 = sha256(original input)
iteration 2 = sha256(iteration 1 source)
iteration 3 = sha256(iteration 2 source)
...
```

Rabbit Hole output includes:

```text
RabbitHole Original  = the original input typed by the user
RabbitHole Iteration = the current depth, starting at 0
RabbitHole Source    = the actual source value hashed this run
```

Only `RabbitHole Source` is hashed for the run. Display labels such as `RabbitHole Iteration` are not included in the SHA256 input.

Rerun:

```text
previous SHA256
    ↓ becomes next RabbitHole Source
SHA256 again
    ↓
next reports
```

### Year Offset Weak Seed

This is a deliberate weak seed experiment for learning.

The year offset becomes a timestamp-style source value. That value is treated as signed numeric bits, not as UTF-8 digit text.

```text
negative number:
sign bit 1
then magnitude bits

positive number:
sign bit 0
then magnitude bits
```

### Random Bible Verse

Bible Verse mode hashes the verse first, then uses the hash bytes as BIP39 source bits.

```text
bible verse text
    ↓ SHA256
sha256 digest bytes
    ↓ binary
BIP39 entropy
    ↓ checksum
mnemonic words
```

The direct P2PKH section uses the full 256-bit SHA256 hash of the verse.

### Weighted randomness / 11-bit mask experiment

BIP39 words are built from 11-bit chunks.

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

That corresponds to:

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

Reverse mode reverses the whole mask string end to end.

## BIP39 checksum rule

The checksum is calculated from the entropy bytes.

```text
entropy bits
    ↓ convert bits to bytes
entropy bytes
    ↓ SHA256
hash
    ↓ first ENT/32 bits
checksum bits
    ↓ append to entropy bits
full BIP39 bitstream
    ↓ split into 11-bit chunks
words
```

Important distinction:

```text
Binary + Checksum = entropy bits + checksum bits
```

It is not the whole SHA256 hash.

The script hashes actual entropy bytes, not the printed binary string and not the printed hex string.

## HD address types

The report can derive:

```text
BIP44 Legacy P2PKH        m/44'/0'/0'/0/i    usually starts with 1
BIP49 Nested SegWit       m/49'/0'/0'/0/i    usually starts with 3
BIP84 Native SegWit       m/84'/0'/0'/0/i    usually starts with bc1q
```

Menu mapping:

```text
1 = Legacy / BIP44
2 = Nested SegWit / BIP49
3 = Native SegWit / BIP84
0 = all
```

## Passphrase behavior

The BIP39 passphrase prompt uses visible input, not hidden password input.

The summary shows the actual passphrase. If blank, it shows:

```text
n/a
```

This is intentional for lab/demo use, but screen recordings and screenshots can expose private material.

## Direct P2PKH From sha256

The direct section appears once in combined 12/24 reports because it is shared by the source.

It shows:

```text
Address
URL
Balance
Volume
WIF
PrvHex
```

For String, Bible Verse, and Rabbit Hole modes, the direct key is the full 256-bit SHA256 value.

For other sources, the direct key is derived from the source entropy hex, padded or truncated to a 256-bit private key when needed.

## Combined output layout

The terminal and interactive report use a combined structure.

Terminal:

```text
12-WORD BIP39 REPORT
24-WORD BIP39 REPORT
Direct P2PKH From sha256
Summary Combined
Total Report Generate Time
```

Interactive HTML:

```text
12-WORD BIP39 REPORT | 24-WORD BIP39 REPORT
Direct P2PKH From sha256
Summary Combined
```

The direct section and combined summary span the full width in the interactive report.

## Summary Combined

When both 12-word and 24-word reports are generated, separate summaries are merged into one bottom summary.

Shared source fields are marked:

```text
(**)
```

12-word-only fields are marked:

```text
(12)
```

24-word-only fields are marked:

```text
(24)
```

Example structure:

```text
== Summary Combined ===============================================================================
*01 (**) Source*
*01 (**) RabbitHole Original*
*01 (**) RabbitHole Iteration*
*02 (**) SHA256 (Source)*
*03 (12) Binary*
*03 (24) Binary*
*04 (12) SHA256*
*04 (24) SHA256*
*05 (12) Checksum Bits*
*05 (24) Checksum Bits*
*06 (12) Binary + Checksum*
*06 (24) Binary + Checksum*
*07 (12) Entropy Hex Used*
*07 (24) Entropy Hex Used*
*08 (12) Mnemonic*
*08 (24) Mnemonic*
*09 (**) Passphrase Used*
*10 (12) BIP39 Seed 512 bit*
*10 (24) BIP39 Seed 512 bit*
*11 (12) BIP32 Master PrvHex*
*11 (24) BIP32 Master PrvHex*
*12 (12) Master Fingerprint*
*12 (24) Master Fingerprint*
```

Rabbit Hole fields appear only for Rabbit Hole mode.

## Balance and volume

The script checks mempool.space for address activity.

```text
Balance = current BTC held by the address
Volume  = total BTC ever received by the address
```

An address can have:

```text
Balance = 0
Volume > 0
```

That means the address was used before but is currently empty.

If balance or volume is found, the script shows a loud reminder near the after-generation menu so a hit in either the 12-word, 24-word, or Direct section is not overlooked.

Auto-rerun stops on numeric balance or numeric volume above zero:

```text
*Balance* > 0
or
*Volume*  > 0
```

That includes volume-only Direct hits.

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

In the interactive report, Summary Combined includes both 12-word and 24-word mnemonic QRs.

The Direct section strips 12-word or 24-word report prefixes from direct QR labels.

## Interactive HTML report

From the HD after-generation menu:

```text
4 = Open Interactive HTML Report
```

This creates and opens:

```text
~/Desktop/e-btc_hd_interactive_report.html
```

The interactive report has:

```text
collapsible sections
expand all
collapse all
filter/search
12-word and 24-word side-by-side columns
full-width Direct P2PKH From sha256 section
full-width Summary Combined section
QR codes inside relevant sections
flashing money icon for balance
flashing chart icon for volume/history
highlighted balance/volume lines when above zero
```

All sections start collapsed.

## HD after-generation menu

After a report, the script shows:

```text
1 = Save report to Desktop text files
2 = Delete Desktop text files
3 = Open URL(s)
4 = Open Interactive HTML Report
/ = Rerun once
. = Keep rerunning until balance or volume is found
\ = Back
```

The report is not saved unless you choose the save option.

The interactive HTML is not written unless you choose option `4`.

## Rerun behavior

Dynamic source modes reuse source settings and generate or advance.

```text
Random
Year Offset
Bible Verse
Weighted Randomness
Rabbit Hole
```

Static source modes ask for a new source while keeping HD wallet output settings.

```text
Hex
Binary
Decimal
WIF
String
```

Rabbit Hole is special:

```text
/ rerun = previous SHA256 becomes the next input string
. auto-rerun = keep walking deeper until balance or volume is found
```

Reruns suppress intermediate status screens, so the flow is cleaner:

```text
input phase
final report/output
```

## Files used and written

Default local files:

```text
bitwords:
~/a-me/z-share/code/bitwords.txt

bible:
~/a-me/z-share/words/bible.txt
```

Fallback download URLs:

```text
https://raw.githubusercontent.com/ericjrich/btc2026/refs/heads/main/bitwords.txt
https://raw.githubusercontent.com/ericjrich/btc2026/refs/heads/main/bible.txt
```

Fallback files are cached under:

```text
~/.cache/e-btc/
```

Possible generated files:

```text
~/Desktop/basexQR.txt
~/Desktop/basexTXT.txt
~/Desktop/e-btc_hd_interactive_report.html
~/Desktop/e-btc_about.html
~/.cache/e-btc/last_hd_input_bits.conf
~/.cache/e-btc/bitwords.txt
~/.cache/e-btc/bible.txt
```

## Dependencies

Core shell tools:

```bash
sudo apt install -y \
  bash curl wget jq xclip xdg-utils qrencode zbar-tools \
  python3 python3-pip python3-venv
```

Useful Python packages:

```bash
pip3 install base58 ecdsa mnemonic pycryptodome pyperclip qrcode
```

Some systems may prefer apt packages:

```bash
sudo apt install -y \
  python3-base58 python3-ecdsa python3-mnemonic \
  python3-pycryptodome python3-pyperclip python3-qrcode
```

## How to run

Make executable:

```bash
chmod +x e-btc.eb
```

Run:

```bash
./e-btc.eb
```

## What to use to recreate results

To recreate the same HD wallet list:

```text
Mnemonic words
same passphrase
same derivation path/address type
same address count/indexes
```

Other useful values:

```text
Account xprv = recreate that account branch with private keys
Account xpub = watch-only recreation for that account branch
Address WIF = one derived address only
Direct WIF = direct single-key output only
```

`BIP32 Master PrvHex` alone is not enough to recreate the full HD wallet because it does not include all extended key metadata such as chain code.

## Development notes

When updating the script, keep these in sync:

```text
terminal behavior
interactive HTML behavior
About HTML heredoc
README.md
QR keep/drop policy
combined summary format
```

Current working script name outside ChatGPT:

```text
e-btc.eb
```
