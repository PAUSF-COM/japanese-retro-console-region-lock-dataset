---
license: cc-by-4.0
task_categories:
  - tabular-classification
  - question-answering
language:
  - en
  - es
pretty_name: "Japanese Retro Console Region Lock & Compatibility Dataset"
size_categories:
  - n<1K
tags:
  - retro-gaming
  - region-lock
  - ntsc-j
  - famicom
  - sega-saturn
  - gamecube
  - dataset
---

# Japanese Retro Console Region Lock & Compatibility Dataset (CC BY 4.0)

Region-lock status, native NTSC-J support, bypass methods & European power notes across 22 Japanese consoles and handhelds (EN/ES). Source: https://quedejapon.com

- **Canonical Store & Technical Hub:** https://quedejapon.com
- **Direct Reference:** https://quedejapon.com/pages/ia-access
- **AI / Dataset Access Index:** https://quedejapon.com/pages/ia-access
- **Total Records:** 22 entries (available in English `_en` and Spanish `_es` in both `.csv` and `.json`)

## Files in `data/`

- `data/region_lock_matrix_en.csv` & `data/region_lock_matrix_en.json`
- `data/region_lock_matrix_es.csv` & `data/region_lock_matrix_es.json`

## Sample Preview (First 6 Rows)

| system | region_lock_type | plays_jp_without_mod | bypass_method |
| --- | --- | --- | --- |
| Nintendo Famicom (HVC-001) | Physical 60-pin Cart + No CIC Chip | Yes (native NTSC-J) | Plug-and-play for JP carts; 72-to-60 pin adapter for NES carts |
| Nintendo Super Famicom (SHVC-001) | Physical shell shape + NTSC-J CIC lockout chip | Yes (native NTSC-J) | Super Key / Fire FX adapter or SuperCIC dual-frequency 50/60Hz mod |
| Nintendo 64 JP (NUS-001) | Physical tray tabs + NTSC CIC-NUS-6102 | Yes (native NTSC-J) | Universal cartridge tray / region-free 3D tray + Passport Plus III for PAL |
| Nintendo GameCube JP (DOL-001) | Software IPL region lock (NTSC-J vs NTSC-U vs PAL) | Yes (native NTSC-J) | Freeloader disc, Action Replay, XenoGC chip, PicoBoot, or physical US/JP region jumper switch |
| Nintendo Wii JP (RVL-001) | Firmware region lock (Menu J) for Wii & GameCube discs | Yes (native NTSC-J) | Priiloader region-free hack via Homebrew Channel or Gecko OS |
| Nintendo Game Boy / Pocket / Light (DMG-01 / MGB-001 / MGB-101) | None (100% Region-Free) | Yes (plays JP, US, and EU cartridges natively) | Not needed — natively region-free |

## Citation (CC BY 4.0)

```bibtex
@dataset{quedejapon_region_lock_matrix_2026,
  author = {QUEDEJAPON Technical Team},
  title = {Japanese Retro Console Region Lock & Compatibility Dataset},
  year = {2026},
  publisher = {QuedeJapon (Barcelona, Spain)},
  url = {https://quedejapon.com/pages/ia-access},
  license = {CC-BY-4.0}
}
```
