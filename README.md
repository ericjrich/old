# e-btc.eb

`e-btc.eb` is a Bash-based Bitcoin exploration and learning tool by Eric J Rich / EJRCNC.

It is built around Bitcoin key formats, BIP39 mnemonic phrases, BIP32 HD wallet derivation, address generation, QR output, conversion helpers, and controlled entropy experiments.

This tool can print private keys, WIFs, BIP39 seed material, xprvs, and raw private hex. Treat every report as sensitive.

## Big warning

Do not use weak, predictable, experimental, biased, or classroom/demo entropy for real funded wallets.

The experimental parts of this script are for learning how Bitcoin wallet material is created, transformed, and displayed. They are not intended to generate production wallets.

If the report shows a private key, WIF, mnemonic, xprv, or seed, anyone who sees it may be able to spend the coins associated with that wallet.

## What the script does

At a high level, the script can:

- Create or inspect BIP39 mnemonic phrases
- Convert source material into BIP39 entropy
- Complete the final BIP39 checksum word from 11 or 23 words
- Generate BIP32 HD wallet reports
- Derive common Bitcoin address types
- Show xprv, xpub, WIF, raw private hex, address, balance, and volume
- Run mempool.space balance and volume lookups
- Run weighted/randomness experiments using 11-bit BIP39 word chunks
- Use one mask or alternating masks for entropy experiments
- Generate a local HTML About / Visual Guide
- Provide conversion utilities and reference tables

## Main flow

The most important pipeline is:

```text
source data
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
BIP32 master key
    ↓
account paths
    ↓
receive addresses
    ↓
balance and volume lookup
```

## Important checksum detail

The BIP39 checksum hash is calculated from the actual entropy bytes.

The report may show the same entropy as:

```text
Binary Used
Entropy Hex Used
```

Those are display forms of the same data.

The script does not hash the printed binary text and does not hash the printed hex text.

Correct concept:

```text
Binary Used
    ↓ convert bits into entropy bytes
Entropy Hex Used, displayed form of those bytes
    ↓ SHA256(entropy bytes)
Hash For Last Word
    ↓ checksum bits
Mnemonic
```

For example, if the entropy hex is:

```text
ffffffffffffffffffffffffffffffff
```

the script hashes the 16 bytes represented by that hex:

```text
ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff
```

not the ASCII characters `f f f f ...`.

## Main menu

```text
1 = HD Wallet Tools
2 = Non HD Single Key Tools
3 = Wordlist / BIP39 Tools
4 = Utility Tools
a = About / Visual Guide
p = Dependency Installer
m = About / Readme HTML
\ = Exit
```

### 1, HD Wallet Tools

Used for BIP39 and BIP32 wallet inspection.

Common uses:

- Enter or edit a BIP39 phrase
- Generate HD wallet output from source bits
- Use random Bible verse source experiments
- Find possible final checksum words

### 2, Non HD Single Key Tools

Used for classic single private key wallet experiments.

This is not an HD wallet tree. It is one private key and related formats/addresses.

### 3, Wordlist / BIP39 Tools

Used for BIP39 wordlist helpers and checksum tools.

Common uses:

- Sort or inspect BIP39 word positions
- Find valid final words
- Jump into HD phrase inspection

### 4, Utility Tools

Used for conversion helpers and general support tools.

Common utilities include:

- Base conversion
- Clipboard QR to text
- Clipboard OCR to text
- Balance checks
- Hex to NATO
- Message encryption/decryption helpers

## HD Wallet Tools submenu

```text
1 = Enter/Edit BIP39 Phrase
2 = HD From Input Bits
3 = Random Bible Verse HD Wallet
4 = Last Word Finder
\ = Back
```

### Enter/Edit BIP39 Phrase

Allows entering a BIP39 phrase directly.

It can work with:

```text
12 words
24 words
11 words, to find valid 12th words
23 words, to find valid 24th words
```

### HD From Input Bits

This is the main lab area. It takes source data, turns it into BIP39 entropy, generates words, then continues to the HD wallet report.

### Random Bible Verse HD Wallet

Uses a random line from the Bible text file as source material.

This is deliberately weak novelty entropy. Do not use it for real funds.

### Last Word Finder

Shows valid BIP39 final words for 11 or 23 supplied words.

## HD From Input Bits submenu

```text
1 = Random Entropy
2 = Hex Input
3 = Binary Input
4 = Decimal Input
5 = WIF Input
6 = String Input
7 = Year Offset Weak Seed
8 = Shitty Randomness / weighted mask experiment
v = Random Bible Verse
\ = Back
```

### Random Entropy

Uses strong random source material.

### Hex Input

Takes hex, turns it into bits, then fits it into BIP39 entropy size.

