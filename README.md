# Aisin 09G (VAG) — transmission coding reference

Community reference for coding Aisin 09G (VAG) automatic transmissions: coding formats, bit values, how to calculate and write the value.

> **Warning:** coding affects how the transmission behaves. The data comes from community posts, is not official VAG documentation, and many bit meanings are unverified. Use at your own risk and always save the original coding first.

## Coding format

| ECU type | Format | Example (standard) | Where the value lives |
|----------|--------|--------------------|-----------------------|
| 09G (e.g. 09G 927 750xx) | 7 decimal digits = 3 bytes (24 bit) | `0000072` = hex `000048` | last 2 bytes of the 3 |
| 09G, early version (e.g. 09G 927 749 A) | 6 HEX digits = 3 bytes (24 bit) | `000048` (= `0000072` in the 7-digit format) | last 2 bytes of the 3 |
| 09G, newer (20-byte coding) | 20 bytes in HEX | `010100 200C 000…` | bytes 4-5 (digits 7-10), see [Writing the value](#writing-the-value) |

The 6-digit HEX coding is the same value as the 7-digit decimal one, just written in hex (e.g. factory `000348` = `0000840`). The 7-digit decimal values must not be entered into 20-byte units.

## The 16-bit value

It consists of a high byte and a low byte. The decimal value of each bit is fixed, so you can calculate the coding by simply adding the values of the bits you want.

Byte 1 = high byte (H), Byte 2 = low byte (L); bit 0 is the least significant (value 1). Drive2 posts count bytes from 0 and VCDS shows them as "Bytes 01 and 02".

| Byte | Bit | Dec value | Function (community label file) |
|------|-----|-----------|----------------------------------|
| High | 0 | 256 | Engine braking on downhill active |
| High | 1 | 512 | Hide gear number on MFA in "D" |
| High | 5 | 8192 | Paddle support / shift hint (in practice higher shift RPM, unconfirmed) |
| Low | 0 | 1 | Paddles work only in manual mode (not in D/S) |
| Low | 2 | 4 | Disable engine braking below 65 km/h |
| Low | 3 | 8 | DSP (driving style adaptation) active |
| Low | 4 | 16 | Disable Hill Hold |
| Low | 6 | 64 | Smooth torque converter lock-up |

All other bits are unknown. Do not set them.

## How to calculate

**Method A: add the decimal values**

1. Pick the bits from the table.
2. Add their decimal values. Example: H5 (8192) + L3 (8) + L2 (4) = **8204**.
3. Write the result as 7 digits: `0008204`.

**Method B: convert**

1. Convert the decimal value to hex, 4 digits: `8204` -> `200C`.
2. Split into bytes: high `20`, low `0C`.

Any calculator in programmer mode (or Windows Calculator) works for hex/dec.

## Bit map of known codings

Which bits are set in each known coding. **H** = high byte (Byte 1), **L** = low byte (Byte 2), bit 0 is the least significant (value 1). The bit meanings are in [The 16-bit value](#the-16-bit-value).

| Coding DEC | HEX | Binary (High Low) | H0 | H1 | H2 | H3 | H4 | H5 | H6 | H7 | L0 | L1 | L2 | L3 | L4 | L5 | L6 | L7 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0008 | `0008` | `00000000 00001000` |   |   |   |   |   |   |   |   |   |   |   | ✔ |   |   |   |   |
| 0012 | `000C` | `00000000 00001100` |   |   |   |   |   |   |   |   |   |   | ✔ | ✔ |   |   |   |   |
| 0072 | `0048` | `00000000 01001000` |   |   |   |   |   |   |   |   |   |   |   | ✔ |   |   | ✔ |   |
| 0076 | `004C` | `00000000 01001100` |   |   |   |   |   |   |   |   |   |   | ✔ | ✔ |   |   | ✔ |   |
| 0328 | `0148` | `00000001 01001000` | ✔ |   |   |   |   |   |   |   |   |   |   | ✔ |   |   | ✔ |   |
| 0840 | `0348` | `00000011 01001000` | ✔ | ✔ |   |   |   |   |   |   |   |   |   | ✔ |   |   | ✔ |   |
| 8196 | `2004` | `00100000 00000100` |   |   |   |   |   | ✔ |   |   |   |   | ✔ |   |   |   |   |   |
| 8200 | `2008` | `00100000 00001000` |   |   |   |   |   | ✔ |   |   |   |   |   | ✔ |   |   |   |   |
| 8201 | `2009` | `00100000 00001001` |   |   |   |   |   | ✔ |   |   | ✔ |   |   | ✔ |   |   |   |   |
| 8204 | `200C` | `00100000 00001100` |   |   |   |   |   | ✔ |   |   |   |   | ✔ | ✔ |   |   |   |   |
| 8264 | `2048` | `00100000 01001000` |   |   |   |   |   | ✔ |   |   |   |   |   | ✔ |   |   | ✔ |   |
| 8268 | `204C` | `00100000 01001100` |   |   |   |   |   | ✔ |   |   |   |   | ✔ | ✔ |   |   | ✔ |   |
| 8460 | `210C` | `00100001 00001100` | ✔ |   |   |   |   | ✔ |   |   |   |   | ✔ | ✔ |   |   |   |   |
| 8520 | `2148` | `00100001 01001000` | ✔ |   |   |   |   | ✔ |   |   |   |   |   | ✔ |   |   | ✔ |   |
| 8524 | `214C` | `00100001 01001100` | ✔ |   |   |   |   | ✔ |   |   |   |   | ✔ | ✔ |   |   | ✔ |   |

## Writing the value

- **7-digit coding (3 bytes):** enter the decimal value padded to 7 digits, e.g. `0008204`.
- **6-digit HEX coding (early 09G 927 749):** enter the 16-bit value in HEX after `00`, e.g. `00 20 0C` (= 8204). Factory value of 09G 927 749 A: `00 03 48`.
- **20-byte coding:** write the 16-bit value in **HEX** into digits 7–10 (not decimal), e.g. `200C`.

```
010100 200C 000000000000000000000000000000
       ^^^^ 16-bit value in HEX (8204 dec)
```

## Known codings

| Dec | Hex (16-bit) | Notes |
|-----|--------------|-------|
| 8 | `0008` | Audi A3 8P, Octavia 1Z (pre-2005), Touran (pre-2005) |
| 12 | `000C` | Skoda Rapid 2016+ factory |
| 72 | `0048` | Octavia 1Z (2006+), Golf 5M, Passat, Polo 9N |
| 76 | `004C` | Untested, no confirmed use |
| 328 | `0148` | Golf 5K, Tiguan RoW |
| 840 | `0348` | Tiguan NAR |
| 8196 | `2004` | DSP removed. |
| 8200 | `2008` | Mentioned as an Audi TT variant next to 8201 |
| 8201 | `2009` | Audi TT 8N |
| 8204 | `200C` | Popular coding. |
| 8264 | `2048` | Audi A3 / VW Jetta (vwcoding.ru). Same as 8268 without bit L2 (value 4) |
| 8268 | `204C` | 8204 + smooth lock-up. Softer 1-2 shift |
| 8460 | `210C` | Unverified, seen in a forum snippet only |
| 8520 | `2148` | Tiguan 2013+ (newer HW/SW). **Caused gearbox and pump errors on Rapid 09G927158AL** |
| 8524 | `214C` | Experimental ("Full Assistance Edition" on vwcoding.ru), unverified |

## After writing

1. Reset adaptations in the gearbox (adaptation groups 1 and 2) - recommended.
2. Expect aggressive behavior for 3-4 days (about 100 km) until the ECU re-learns.
3. If errors appear, write the original coding back.
