# Panasonic Lumix DMC-FX550 - Reverse Engineering & Modding Blueprint

- **Firmware**: `FX550110.bin` (v1.10, 10028544 bytes)
- **MD5 (@0x040)**: `2e141c7a7a155c6d23d847c0b6d0ccef` (verified)
- **SHA-256 roundtrip**: `05cf055c3305e117e3cc2091e4c627a4d732d5ef5407adfb7de0938cba7149bc`
- **SDRAM VMA**: `0x77900000`
- **Ghidra 12.2 C**: **7 190 functions** (99.99% clean, 313 216 lines, 7.62 MB)

## Partitions (13)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `boot` | `0x600` | `0x4000` (16 KB) | `0x00000000` |
| `01` | `program` | `0x4600` | `0x480000` (4608 KB) | `0x00010000` |
| `02` | `storage` | `0x484600` | `0x0` (0 KB) | `0x00600000` |
| `03` | `eep_ow_a` | `0x484600` | `0x2000` (8 KB) | `0x00600000` |
| `04` | `eep_ow_b` | `0x486600` | `0x2000` (8 KB) | `0x00604000` |
| `05` | `eep_adj` | `0x488600` | `0x3000` (12 KB) | `0x00608000` |
| `06` | `eep_fix` | `0x48b600` | `0x5000` (20 KB) | `0x0060b000` |
| `07` | `history` | `0x490600` | `0x10000` (64 KB) | `0x00610000` |
| `08` | `osdover` | `0x4a0600` | `0x240000` (2304 KB) | `0x00620000` |
| `09` | `osddata` | `0x6e0600` | `0x280000` (2560 KB) | `0x00860000` |
| `10` | `ninsho_demo` | `0x960600` | `0x10000` (64 KB) | `0x0110c000` |
| `11` | `ninsho_fc1` | `0x970600` | `0x4000` (16 KB) | `0x0111c000` |
| `12` | `ninsho_fc2` | `0x974600` | `0x1c000` (112 KB) | `0x01120000` |

## X-Ray Scan

```text
=== LUMIX FIRMWARE X-RAY: FX550 v1.10 ===
Partitions: 13
Program VMA (detected): 0x77900000
Free Code Cave (0xFF) : 0x44f32c..0x47ffff (195.2 KB)
  DMC-          -> 0xff10:"DMC-FX550"
  .upd          -> 0x2512eb:"A:\\FX550e.upd", 0x2512f8:"A:\\FX550.upd"
  .AHX          -> 0x25ffea:"w\\FX550.AHX", 0x25fff6:"\\FX550E.AHX"
  FIRMWARE.BIN  -> 0x2c86a1:"B:\\FIRMWARE.BIN", 0x2c86b1:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x2c8683:"B:\\ROMDATA.BIN", 0x2c8692:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x2c853f:"B:\\SETUP.ADJ", 0x2c854d:"A:\\SETUP.ADJ", 0x2c8667:"wB:\\SETUP.ADJ"
  .RW2          -> 0x2c8836:".RW2", 0x2ca56c:".RW2"
  .RAW          -> 0x2c883c:".RAW", 0x2ca566:".RAW"
OSD Magic / Battery   : 0x12345678 / lockout @ 0xb6ef4
```
