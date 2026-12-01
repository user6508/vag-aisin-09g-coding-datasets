# Aisin 09G (VAG) — transmission coding reference

Community reference for coding Aisin 09G (VAG) automatic transmissions: coding formats, bit values, how to calculate and write the value.

> **Warning:** coding affects how the transmission behaves. The data comes from community posts, is not official VAG documentation, and many bit meanings are unverified. Use at your own risk and always save the original coding first.

## Coding format

| ECU type | Format | Example (standard) | Where the value lives |
|----------|--------|--------------------|-----------------------|
| 09G| 7 decimal digits = 3 bytes (24 bit) | `0000072` = hex `000048` | last 2 bytes of the 3 |

## The 16-bit value

It consists of a high byte and a low byte. The decimal value of each bit is fixed, so you can calculate the coding by simply adding the values of the bits you want.

| Byte | Bit | Dec value | Function (community label file) | Verified |
|------|-----|-----------|----------------------------------|----------|
| High | 0 | 256 | Engine braking on downhill active | no |
| High | 1 | 512 | Hide gear number on MFA in "D" | no |
| High | 5 | 8192 | Paddle support (possibly High RPM shift points) | partly |
| Low | 0 | 1 | Paddles work only in manual mode (not in D/S) | yes |
| Low | 2 | 4 | Disable engine braking below 65 km/h | no |
| Low | 3 | 8 | DSP (driving style adaptation) active | no |
| Low | 4 | 16 | Disable Hill Hold | no |
| Low | 6 | 64 | Smooth torque converter lock-up | no |

All other bits are unknown. Do not set them.

## How to calculate

**Method A: add the decimal values**

1. Pick the bits from the table.
2. Add their decimal values. Example: bit 5 (8192) + bit 3 (8) + bit 2 (4) = **8204**.
3. Write the result as 7 digits: `0008204`.

**Method B: convert**

1. Convert the decimal value to hex, 4 digits: `8204` -> `200C`.
2. Split into bytes: high `20`, low `0C`.

Any calculator in programmer mode (or Windows Calculator) works for hex/dec.

## Bit map of known codings