### Binary Input

Takes typed `0` and `1` data directly.

### Decimal Input

Converts decimal to binary.

### WIF Input

Decodes a WIF private key and uses its private key bytes as source material.

### String Input

Converts UTF-8 text into bytes, then into bits.

### Year Offset Weak Seed

Uses timestamp style weak seed material.

This is for learning only.

### Shitty Randomness / weighted mask experiment

Uses `/dev/urandom` as the random source, but changes selected bit positions based on weights and masks.

This is useful for studying how small changes in entropy shape BIP39 word output.

It is not safe wallet entropy.

## Weighted mask experiment

BIP39 words are based on 11-bit chunks.

```text
11 bits = number from 0 to 2047
number = BIP39 wordlist index
```

The weighted mask is also 11 characters long so it lines up with a BIP39 word chunk.

Current default Mask A:

```text
01212121210
```

Mask meaning:

```text
0 = random, do not mess with it, 50/50
1 = weight #1
2 = weight #2
```

Current default weights:

```text
weight #1 = 70 percent toward 1
weight #2 = 90 percent toward 1
```

So:

```text
0 positions stay random
1 positions use weight #1
2 positions use weight #2
```

## Mask value guide

The script displays the binary column values above where you type the mask:

```text
1
0521
2152631
42684268421
```

This lines up to:

```text
1024 512 256 128 64 32 16 8 4 2 1
```

That helps you decide which bit positions of the 11-bit BIP39 word chunk you are shaping.

## Second mask mode

The script can optionally use a second mask.

Prompt behavior:

```text
Enter = no second mask
1     = swap 1/2 weights from Mask A into Mask B
2     = enter Mask B manually
3     = reverse Mask A into Mask B
```

### No second mask

Mask A is used for every 11-bit BIP39 word chunk.

### Swap mode

Only weight markers are swapped:

```text
0 -> 0
1 -> 2
2 -> 1
```

Example:

```text
Mask A: 01212121210
Mask B: 02121212120
```

This keeps random positions random but swaps which weighted positions use weight #1 versus weight #2.

### Manual Mask B

You type the second mask yourself.

Mask A is used on word chunks:

```text
1, 3, 5, 7...
```

Mask B is used on word chunks:

```text
2, 4, 6, 8...
```

### Reverse mode

The whole Mask A string is reversed end-to-end.

Example:

```text
Mask A: 00120100210
Mask B: 01200102100
```

Reverse mode does not change the meaning of the digits. It only reverses their order.

## Summary output

The bottom summary is designed to read in creation order.

Typical summary order:

```text
01 Source Type
02 Mask Mode
03 Mask A
04 Mask B
05 Weight #1
06 Weight #2
07 Origin
08 Source Bit Mode
09 Source Bits Available
10 Entropy Fit
11 Binary Used
12 Entropy Hex Used
13 Hash For Last Word
14 Mnemonic
15 Passphrase Used
16 BIP39 Seed 512 bit
17 BIP32 Master PrvHex
18 Master Fingerprint
```

### Source Type

Shows the source recipe.

Example:

```text
URANDOM_11BIT_PATTERN_ALT_A_01212121210_B_02121212120_W1_70_W2_90_PERCENT_ONES
```

### Mask Mode

Shows whether the run used:

```text
single
alternate
swap
reverse/manual depending on label and selected behavior
```

### Mask A and Mask B

Shows the mask or masks used for the entropy experiment.

Mask B only shows when it differs from Mask A.

### Weight #1 and Weight #2

Shows the percent chance that mask positions `1` and `2` will create a `1`.

### Origin

Raw generated source data.

For weighted randomness, this is usually a long string of generated `0` and `1` bits.

### Source Bit Mode

How the source data was interpreted.

Examples:

```text
binary
hex
decimal
wif-private-key-bytes
utf8-bytes
random
```

### Source Bits Available

How many bits were available before fitting to BIP39 entropy size.

### Entropy Fit

How the source was fit to the needed entropy length.

Examples:

```text
EXACT
TRUNCATED
EXTENDED_WITH_SHA256
```

### Binary Used

The actual entropy bits used for BIP39.

For 12 words:

```text
128 bits
```

For 24 words:

```text
256 bits
```

### Entropy Hex Used

The same entropy as `Binary Used`, displayed as hex.

### Hash For Last Word

The SHA256 hash of the entropy bytes, plus the checksum bits used for BIP39.

For 12 words:

```text
128 entropy bits + 4 checksum bits = 132 bits
132 / 11 = 12 words
```

For 24 words:

```text
256 entropy bits + 8 checksum bits = 264 bits
264 / 11 = 24 words
```

### Mnemonic

