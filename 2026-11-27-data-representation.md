# Data Representation

2026-11-27 · TryHackMe · Pre Security

## What I learned

How a computer represents colors and numbers with bits, and how to convert between decimal, binary and hexadecimal.

## Colors

A pixel mixes red, green and blue. With one bit per color there are 2³ = 8 colors: 000 is black, 001 is blue and 111 is white. Real colors use 8 bits per channel, 24 bits in total, which is why a color code has six hex digits.

The dark background of my CV page, `#15191C`:

```
          R          G          B
hex       15         19         1C
decimal   21         25         28
binary    00010101   00011001   00011100
```

## Numbers

- Decimal is base 10, binary is base 2 and hexadecimal is base 16 (digits 0–9 and A–F).
- One hex digit is exactly four bits, so binary becomes hex by splitting it into groups of four:

```
decimal   2026
binary    0111 1110 1010
hex          7    E    A   = 7EA
```

- Hex to decimal: multiply each digit by a power of 16. 7EA = 7 × 256 + 14 × 16 + 10 = 2026.

## Why it matters for pentesting

Hex is everywhere in security work: hex dumps of files and network traffic, memory addresses and hashes. The banner of this repository is a hex dump of a notes file: each byte is two hex digits, and the right column shows the same bytes as text.

## Next

Data Encoding: how numbers become text (ASCII, Unicode, UTF-8).
