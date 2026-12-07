# Leica Q (Typ 116) — `Q116_31_.quf` Firmware Analysis

## File Overview
- **Filename**: `Q116_31_.quf`
- **Size**: `51,569,664` bytes (`0x0312e400`, ~49.18 MB)
- **Codename**: `CAYMN` (Cayman)
- **Format**: Panasonic-OEM `UPD\x00` container, outer-obfuscated with **bitwise NOT (`XOR 0xFF`)**.

## Outer Layer & Header Structure (`XOR 0xFF`)
Every byte of `Q116_31_.quf` is inverted (`byte ^ 0xFF`). After `XOR 0xFF`:
- **`0x0000`–`0x01FF` (512 bytes)**: Outer `UPD\x00` header:
  - `0x0000`: Magic `UPD\x00` (`55 50 44 00`)
  - `0x0004`: `0x00000200` (header/version field)
  - `0x0008`: `0x00000200`
  - `0x000C`: Model codename `CAYMN` (`43 41 59 4d 4e`)
  - `0x001C`: `16 03 16 03 04 00 00 00` (version/date fields)
  - `0x0038`: Payload offset `0x00000200` (512)
  - `0x003C`: Payload size `0x0312e200` (`51,569,152` bytes; `512 + 51,569,152 = 51,569,664` exact file size)
  - `0x0040`: `0x785a43b5` (LE) — **exact `CRC32` of `XOR 0xFF` payload (`0x0200..EOF`)**
- **`0x0200`–`0x029F` (160 bytes)**:
  - `0x0200`: `"leica"` (32-byte null-padded string)
  - `0x0220`–`0x025F`: 64-byte signature/hash/key block
  - `0x0260`–`0x029F`: zero-padded
- **`0x02A0`–`0x02DF` (64 bytes)**: Duplicate `UPD\x00` / `CAYMN` header block.

## Partition Table (`0x02E0`+)
- **`0x02E0`–`0x02EB` (12 bytes)**: `base_off = 0x00000a00` (2560), `total_sz = 0x0312d800` (`51,566,592`), `count = 22` partitions.
- **`0x02EC`–...**: 22 entries × `0x5c` (92) bytes each:
  - `0x00..0x0B`: Partition name (12-byte ASCII, null-padded)
  - `0x0C..0x0F`: File offset (`LE u32`)
  - `0x10..0x13`: Partition size (`LE u32`)
  - `0x14..0x17`: Flash/memory address (`LE u32`)
  - `0x18..0x1B`: Flags (`0x03` = write/flash, `0x02` = skip/erase)
  - `0x1C..0x3B`: Expected `SHA-256` (32 bytes)

| # | Name | Offset | Size | Flash Addr | Flag |
|---|---|---|---|---|---|
| 0 | `loader1` | `0x00000a00` | `0x00001000` (4 KB) | `0x00000000` | `0x03` |
| 1 | `loader2` | `0x00001a00` | `0x00008000` (32 KB) | `0x00001000` | `0x03` |
| 2 | `loader3` | `0x00009a00` | `0x0000a000` (40 KB) | `0x00009000` | `0x03` |
| 3 | `program` | `0x00013a00` | `0x00800000` (8 MB) | `0x00080000` | `0x03` |
| 4 | `storage` | `0x00813a00` | `0x00000000` (0 B) | `0x00960000` | `0x02` |
| 5 | `postboot1` | `0x00813a00` | `0x00740000` (7.25 MB) | `0x00960000` | `0x03` |
| 6 | `postboot2` | `0x00f53a00` | `0x00620000` (6.125 MB) | `0x010a0000` | `0x03` |
| 7 | `postboot3` | `0x01573a00` | `0x00020000` (128 KB) | `0x016c0000` | `0x03` |
| 8 | `postboot4` | `0x01593a00` | `0x00020000` (128 KB) | `0x016e0000` | `0x03` |
| 9 | `postboot5` | `0x015b3a00` | `0x001a0000` (1.625 MB) | `0x01700000` | `0x03` |
| 10 | `dram_sleep` | `0x01753a00` | `0x00001800` (6 KB) | `0x018a0000` | `0x03` |
| 11 | `eep_ow_a` | `0x01755200` | `0x00004800` (18 KB) | `0x018c0000` | `0x03` |
| 12 | `eep_ow_b` | `0x01759a00` | `0x00004800` (18 KB) | `0x018e0000` | `0x03` |
| 13 | `eep_adjfix` | `0x0175e200` | `0x0000c000` (48 KB) | `0x01900000` | `0x03` |
| 14 | `history` | `0x0176a200` | `0x00040000` (256 KB) | `0x01920000` | `0x02` |
| 15 | `music` | `0x017aa200` | `0x00360000` (3.375 MB) | `0x01960000` | `0x03` |
| 16 | `osdover` | `0x01b0a200` | `0x00700000` (7 MB) | `0x01cc0000` | `0x03` |
| 17 | `osddata` | `0x0220a200` | `0x00700000` (7 MB) | `0x023c0000` | `0x03` |
| 18 | `koutei_kao` | `0x0290a200` | `0x0001c000` (112 KB) | `0x02c40000` | `0x03` |
| 19 | `eep_net_a` | `0x02926200` | `0x00004000` (16 KB) | `0x02c60000` | `0x02` |
| 20 | `eep_net_b` | `0x0292a200` | `0x00004000` (16 KB) | `0x02c80000` | `0x02` |
| 21 | `welcom_fs` | `0x0292e200` | `0x00800000` (8 MB) | `0x02ce0000` | `0x03` |

## Encryption & Extraction Status
- **Entropy**: `7.9996–7.9998 bits/byte` across `program`, `postboot*`, `osdover`, etc.
- **SHA-256 verification**: Only 2/22 partitions match their table SHA-256 after `XOR 0xFF` (`storage` which is 0 bytes, and one other blank/unencrypted region). The remaining partitions are **encrypted** (the stored SHA-256 is the plaintext hash).
- **Toolkit feasibility (`lumix-upd-toolkit/brands/leica.mjs`)**:
  - A **container parser / header & partition-table inspector** (and raw encrypted partition extractor) **can** be added immediately to `leica.mjs` using `XOR 0xFF` + `UPD\x00` parsing + `CRC32` verification.
  - **Plaintext decryption** of `program` / `postboot*` / `osd*` requires the `CAYMN` AES/cipher key (not present in the `.quf` container itself).
