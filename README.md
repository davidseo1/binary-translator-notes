# Binary translator notes

Short notes on how text becomes binary: ASCII, UTF-8 bytes, and why one character can take four bytes.

| Character | Code point | Binary (UTF-8) | Bytes |
| --- | --- | --- | --- |
| A | 65 | 01000001 | 1 |
| a | 97 | 01100001 | 1 |
| é | 233 | 11000011 10101001 | 2 |
| 😀 | 128512 | 11110000 10011111 10011000 10000000 | 4 |

Upper and lower case letters differ by exactly one bit, worth 32.

## Decode one by hand

`01000011 01100001 01110100`

The three bytes are 67, 97 and 116, which spell "Cat".

## Tool

You can check any of these with our free [binary translator](https://thebinarytranslators.com/), which shows each byte separately.
