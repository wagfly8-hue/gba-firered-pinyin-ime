# Reusable GBA Pokémon FireRed (BPRE) Chinese Pinyin IME Module

Location: `assets/pinyin_ime_bpre/`

A self-contained, battle-tested **Solution A (Page 3)** offline Chinese Pinyin IME for Pokémon FireRed (`BPRE` 1.0) and `pokefirered` ROM hacks, verified end-to-end on real GBA emulator execution.

## Key BPRE-Specific Architecture Notes

- **4-Page NamingScreen Cycle**: `拼音 (default, curPage=3) → 符号 (0) → 大写 (1) → 小写 (2) → 拼音 (3)` via `SELECT` or `R` (when Pinyin buffer is empty).
- **Zero Hardcoded EWRAM**: Expands `sNamingScreen` allocation `0x1E40 → 0x1EA0` (+`0x60` bytes; patches `movs r0, #0xF2; lsls r0, #5` to `#0xF5` on vanilla BPRE, or word literal on decomp hacks) and zero-initializes on `NamingScreen_Init`.
- **Universal 2-Byte Hanzi Lead-Byte Support**: Auto-detects `HANZI_HI_MIN..HANZI_HI_MAX` from `--charmap` (works out of the box with both `pokeFRLG` `.tbl` `0x01..0x1E` and custom `0x87..0x9F` `charmap.json`!).
- **BPRE Struct & Engine Differences Handled**:
  - `gWindows` stride = 12 bytes (`(winId * 3) << 2`) for `DrawPinyinSeparator`.
  - `struct Subsprite` = 4 bytes (`s8 x, s8 y, u16 bitfield`) for 32×16 Chinese page-swap text labels.
  - `AddTextPrinterParameterized` uses `FONT_NORMAL` (`fontId = 2`) for name entry rendering.
  - Pure Thumb division loops for key grid & candidate paging (zero `libgcc` `__udivsi3` dependency).

## Quick Start for Any BPRE / FireRed Project

### Step 1: Auto-locate ROM/RAM Addresses
```bash
python assets/pinyin_ime_bpre/locate_bpre_ime_addrs.py \
    --ref-rom <verified_bpre_ref.gba> \
    --ref-config assets/pinyin_ime_bpre/examples/bpre_1.0_vanilla.json \
    --target-rom original/target_bpre.gba \
    --free-space 0x09F00000 \
    -o patch/ime_config_bpre.json
```

### Step 2: Build IME Assets & Generate `naming_pinyin_bpre.asm`
```bash
python assets/pinyin_ime_bpre/build_pinyin_ime_bpre.py \
    --rom original/target_bpre.gba \
    --charmap tables/charmap.tbl \
    --config patch/ime_config_bpre.json \
    --out-dir font \
    --out-asm patch/naming_pinyin_bpre.asm \
    --asset-dir font
```

### Step 3: Include in Your Master ARMIPS Patch
Add one line before `.close`:
```asm
.include "patch/naming_pinyin_bpre.asm"
```
Assemble with `armips.exe` and verify in an emulator.
