# e-btc.eb

`e-btc.eb` is an experimental Bash based Bitcoin and BIP39 lab tool. It is built for learning, inspection, debugging, and controlled experiments with source material, entropy, BIP39 mnemonics, BIP32 HD wallet derivation, address generation, and balance or volume checks.

This is a lab tool. Do not treat weak, toy, string based, or experimental sources as secure wallet generation.

## Main areas

The main menu includes:

```text
1 | HD / Universal Wallet Tool
2 | Wordlist / BIP39 Tools
3 | Utility Tools
h | HashFun / SHA256 / 11-bit Toys
a | About / Visual Guide
p | Dependency Installer
\ | EXIT
```

## HD / Universal Wallet Tool

The HD tool can inspect 12 or 24 word BIP39 phrases and can also generate BIP39 style reports from several source modes.

HD output includes:

```text
Mnemonic
BIP39 seed
BIP32 master private key hex
Master fingerprint
BIP44 legacy P2PKH account and receive addresses
BIP49 nested SegWit account and receive addresses
BIP84 native SegWit account and receive addresses
Direct P2PKH from the source entropy when valid
Balance and volume checks when available
```

## HD From Input Bits

The `HD From Input Bits` menu supports source experiments such as:

```text
Random entropy
Hex input
Binary input
Decimal input
WIF input
String input through SHA256
Year offset weak seed
Shitty randomness weighted bit experiments
Rabbit Hole SHA256 iteration
Hash-Chain BIP39 Words
Random Bible verse SHA256
BIP39 word browser
```

## HashFun

`HashFun / SHA256 / 11-bit Toys` is available from the main menu with `h`.

It uses the same BIP39 wordlist lookup as the rest of the program.

HashFun includes:

```text
SHA256 hex of string
SHA256 binary of string
First 11 bits of SHA256 string
String to 11-bit value and BIP39 word
Full string hash summary
Compare two strings by SHA256
BIP39 value/index to bits and word
BIP39 word to value/index/bits
HashChain trace from seed string
Browse BIP39 wordlist
```

Important detail: HashFun hashes exactly the typed string with no trailing newline added.

## Hash-Chain BIP39 Words

Hash-Chain BIP39 Words is available in `HD From Input Bits` as option `h`.

The process is:

```text
seed string
  ↓
SHA256(seed) first 11 bits -> raw word 1
  ↓
SHA256(raw word 1) first 11 bits -> raw word 2
  ↓
repeat until 24 raw 11-bit chunks
  ↓
take the first 256 bits as entropy
  ↓
calculate a fresh 8-bit BIP39 checksum
  ↓
valid 24-word phrase
```

The final Summary Combined includes:

```text
HashChain Seed
HashChain Raw 24 Words
HashChain Raw 264 Bits
HashChain Final Checksum 8 Bits
HashChain Valid 24 Words
HashChain Step 01 through HashChain Step 24
```

Each HashChain step shows:

```text
step | input | sha256 | bits11 | value | word
```

The raw 24 words are the direct repeated HashFun output. The final valid 24-word phrase may differ at the last word because the phrase is rebuilt with a real BIP39 checksum.

Example concept:

```text
test
  ↓ SHA256 first 11 bits
panel
  ↓ SHA256 first 11 bits
craft
  ↓ SHA256 first 11 bits
crystal
```

## BIP39 word browser

The BIP39 word browser is available with `b` in several menus. It uses `dialog` when available and falls back to terminal mode.

The browser labels words by actual zero-based BIP39 value:

```text
0000  abandon
0001  ability
...
2047  zoo
```

The column view asks how many columns to use and defaults to `6` if Enter is pressed.

## Shared-source 12 and 24 word reports

Shared 256-bit source mode generates:

```text
24 full
12 LH
12 RH
Direct
```

The 12 word reports are derived from selected 128-bit slices of the shared 256-bit source, while the 24 word report uses the full 256-bit source.

Current 12 RH uses the word-grid aligned slice:

```text
Source256[121:249]
```

## Shared-source reroll

Shared-source reroll uses the 256-bit source plus its 8-bit checksum.

```text
old_full_bip39_bits = old Source256 + old checksum8
new Source256       = old_full_bip39_bits[8:264]
```

Equivalent:

```text
new Source256 = old Source256[8:256] + SHA256(old Source256)[0:8]
```

The Summary Combined view shows `Old 256 Bits` shifted for easier comparison with the current source bits.

## Loop stop on volume toggle

The after-generation summary menu has:

```text
v | Toggle loop stop on volume/history
```

When enabled, auto-reroll stops on balance or volume/history.

When disabled, auto-reroll stops only on balance.

## Suggested install path

Recommended filename:

```text
e-btc.eb
```

Suggested install path:

```bash
/media/e/xusb/user/a-me/bin/e-btc.eb
chmod +x /media/e/xusb/user/a-me/bin/e-btc.eb
e-sync.eb
```

Then answer the sync prompts:

```text
2
y
```

## Disclaimer

This project includes intentionally weak and experimental source modes. They are useful for learning how entropy, hashing, checksum bits, and BIP39 word indexes behave. They are not a recommendation for secure wallet creation.
