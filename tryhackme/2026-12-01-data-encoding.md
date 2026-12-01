# Data Encoding

2026-12-01 · TryHackMe · Pre Security

## What I learned

Representation is how data is stored as bits and numbers. Encoding is the agreed mapping between those numbers and characters, for example which number means "A". If text is written with one encoding and read with another, it turns into gibberish.

## ASCII

ASCII is a 7-bit table of 128 characters: English letters, digits, punctuation and control characters such as newline. My name in ASCII:

```
text      J    u    h    o
hex       4a   75   68   6f
decimal   74   117  104  111
```

The ring of hex bytes around the planet in my GitHub profile banner spells my name this way.

ASCII has no room for letters like ä and ö. Extended 8-bit encodings such as ISO-8859-1 used the extra 128 values for European letters, but each region had its own table, so the same byte could mean different letters.

## Unicode and UTF

Unicode gives every character in every writing system its own number, a code point, written like U+00E4 for ä. UTF-8, UTF-16 and UTF-32 are different ways to store that number as bytes:

```
character   code point   UTF-8    UTF-16   UTF-32
A           U+0041       41       00 41    00 00 00 41
ä           U+00E4       c3 a4    00 e4    00 00 00 e4
```

- UTF-8 uses 1–4 bytes. ASCII characters stay one byte, so old ASCII text is also valid UTF-8. It is the default on the web.
- UTF-16 uses 2 or 4 bytes, and UTF-32 always uses 4.
- Emoji have code points far beyond the old ranges, so they need the longest byte sequences.

## Gibberish (mojibake)

When UTF-8 bytes are read as ISO-8859-1, every byte becomes a character of its own. The two bytes of ä (c3 a4) show up as Ã¤:

```
written as UTF-8:     Hyvää päivää
read as ISO-8859-1:   HyvÃ¤Ã¤ pÃ¤ivÃ¤Ã¤
```

## Why it matters for pentesting

- A security filter may check text in one encoding while the server decodes it in another, so a payload slips past. Input has to be decoded first and checked after.
- Look-alike characters from other scripts, such as Cyrillic а instead of Latin a, can fake domain names and usernames.
- The header `Content-Type: text/html; charset=utf-8` tells the browser which encoding to use. My headercheck tool sees it in every response.
- Encoding is not encryption: anyone can decode it.

## Next

Python: Simple Demo.
