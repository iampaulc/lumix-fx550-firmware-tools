# Panasonic Lumix DMC-FX550 / DMC-FX580 - Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, decryption, re-signing, and full **Ghidra MN103S C decompilation (7 190 functions / 313 216 lines of C)** for the **Panasonic Lumix DMC-FX550 / DMC-FX580** (Venus Engine V (MN103S / AM33), uITRON RTOS), powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **UPD Mode 2 Encryption Verified Bit-for-Bit**:
  - Stream cipher: **MT19937** + plaintext bit-parity index skip (same master key across 18 verified Lumix models).
  - MD5 verified (`@0x040`): `2e141c7a7a155c6d23d847c0b6d0ccef`.
  - Roundtrip verified: `SHA-256 = 05cf055c3305e117e3cc2091e4c627a4d732d5ef5407adfb7de0938cba7149bc`.
- **Full C Decompilation Included (`decompiled/fx550_program_all.c`)**:
  - `01_program.bin` mapped at exact SDRAM execution base **`0x77900000`** (`mn10300:LE:32:default`).
  - **7 190 functions** decompiled (**99.99% clean**, **313 216 lines of C**, ~7.62 MB) + searchable index (`decompiled/functions_index.txt`).
- **All 13 Partitions Extracted (`decrypted_partitions/`)**.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/fx550_program_all.c` | Full Ghidra 12.2 C decompilation of `01_program.bin` (`@0x77900000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all discovered functions |
| `decrypted_partitions/` | All 13 extracted partitions + `partitions.json` |
| `FX550110.bin` / `FX550110_DECRYPTED.bin` | Official & decrypted v1.10 firmware images |
| `FX550_MODDING_BLUEPRINT.md` | Partition table, SDRAM base, service files, RAW/AVCHD & OSD targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs info FX550110.bin
node lumix_fw_tool.mjs decrypt FX550110.bin FX550110_DECRYPTED.bin
node lumix_fw_tool.mjs scan FX550110_DECRYPTED.bin
node lumix_fw_tool.mjs unpack FX550110_DECRYPTED.bin decrypted_partitions
node lumix_fw_tool.mjs repack FX550110_DECRYPTED.bin decrypted_partitions FX550_MOD_DEC.bin
node lumix_fw_tool.mjs encrypt FX550_MOD_DEC.bin FX550_CUSTOM.bin --version 9.99
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/01_program.bin fx550_program.elf auto
```