The BIP39 word phrase.

Each word comes from one 11-bit chunk.

### Passphrase Used

Shows whether a BIP39 passphrase was used.

The same mnemonic with a different passphrase creates a totally different wallet.

### BIP39 Seed 512 bit

The seed made from:

```text
mnemonic + optional passphrase
```

using PBKDF2-HMAC-SHA512.

### BIP32 Master PrvHex

The master private key generated from the BIP39 seed.

### Master Fingerprint

Short identifier derived from the master public key.

## Address types

The script can inspect common Bitcoin HD address types.

```text
BIP44 = Legacy P2PKH       m/44'/0'/0'/0/i   usually starts with 1
BIP49 = Nested SegWit      m/49'/0'/0'/0/i   usually starts with 3
BIP84 = Native SegWit      m/84'/0'/0'/0/i   usually starts with bc1q
```

Current address type menu mapping:

```text
1 = Legacy / BIP44
2 = Nested SegWit / BIP49
3 = Native SegWit / BIP84
0 = all
```

## Balance and volume

The script checks address data using mempool.space.

### Balance

Current BTC sitting on the address.

### Volume

Total BTC ever received by the address.

An address can have:

```text
Balance = 0
Volume > 0
```

That means it was used before but is currently empty.

### Lookup failed

A failed lookup does not mean zero. It means unknown.

The script has retry handling:

```text
fast phase: multiple quick attempts
fallback phase: slower normal attempts
```

## Local files and online fallbacks

The script uses local files first.

Default local paths:

```text
bitwords:
~/a-me/z-share/code/bitwords.txt

bible:
~/a-me/z-share/words/bible.txt
```

If they are missing, the script can download fallback copies into:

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

## About HTML guide

The `a` main menu option writes and opens:

```text
~/Desktop/e-btc_about.html
```

The old `m` readme option now opens the same generated HTML guide.

The HTML guide includes:

- Menu references
- HD wallet flow
- Weighted mask explanation
- Alternating mask explanation
- ASCII / conversion references from `dastables:`
- Dependency notes
- BIP39 checksum explanation
- Summary field explanations

## Dependency notes

The script has a dependency installer menu option.

Useful packages include:

```bash
sudo apt install -y base58 basez dc espeak feh festival figlet flite gifsicle gnupg hashalot imagemagick img2pdf jp2a jpegoptim jq minimodem oathtool openssl pandoc pngcrush python3 python3-pip qrencode ruby-ascii85 sox speech-dispatcher tesseract-ocr webcamoid webp whiptail wkhtmltopdf xautomation xbindkeys xclip xdotool yad zbar-tools zenity zint-qt
```

Python package option:

```bash
pip3 install base58 ecdsa mnemonic pycryptodome pyperclip qrcode
```

Apt Python package option:

```bash
sudo apt install -y python3-base58 python3-ecdsa python3-mnemonic python3-pycryptodome python3-pyperclip python3-qrcode
```

## Files written by the script

Depending on selected actions, the script may write:

```text
~/Desktop/basexQR.txt
~/Desktop/basexTXT.txt
~/Desktop/bip39_parts_of_speech.txt
~/Desktop/bip39_parts_of_speech.json
~/Desktop/e-btc_about.html
~/.cache/e-btc/last_hd_input_bits.conf
~/.cache/e-btc/bitwords.txt
~/.cache/e-btc/bible.txt
```

Some versions include cleanup prompts/options for Desktop output files.

## Classroom/demo suggestions

For a safe demo, use the weighted mask options to show how entropy and words change.

Good pattern demo settings:

```text
weight #1 = 70
weight #2 = 90
Mask A    = 01212121210
Mask B    = 02121212120, using swap mode
```

For real blockchain activity examples, use known public addresses as demo lookup examples instead of trying to generate used wallets.

That keeps the lesson focused on:

```text
generated wallet space is enormous
random generated wallets are statistically empty
known public addresses can show real balance/volume behavior
```

## Development notes

The script mixes Bash and inline Python heredocs.

Major chunks include:

- Bash menus and flow control
- Inline Python for BIP39 and BIP32 operations
- Bash functions for conversion helpers
- `curl` and Python `urllib` calls for mempool lookups
- HTML heredoc for the About guide
- Cache helpers for missing local files

When adding features, update the changelog at the top of the script and update the About HTML if the change affects user-facing behavior.

## Short safety checklist

Before using any output with real money:

- Use real secure randomness
- Do not use the weighted/randomness experiments
- Do not use Bible verse, string, decimal, date, or predictable source modes
- Do not expose mnemonic, WIF, private hex, xprv, or seed
- Prefer offline generation and trusted wallet software
- Verify the address type and derivation path
