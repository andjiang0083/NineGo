# NineGo 九宫格

Pocket retro-gaming handheld — a port of the multi-system emulator
[Retro-Go](https://github.com/ducalex/retro-go) to the
[Waveshare ESP32-S3-Touch-LCD-1.54](https://github.com/waveshareteam/ESP32-S3-Touch-LCD-1.54):
a 240×240 square IPS screen with a 3×3 capacitive **nine-grid touch pad**
replacing the D-pad, ES8311 I2S audio with amplifier, LiPo charging, and a
Chinese-first UI.

> 中文：NineGo（九宫格）是把多机种模拟器 Retro-Go 移植到微雪
> ESP32-S3-Touch-LCD-1.54 的开源掌机——240×240 方屏、3×3 九宫格触摸操控、
> ES8311 音频、锂电充电、中文界面优先。

## Supported systems

NES · SNES · GB/GBC · Game & Watch · SMS · Game Gear · Mega Drive/Genesis ·
ColecoVision · PC Engine/TurboGrafx-16 · Atari Lynx · DOOM (incl. mods) · MSX

(The GBA core is not bundled in this firmware build.)

## The nine-grid control scheme

```
┌───────────────────┐
│  SELECT   ↑   A   │
│    ←    ·    →    │
│  START   ↓   B    │
└───────────────────┘
```

- All game inputs map onto the 3×3 touch grid (center cell is a dead zone).
- Physical keys: **BOOT** = MENU · **PLUS** = OPTION (short press: options
  menu; hold 3 s: power off) · **PWR** = sleep/wake.
- Wake from sleep with PWR, any game key, or a touch — with phantom-input
  draining, so the wake press never leaks into the game.

## Hardware

| Part | Detail |
|---|---|
| Board | [Waveshare ESP32-S3-Touch-LCD-1.54](https://github.com/waveshareteam/ESP32-S3-Touch-LCD-1.54) · ESP32-S3, 16 MB flash |
| Display | 1.54" 240×240 square IPS, SPI |
| Touch | CST816S capacitive (I2C), nine-grid zones |
| Audio | ES8311 codec (I2S) + amplifier |
| Storage | microSD, FAT32 |
| Power | LiPo + charging circuit, battery ADC, charge detect |

## Quick start (prebuilt firmware)

1. Download `NineGo-v1.0.4-esp32-s3-touch-lcd-1.54.img` from
   [Releases](https://github.com/andjiang0083/NineGo/releases).
2. Flash at address `0x0`:
   - Command line:
     `esptool.py --chip esp32s3 write_flash --flash_size detect 0x0 NineGo-v1.0.4-esp32-s3-touch-lcd-1.54.img`
   - Web: [esptool-js](https://espressif.github.io/esptool-js/) — click
     **Erase Flash** first, then program the `.img` at `0x0`.
3. Prepare a FAT32 microSD card: put ROMs in per-system folders (ZIP support;
   see the bundled [retro-go/README.md](retro-go/README.md) for layout, cover
   art in `/romart`, and BIOS files). Device config is created automatically
   under `/sd/retro-go/config/`.
4. Insert the card, power on, pick a system tab and play.

## Build from source

Requires **ESP-IDF v5.5** (v5.5.2 verified; v6.x is incompatible with this tree).

```bash
git clone --recurse-submodules https://github.com/andjiang0083/NineGo.git
cd NineGo/retro-go
. "$IDF_PATH/export.sh"        # ESP-IDF v5.5
python3 rg_tool.py --target esp32-s3-touch-lcd-1.54 build-img
# → retro-go_v1.0.4_esp32-s3-touch-lcd-1.54.img  (flash at 0x0)
```

## Repository layout

- `retro-go/` — git submodule: [retro-go-ninego](https://github.com/andjiang0083/retro-go-ninego),
  the board-port fork of [ducalex/retro-go](https://github.com/ducalex/retro-go) (firmware source)
- `doc/` — porting feasibility study and code-review/fix log (Chinese)
- `ESP32-S3-Touch-LCD-1.54/` — vendor reference assets (examples, firmware)
- `*.img` — released firmware images

## Credits & license

Emulator foundation: [Retro-Go](https://github.com/ducalex/retro-go) by
ducalex and contributors · Hardware:
[Waveshare](https://www.waveshare.com) · Framework:
[ESP-IDF](https://github.com/espressif/esp-idf).

Licensed under **GPL-2.0** (inherited from upstream Retro-Go) — see
[LICENSE](LICENSE) and `retro-go/COPYING`.

## 中文说明

**玩法**：九宫格触摸即手柄（上排 SELECT/↑/A，中排 ←/·/→，下排 START/↓/B，
中心为空区）；BOOT=菜单键，PLUS=OPTION（短按选项菜单、长按 3 秒关机），
PWR 键睡眠/唤醒（触摸或任意键可唤醒，唤醒不产生幻影按键）。

**刷机**：下载 Release 中的 `.img`，用 esptool 命令行或网页版 esptool
（先 Erase Flash）写到 `0x0`。SD 卡格式化为 FAT32，按系统文件夹放 ROM
（支持 ZIP，封面图放 `/romart`），配置会自动生成在 `/sd/retro-go/config/`。

**编译**：需要 ESP-IDF v5.5（v6.x 不兼容）。`git clone --recurse-submodules`
后进入 `retro-go/` 执行
`python3 rg_tool.py --target esp32-s3-touch-lcd-1.54 build-img`。

**文档**：`doc/` 目录含移植可行性分析与代码审查修复记录（中文）。

**许可**：GPL-2.0（承自上游 Retro-Go）。
