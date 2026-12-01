# Aisin 09G (VAG) — transmission coding reference

Community reference for coding Aisin 09G (VAG) automatic transmissions: coding formats, bit values, how to calculate and write the value.

> **Warning:** coding affects how the transmission behaves. The data comes from community posts (Drive2, VCDS label files), is not official VAG documentation, and many bit meanings are unverified. Use at your own risk and always save the original coding first.

## Two coding formats

| ECU type | Format | Example (standard) | Where the value lives |
|----------|--------|--------------------|-----------------------|
| Older 09G (e.g. 09G 927 750) | 7 decimal digits = 3 bytes (24 bit) | `0000072` = hex `000048` | last 2 bytes of the 3 |
| 2015-2016+ (09G 927 749xx, 09G 927 158AL) | 20 bytes = 40 hex digits | `010100000C000000000000000000000000000000` | bytes 3-4 (hex digits 7-10) |

Both formats carry the **same 16-bit value**. Only its location differs.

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

## Writing the value

- **7-digit coding (3 bytes):** enter the decimal value padded with zeros, e.g. `0008204`.
- **20-byte coding:** keep `010100` at the start and the zeros at the end, and **write the value as HEX** in digits 7-10:

```
010100 200C 000000000000000000000000000000
       ^^^^ 16-bit value in HEX (8204 dec)
```

> **Common mistake:** do not copy the decimal digits into the 20-byte string. `0008520` is decimal, so writing `000852000C...` is wrong. The correct hex for 8520 is `2148`.

The prefix differs by engine (`010100` for most, `010200` for 1.4/1.8 TFSI, `010500` for 1.6 CPDA, per a Skoda manual). Always keep the prefix and trailing zeros from your car's current coding and change only digits 7-10.

## Known codings

| Dec | Hex (16-bit) | Active bits | 20-byte example | Notes |
|-----|--------------|-------------|-----------------|-------|
| 8 | `0008` | 1.3 | `0101000008...` | Audi A3 8P, Octavia 1Z (pre-2005), Touran (pre-2005) |
| 12 | `000C` | 1.2, 1.3 | `010100000C...` | Skoda Rapid 2016+ factory |
| 72 | `0048` | 1.3, 1.6 | `0101000048...` | Octavia 1Z (2006+), Golf 5M, Passat, Polo 9N |
| 328 | `0148` | 0.0, 1.3, 1.6 | `0101000148...` | Golf 5K, Tiguan RoW |
| 840 | `0348` | 0.0, 0.1, 1.3, 1.6 | `0101000348...` | Tiguan NAR |
| 8196 | `2004` | 0.5, 1.2 | `0101002004...` | DSP removed. Reported as bad (about 10 l/100 km) |
| 8201 | `2009` | 0.5, 1.0, 1.3 | `0101002009...` | Audi TT 8N |
| 8204 | `200C` | 0.5, 1.2, 1.3 | `010100200C...` | Popular "high revs" coding. Reported as best by two authors |
| 8264 | `2048` | 0.5, 1.3, 1.6 | `0101002048...` | Audi A3 / VW Jetta per VCDS list. Same as 8268 without bit 1.2 |
| 8268 | `204C` | 0.5, 1.2, 1.3, 1.6 | `010100204C...` | 8204 + smooth lock-up. Softer 1-2 shift |
| 8520 | `2148` | 0.0, 0.5, 1.3, 1.6 | `0101002148...` | Audi TT RS. **Caused gearbox and pump errors on Rapid 09G927158AL** |

Application notes come from the VCDS "Coding Help" list and the posts below. Active bits were decoded from the hex value with the bit table above.

## After writing

1. Reset adaptations in the gearbox (adaptation groups 1 and 2).
2. Expect aggressive behavior for 3-4 days (about 100 km) until the ECU re-learns.
3. If errors appear, write the original coding back.

## Sources

- [Part 1: calculator and LCode](https://www.drive2.ru/l/510735521681507035/)
- [Part 2: long coding in VCDS](https://www.drive2.ru/l/512637401919651996/)
- [20-byte coding on Skoda Rapid](https://www.drive2.ru/l/556884223722522570/)
