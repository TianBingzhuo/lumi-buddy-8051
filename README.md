# LUMI.BUDDY 8051

> **许可证变更 · MITNC-1.0**　从本版起，维护者的 8051 源码、构建脚本及指定文档由 Apache-2.0 调整为 MITNC-1.0。本次变更不含HEX 固件、照片和预览图、历史课程报告、厂商及课程资料。 [许可全文](LICENSES/LicenseRef-MITNC-1.0.txt) · [范围清单](LICENSE_SCOPE.md)
>
> **Licence change · MITNC-1.0**  This release changes the licence from Apache-2.0 to MITNC-1.0 for the maintainer’s 8051 source, build script and listed documentation. This change excludes compiled HEX, photographs, previews, the original course report and vendor or teaching materials. [Licence](LICENSES/LicenseRef-MITNC-1.0.txt) · [Scope](LICENSE_SCOPE.md)

[![Platform](https://img.shields.io/badge/platform-8051%20%2F%20STC89C52-lightgrey.svg)](docs/hardware.zh.md)
[![Display](https://img.shields.io/badge/display-LCD12864%20ST7920-green.svg)](docs/hardware.zh.md)

**How do you draw a pixel companion with only 16 bytes of line storage?**

A 128 × 64 monochrome image takes 1,024 bytes. Lumi draws one 128-pixel row, sends it to the LCD and reuses the same [16-byte buffer](src/main.c#L85) for the next row. This is the scanline storage alone. The clock, state and other variables have their own memory costs.

[Draw pixels](src/main.c#L219-L253) · [Write the rows](src/main.c#L557) · [Real board](assets/exp08_lumi_buddy_board.jpg) · [中文说明](#中文说明)

This project grew out of LCD exercises on an 8051/STC89C52 course board. The DS1302 provides the clock. The temperature shown in this build is simulated.

![LUMI.BUDDY interface preview](assets/lumi_exp08_preview.png)

## What Is Implemented

- **16-byte scanline renderer:** draws one LCD row at a time instead of allocating a 1024-byte framebuffer in the 8051's limited internal RAM.
- **Seven pixel-character states:** idle, sleep, hot, cold, heart, wave, and error are generated at runtime.
- **Partial refresh:** dirty flags limit writes to regions whose content changed and reduce visible flicker.
- **DS1302 clock path:** BCD values are checked before display; invalid values fall back to a known initialization.
- **DS18B20 interface reservation:** the current verified build uses simulated temperature with `TEMP_RESERVED_MODE=1`. The real sensor path remains in the source but is not claimed as hardware-validated.

## Hardware

| Module | Connection |
|---|---|
| LCD12864 data | `DB0-DB7 = P0.0-P0.7` |
| LCD12864 control | `RS=P2.6`, `RW=P2.5`, `E=P2.7`, `PSB=P3.2` |
| DS1302 RTC | `IO=P3.4`, `RST=P3.5`, `CLK=P3.6` |
| DS18B20 temperature | Reserved at `DQ=P3.7` |

See [docs/hardware.zh.md](docs/hardware.zh.md) for wiring, pin conflicts, and the status of reserved interfaces.

## Build And Flash

The repository includes a verified course-board build:

- source: [`src/main.c`](src/main.c)
- firmware: [`firmware/lumi_exp08_reserved.hex`](firmware/lumi_exp08_reserved.hex)

Rebuild with Keil C51 on Windows:

```powershell
powershell -ExecutionPolicy Bypass -File scripts/build-keil.ps1
```

The script expects Keil C51 at `C:\Keil_v5\C51\BIN` unless configured otherwise. Flash the HEX file with STC-ISP or the tool supplied for the board. Full steps are in [docs/build-and-flash.zh.md](docs/build-and-flash.zh.md).

## Repository Map

| Path | Contents |
|---|---|
| `src/main.c` | Experiment 8 firmware and LCD renderer. |
| `firmware/` | Verified reserved-temperature HEX build. |
| `assets/` | Photos from experiments 1-8 and the interface preview. |
| `docs/final-report.zh.md` | Course report and experiment 8 design notes. |
| `docs/architecture.zh.md` | Rendering model, state organization, and hardware boundaries. |
| `docs/hardware.zh.md` | Wiring and interface validation status. |
| `docs/build-and-flash.zh.md` | Keil build, flashing, and RTC setup. |
| `ROADMAP.md` | Hardware validation and optional follow-up work. |

## Design Notes

The project was inspired by the general idea of a small desktop display that turns software or sensor state into a glanceable physical interface. The implementation, pixel character, renderer, and assets in this repository were created for this course project; no upstream Claude Desktop Buddy code or artwork is included.

## Maintenance and contributions

The maintainer has limited time and uses AI tools for maintenance and occasional refactoring. Bug reports, fixes, tests, documentation and other useful improvements are welcome through issues and pull requests. The maintainer aims to review contributions and prioritize changes that fit the project and are easy to verify. Please identify the board, toolchain and checks performed. Distinguish simulation from measurements on hardware. There is no fixed review or release schedule, and not every pull request can be merged.

## License

See [the licence map](LICENSE_SCOPE.md) for the MITNC-1.0 source, archived report and separate firmware terms. See [NOTICE](NOTICE) for attribution.

---

# 中文说明

**这只像素小家伙，画到第二行时，第一行的缓冲区就被借走了。**

128 × 64 单色画面，整屏存下来要 1,024 字节。Lumi 每画完一行，就将 128 个像素送到 LCD，下一行接着用这 [16 字节](src/main.c#L85)。这个数只算行缓冲。[实物照片](assets/exp08_lumi_buddy_board.jpg)和[逐位绘制逻辑](src/main.c#L219-L253)可以对着看。

`LUMI.BUDDY 8051` 是一个运行在 8051/STC89C52 课程板和 LCD12864 上的温度时钟界面。它从课程中的字符显示实验继续扩展，在经典 8051 的内存限制下实现图形状态界面。

当前已验证内容包括 16 字节扫描线渲染、七种像素角色状态、局部刷新、DS1302 时钟和 BCD 校验。温度功能当前使用 `TEMP_RESERVED_MODE=1` 的模拟值；DS18B20 实测链路仍需在硬件修复后重新验证，因此仓库不把模拟温度描述为传感器实测结果。

构建、接线和完整课程报告分别见 [构建说明](docs/build-and-flash.zh.md)、[硬件说明](docs/hardware.zh.md)和[课程报告](docs/final-report.zh.md)。

## 维护与贡献

维护者时间有限，会借助 AI 工具按需维护和重构。欢迎通过 Issue 反馈问题，也欢迎提交修复、测试、文档等改进 PR。维护者会尽量审阅，优先合并符合项目方向、便于验证的改进。请注明开发板、工具链和验证方式，区分模拟结果与实测结果。回复和发布没有固定时间，也无法保证每个 PR 都会合并。
