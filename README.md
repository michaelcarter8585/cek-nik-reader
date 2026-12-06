# Cek NIK Reader

A small reference project that explains how the 16-digit Indonesian NIK (Nomor Induk Kependudukan) on a KTP is built. The free online version of this tool runs at [Cek NIK Online](https://ceknik.org/), where you can read a NIK directly in your browser.

## How a NIK is structured

| Digits | Meaning | Example |
|---|---|---|
| 1-2 | Province code | 32 = Jawa Barat |
| 3-4 | Regency or city code | 3273 = Kota Bandung |
| 5-6 | District (kecamatan) code | 327301 |
| 7-12 | Birth date as DDMMYY | 150890 = 15 Aug 1990 |
| 13-16 | Serial number | 0001 |

For women, 40 is added to the day of birth. So a NIK with 55 in digits 7-8 belongs to a woman born on the 15th.

## Privacy first

The reader only decodes the pattern of the number. It does not connect to Dukcapil, does not tell you who owns a NIK, and does not send the number to any server. To confirm official population data, use the Dukcapil channels of the Indonesian government.

## Links

Live tool and guides in Bahasa Indonesia: https://ceknik.org/
