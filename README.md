# GBA Pokémon FireRed (BPRE) Chinese Pinyin IME

一个自包含、可复用的 **GBA 宝可梦火红（`BPRE` 1.0 / `pokefirered`）离线中文拼音输入法模块**（方案 A：命名界面第 4 页 / Page 3），基于 ARMIPS 汇编补丁实现，无第三方 Python 依赖，已通过 GBA 模拟器端到端实机验证。

## 核心特性

- **原生 4 页命名键盘循环**：`拼音（默认） → 符号 → 大写 → 小写 → 拼音`，按 `SELECT` 或 `R`（拼音缓冲为空时）切换。
- **离线前缀检索词库（`pinyin_dict.bin`）**：约 406 个拼音音节、支持全部国标双字节常用汉字，支持结合项目译文词频 + 宝可梦/训练家高频起名汉字排序；`L` / `R` 键翻页（每页 6 个候选汉字）。
- **兼容所有火红双字节字库码表**：同时支持 `.tbl`（如 `pokeFRLG` 的 `0x01..0x1E` 双字节区）与 `charmap.json`（如 `0x87..0x9F` 扩展双字节区），构建时自动检测 `HANZI_HI_MIN..HANZI_HI_MAX` 与 `拼`/`音`/`退` 编码，彻底杜绝码表漂移。
- **零硬编码 EWRAM 冲突**：自动扩展 `sNamingScreen` 分配空间 `0x1E40 → 0x1EA0`（+`0x60` 字节，兼容原版 Thumb 立即数与 decomp 字面量池两种编译形式），并在进入命名界面时清零初始化。
- **完整双字节汉字编辑与变宽下划线**：
  - 在 `maxChars` 限制内安全插入双字节汉字，顶部名称栏变宽渲染（汉字 +12px / 单字节 +8px）。
  - `B` / `退` 优先退格拼音字母，缓冲区为空时完整删除 2 字节汉字，不留半字乱码。
  - 下划线精灵自动按视觉宽度对齐，并在双字节第二字节处隐藏。
- **原版风格中文胶囊按钮**：保留火红右侧 `退格` / `确定` / 页面切换胶囊样式，适配 BPRE 4 字节 `Subsprite` 结构与 12 字节 `gWindows` 结构，内置 9×9 点阵字形（Fusion Pixel 10px 风格）。
- **跨改版自动定位地址**：提供 `locate_bpre_ime_addrs.py`，支持 `0x00` 与 `0xFF` 空闲区检测，可自动定位目标 `BPRE` ROM 中的 68 个 Hook / 表 / 精灵 / Tilemap / RAM 地址。

## 目录结构

```text
gba-firered-pinyin-ime/
├── build_pinyin_ime_bpre.py       # 生成离线拼音词库、8 个中文按钮精灵和 naming_pinyin_bpre.asm
├── locate_bpre_ime_addrs.py       # 自动定位目标 BPRE ROM 的 68 个符号地址
├── naming_pinyin_bpre.asm.tmpl    # 火红 BPRE ARMIPS 汇编补丁模板
├── examples/
│   └── bpre_1.0_vanilla.json      # 标准火红 1.0 (BPRE) 参考符号配置
├── docs/
│   └── pinyin-ime-bpre.md         # 英文技术参考文档
├── LICENSE
└── README.md
```

## 环境要求

- **Python 3.10+**（仅使用标准库，无需 `pip install`）
- **ARMIPS**（用于将生成的 `naming_pinyin_bpre.asm` 汇编注入 GBA ROM）
- **拼音码表文件**：默认读取 Windows 系统自带的 `C:\Windows\System32\chs_singlechar_pinyin.dat`；非 Windows 平台可通过 `--pinyin-dat` 指定同类 8 字节定长单字拼音表。
- **前置条件**：目标 ROM 需已接入双字节中文字库渲染（如 `pokeFRLG` 或自定义双字节字库），并具备 `.tbl` 或 `charmap.json` 码表文件。

## 快速上手

### 第 1 步：自动定位目标 ROM 地址

若你的目标 ROM 是标准火红 1.0（`BPRE`）底包，可直接参考 `examples/bpre_1.0_vanilla.json`；或使用定位器自动生成配置：

```bash
python locate_bpre_ime_addrs.py \
    --ref-rom original/firered_1.0.gba \
    --ref-config examples/bpre_1.0_vanilla.json \
    --target-rom original/target_bpre.gba \
    --free-space 0x09F00000 \
    -o patch/ime_config_bpre.json
```

> 说明：`--free-space` 需指向目标 ROM 中至少 `0x20000` 字节连续全 `0x00` 或全 `0xFF` 的空闲区域。

### 第 2 步：构建词库、按钮精灵与汇编补丁

```bash
python build_pinyin_ime_bpre.py \
    --rom original/target_bpre.gba \
    --charmap tables/charmap.tbl \
    --config patch/ime_config_bpre.json \
    --out-dir font \
    --out-asm patch/naming_pinyin_bpre.asm \
    --asset-dir font
```

- `--charmap` 同时支持 `.tbl` 和 `charmap.json`。
- `--translated` 为可选项：传入项目译文 JSON 可按词频优化候选字排序。

### 第 3 步：集成到主 ARMIPS 补丁

在你的主补丁脚本 `.close` 之前加入：

```asm
.include "patch/naming_pinyin_bpre.asm"
```

使用 `armips` 汇编后，在模拟器（如 mGBA）中进入起名界面验证：
1. 默认进入 **拼音** 页，按 `SELECT` / `R` 顺畅循环 4 个页面。
2. 输入多字中文名（如 `皮卡丘`），测试 `L` / `R` 翻页选字。
3. 按 `B` 依次退格拼音字母和已输入的双字节汉字。
4. 确认命名后检查对话中的名称显示正常。

## 适用范围

- 仅支持 **宝可梦火红（`BPRE` 1.0）及 `pokefirered` 衍生改版**。
- 绿宝石（`BPEE`）请使用对应的绿宝石版本模块 `gba-emerald-pinyin-ime`。
- <img width="240" height="160" alt="image" src="https://github.com/user-attachments/assets/669c095b-9ac8-4443-94c5-13b9683b2762" />
<img width="240" height="160" alt="image" src="https://github.com/user-attachments/assets/2317a5f3-9778-4895-8ed2-e8ac01af2363" />





## 声明

本仓库仅包含原创输入法工具脚本、汇编模板与开源配置示例，**不包含任何任天堂/Game Freak 版权 ROM 文件或专有游戏资源**。

## License

[MIT](LICENSE)
