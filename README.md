# e-btc.eb

`e-btc.eb` is a Bash based Bitcoin wallet lab, BIP39/BIP32 inspector, source-to-wallet experiment tool, direct single-key comparison tool, and interactive HTML report generator.

It is meant for learning, testing, demonstrations, and controlled experiments. It shows how source material becomes BIP39 entropy, BIP39 checksum bits, mnemonic words, BIP39 seeds, BIP32 HD wallets, derived Bitcoin addresses, and Direct P2PKH single-key output.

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

## Current main menu

```text
1 = HD / Universal Wallet Tool
2 = Wordlist / BIP39 Tools
3 = Utility Tools
a = About / Visual Guide
p = Dependency Installer
m = About / Readme HTML
\ = EXIT
```

## HD / Universal Wallet Tool

```text
1 = Enter/Edit BIP39 Phrase
2 = HD From Input Bits
3 = Random Bible Verse HD Wallet
4 = Last Word Finder
\ = Back
```

### 1,1 Enter/Edit BIP39 Phrase

Supported input:

```text
12 words
24 words
11 words, then choose a valid 12th word
23 words, then choose a valid 24th word
```

If you started with 11 or 23 words, the after-generation menu shows:

```text
w = Try a different valid final BIP39 word
```

### 1,2 HD From Input Bits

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

when the prompt is left blank.

## Current generated report layout

HD From Input Bits generates three report variants where combined output makes sense:

```text
12-WORD BIP39 REPORT
24-WORD FULL SOURCE REPORT
24-WORD SAME-FIRST-12 REPORT
Direct P2PKH sections inside their matching reports
Summary Combined
```

The normal 12-word and normal 24-word full-source reports preserve the original method.

Only this report uses the experimental anchored method:

```text
24-WORD SAME-FIRST-12 REPORT
```

## Same-first-12 method

Normal BIP39 sizes:

```text
12-word phrase:
128 entropy bits + 4 checksum bits = 132 total bits = 12 words

24-word phrase:
256 entropy bits + 8 checksum bits = 264 total bits = 24 words
```

The same-first-12 variant works like this:

```text
1. Generate the normal 12-word report.
2. Take the full 12-word BIP39 bitstream:
   128 entropy bits + 4 checksum bits = 132 bits.
3. Use those 132 bits as the start of the 24-word entropy.
4. Append 124 more bits to reach 256 entropy bits.
5. Calculate the normal 24-word checksum.
6. Split into 24 words.
```

Result:

```text
12-word:
word01 word02 ... word12

24-word same-first-12:
word01 word02 ... word12 word13 ... word24
```

Words 1 through 12 match exactly.

This is intentionally structured and experimental. It is useful for learning how BIP39 bit boundaries and checksum boundaries work. It is not recommended for real funded wallets.

## Three Direct P2PKH sections

Combined HD source reports include three Direct sections:

```text
Direct P2PKH From 12-word source
Direct P2PKH From full source
Direct P2PKH From same-first-12 source
```

Meaning:

```text
12-word source:
Direct key from the normal 12-word entropy, padded to a 256-bit private key.

full source:
Old/stable Direct output from the original full source or full SHA256 source where applicable.

same-first-12 source:
Direct key from the 256-bit entropy used by the same-first-12 report.
```

## Summary Combined

The bottom summary includes rows for:

```text
12
24 full
24 same12
```

Example label style:

```text
*08 (12) Mnemonic*
*08 (24 full) Mnemonic*
*08 (24 same12) Mnemonic*
```

The combined summary uses a wider label column so long labels line up better in the terminal.

## Passphrase behavior

The BIP39 passphrase prompt uses visible input, not hidden password input.

The summary shows the actual passphrase. If blank, it shows:

```text
n/a
```

## Address types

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

## Balance and volume

```text
Balance = current BTC held by the address
Volume  = total BTC ever received by the address
```

An address can have:

```text
Balance = 0
Volume > 0
```

The after-report hit reminder prints:

```text
*VOLUME*
```

when positive volume is found, and:

```text
!!!!!!!!!! BALANCE !!!!!!!!!!
```

when positive balance is found.

Hit details are shown in aligned columns:

```text
TYPE      REPORT    ACCOUNT                         AMOUNT           ADDRESS
```

## Terminal color policy

Yellow is reserved for positive balance or positive volume hits.

Normal terminal colors are calmer:

```text
Positive Balance / Volume = blinking yellow with inverted background
Lookup failed             = red
Zero Balance / Volume     = dim
Account Type / headings   = cyan
Address / Mnemonic        = green
Keys / seeds / prv/xprv   = blue
URL                       = magenta
Normal brackets/paths     = dim
```

## Interactive HTML report

From the HD after-generation menu:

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
  normal 12-word sections
  Direct P2PKH From 12-word source

24-WORD FULL SOURCE column
  normal 24-word full-source sections
  Direct P2PKH From full source

24-WORD SAME-FIRST-12 column
  same-first-12 sections
  Direct P2PKH From same-first-12 source

Summary Combined
  full-width below the columns
```

The interactive report starts collapsed and includes:

```text
Expand all
Collapse all
Filter/search
QR codes in relevant sections
Flashing money icon for positive balance
Flashing chart icon for positive volume/history
Highlighted positive balance/volume lines
```

The HTML parser recognizes these three report headings directly:

```text
12-WORD BIP39 REPORT
24-WORD FULL SOURCE REPORT
24-WORD SAME-FIRST-12 REPORT
```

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

Direct QR routing in the interactive HTML report is value-based. Each Direct section gets its matching:

```text
Direct Address
Direct URL
Direct WIF
```

inside the correct column.

## Rerun behavior

The HD after-generation menu shows:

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

Plain Enter reruns once.

For `n`, the script asks for a new receive address count, then asks:

```text
Enter or 1 = same saved source
2          = normal rerun, ask for new static source
```

For static sources such as String Input:

```text
same saved source = use the last string again
normal rerun      = ask for a new string
```

Auto-rerun stops when any numeric balance or numeric volume above zero is found in any generated report or Direct section.

## Rabbit Hole

Rabbit Hole starts from a string and repeatedly feeds SHA256 output back in as the next source.

```text
iteration 0 = original input
iteration 1 = sha256(original input)
iteration 2 = sha256(iteration 1 source)
iteration 3 = sha256(iteration 2 source)
```

Rabbit Hole summary fields:

```text
RabbitHole Original
RabbitHole Iteration
Source
SHA256 (Source)
```

Only the actual current source value is hashed.

## Year Offset Weak Seed

Year offset/timestamp mode is a deliberate weak-seed experiment.

The timestamp-style value is treated as a signed numeric value, not as UTF-8 text.

```text
negative number:
sign bit 1
then magnitude bits

positive number:
sign bit 0
then magnitude bits
```

## Shitty Randomness / weighted mask

BIP39 words are 11-bit chunks.

The weighted mask is also 11 characters long, so each mask character lines up with one bit position inside a BIP39 word chunk.

```text
0 = random
1 = use weight #1
2 = use weight #2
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

## How to run

```bash
chmod +x e-btc.eb
./e-btc.eb
```

## Development notes

When updating the script, keep these in sync:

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

Current working script name outside ChatGPT:

```text
e-btc.eb
```