Which bits are set in each known coding. **H** = high byte (Byte 1), **L** = low byte (Byte 2), bit 0 is the least significant (value 1). The bit meanings are in [The 16-bit value](#the-16-bit-value).

| Coding DEC | HEX | H0 | H1 | H2 | H3 | H4 | H5 | H6 | H7 | L0 | L1 | L2 | L3 | L4 | L5 | L6 | L7 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0008 | `0008` |   |   |   |   |   |   |   |   |   |   |   | ✔ |   |   |   |   |
| 0012 | `000C` |   |   |   |   |   |   |   |   |   |   | ✔ | ✔ |   |   |   |   |
| 0072 | `0048` |   |   |   |   |   |   |   |   |   |   |   | ✔ |   |   | ✔ |   |
| 0076 | `004C` |   |   |   |   |   |   |   |   |   |   | ✔ | ✔ |   |   | ✔ |   |
| 0328 | `0148` | ✔ |   |   |   |   |   |   |   |   |   |   | ✔ |   |   | ✔ |   |
| 0840 | `0348` | ✔ | ✔ |   |   |   |   |   |   |   |   |   | ✔ |   |   | ✔ |   |
| 8196 | `2004` |   |   |   |   |   | ✔ |   |   |   |   | ✔ |   |   |   |   |   |
| 8200 | `2008` |   |   |   |   |   | ✔ |   |   |   |   |   | ✔ |   |   |   |   |
| 8201 | `2009` |   |   |   |   |   | ✔ |   |   | ✔ |   |   | ✔ |   |   |   |   |
| 8204 | `200C` |   |   |   |   |   | ✔ |   |   |   |   | ✔ | ✔ |   |   |   |   |
| 8264 | `2048` |   |   |   |   |   | ✔ |   |   |   |   |   | ✔ |   |   | ✔ |   |
| 8268 | `204C` |   |   |   |   |   | ✔ |   |   |   |   | ✔ | ✔ |   |   | ✔ |   |
| 8460 | `210C` | ✔ |   |   |   |   | ✔ |   |   |   |   | ✔ | ✔ |   |   |   |   |
| 8520 | `2148` | ✔ |   |   |   |   | ✔ |   |   |   |   |   | ✔ |   |   | ✔ |   |
| 8524 | `214C` | ✔ |   |   |   |   | ✔ |   |   |   |   | ✔ | ✔ |   |   | ✔ |   |

### Bit masks

A coding is the OR (or the sum) of the masks of the bits you want to set. In the binary form the left group is the high byte (Byte 1), the right group is the low byte (Byte 2), and the rightmost digit is bit 0.

**Mask of each bit**

| Byte | Bit | Dec | HEX mask | Binary mask |
|---|---|---|---|---|
| High | 0 | 256 | `0100` | `00000001 00000000` |
| High | 1 | 512 | `0200` | `00000010 00000000` |
| High | 2 | 1024 | `0400` | `00000100 00000000` |
| High | 3 | 2048 | `0800` | `00001000 00000000` |
| High | 4 | 4096 | `1000` | `00010000 00000000` |
| High | 5 | 8192 | `2000` | `00100000 00000000` |
| High | 6 | 16384 | `4000` | `01000000 00000000` |
| High | 7 | 32768 | `8000` | `10000000 00000000` |
| Low | 0 | 1 | `0001` | `00000000 00000001` |
| Low | 1 | 2 | `0002` | `00000000 00000010` |
| Low | 2 | 4 | `0004` | `00000000 00000100` |
| Low | 3 | 8 | `0008` | `00000000 00001000` |
| Low | 4 | 16 | `0010` | `00000000 00010000` |
| Low | 5 | 32 | `0020` | `00000000 00100000` |
| Low | 6 | 64 | `0040` | `00000000 01000000` |
| Low | 7 | 128 | `0080` | `00000000 10000000` |

**Known codings in binary**

| Coding DEC | HEX | Binary (High Low) |
|---|---|---|
| 0008 | `0008` | `00000000 00001000` |
| 0012 | `000C` | `00000000 00001100` |
| 0072 | `0048` | `00000000 01001000` |
| 0076 | `004C` | `00000000 01001100` |
| 0328 | `0148` | `00000001 01001000` |
| 0840 | `0348` | `00000011 01001000` |
| 8196 | `2004` | `00100000 00000100` |
| 8200 | `2008` | `00100000 00001000` |
| 8201 | `2009` | `00100000 00001001` |
| 8204 | `200C` | `00100000 00001100` |
| 8264 | `2048` | `00100000 01001000` |
| 8268 | `204C` | `00100000 01001100` |
| 8460 | `210C` | `00100001 00001100` |
| 8520 | `2148` | `00100001 01001000` |
| 8524 | `214C` | `00100001 01001100` |

Example: 8204 = `00100000 00001100` = bit H5 (8192) + bit L3 (8) + bit L2 (4).

## Writing the value

- **7-digit coding (3 bytes):** enter the decimal value padded without zeros, e.g. `8204`.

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
| 328 | `0148` | Golf 5K, Tiguan RoW |
| 840 | `0348` | Tiguan NAR |
| 8196 | `2004` | DSP removed. Reported as bad (about 10 l/100 km) |
| 8201 | `2009` | Audi TT 8N |
| 8204 | `200C` | Popular "high revs" coding. Reported as best by two authors |
| 8264 | `2048` | Audi A3 / VW Jetta per VCDS list. Same as 8268 without bit 1.2 |
| 8268 | `204C` | 8204 + smooth lock-up. Softer 1-2 shift |
| 8520 | `2148` | Audi TT RS. **Caused gearbox and pump errors on Rapid 09G927158AL** |

## After writing

1. Reset adaptations in the gearbox - OPTIONAL (adaptation groups 1 (throttle adaptation) and 2(pressure adaptation).
2. Expect aggressive behavior for 3-4 days (about 100 km) until the ECU re-learns.
3. If errors appear, write the original coding back.
