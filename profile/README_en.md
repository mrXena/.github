# mrXena

<p align="left">
  <a href="https://github.com/mrXena/mrX"><img src="https://img.shields.io/badge/Core-mrX-00599C?style=flat-square&logo=github" alt="mrX"></a>
  <a href="https://github.com/mrXena/mrX/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-blue?style=flat-square" alt="License"></a>
  <img src="https://img.shields.io/badge/Language-C99-00599C?style=flat-square" alt="Language">
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
</p>

[简体中文](https://github.com/mrXena/.github/blob/main/profile/README.md) | English

**mrXena** is the open-source organization behind [**mrX**](https://github.com/mrXena/mrX), a modular C infrastructure framework and host toolchain for bare-metal and RTOS firmware. Unified port contracts, device models, and hardware descriptions help teams reuse application code across chips and boards.

## Ecosystem Architecture

```text
  +-------------------------------------------------------------------+
  |               Your Application Project (Business Code)            |
  +---------------------------------+---------------------------------+
                                    | Kconfig / HardTree / packages.toml
                                    v
  +-------------------------------------------------------------------+
  |                          mrX Core (mrX)                           |
  |          kernel / libc / drivers / fs / tests / scripts           |
  +---------------------------------+---------------------------------+
                                    | package install / sync
                   +----------------+----------------+
                   v                                 v
  +---------------------------------+ +-------------------------------+
  | Platforms (1 per project)       | | Components (install as needed)|
  | platform-st     (STM32)         | | component-drivers (11 ICs)    |
  | platform-wch    (CH32)          | | component-crypto  (SHA/ECC)   |
  | platform-xilinx (Zynq-7000)     | | component-xvm     (RV32 VM)   |
  | platform-windows (PC Sim)       | |                               |
  +---------------------------------+ +-------------------------------+
```

## Core Design

- **On-Demand & Low Intrusion**: Keep your existing directory layout, startup code, and vendor SDK; control features and resource budgets through Kconfig (`MR_USE_*` / `MR_CFG_*`).
- **Unified Device Model**: Standard peripheral interfaces and lifecycles let platform backends handle on-chip peripherals while external chip drivers stay portable across platforms.
- **Hardware Decoupled from Drivers**: HardTree (`.hts`) centralizes board-level devices and resource bindings; HTC compiles it into `mr_hardgen.h` so drivers stay shared across board revisions.
- **Independent Versioning**: Framework, platforms, and components evolve in separate repositories, pinned in `packages.toml` and verified with unit tests and cross-repo CI.

## Repository Navigation

| Category | Repository | Docs | CI | Description |
|:---|:---|:---|:---|:---|
| **Core** | [mrX](https://github.com/mrXena/mrX) | [Docs](https://github.com/mrXena/mrX/blob/main/documents/README.md) | [CI](https://github.com/mrXena/mrX/blob/main/ci/README.md) | Kernel, libc, driver framework, VFS, and host CLI |
| **Platform** | [platform-st](https://github.com/mrXena/platform-st) | [Docs](https://github.com/mrXena/platform-st/blob/main/documents/README.md) | [CI](https://github.com/mrXena/platform-st/blob/main/ci/README.md) | STM32 Cortex-M (STM32Cube HAL) |
| **Platform** | [platform-wch](https://github.com/mrXena/platform-wch) | [Docs](https://github.com/mrXena/platform-wch/blob/main/documents/README.md) | [CI](https://github.com/mrXena/platform-wch/blob/main/ci/README.md) | WCH CH32 RISC-V (WCH EVT SDK) |
| **Platform** | [platform-xilinx](https://github.com/mrXena/platform-xilinx) | [Docs](https://github.com/mrXena/platform-xilinx/blob/main/documents/README.md) | [CI](https://github.com/mrXena/platform-xilinx/blob/main/ci/README.md) | Zynq-7000 Cortex-A9 CPU0 (Classic Vitis BSP) |
| **Platform** | [platform-windows](https://github.com/mrXena/platform-windows) | [Docs](https://github.com/mrXena/platform-windows/blob/main/documents/README.md) | [CI](https://github.com/mrXena/platform-windows/blob/main/ci/README.md) | Windows host simulation and driver testing |
| **Component** | [component-drivers](https://github.com/mrXena/component-drivers) | [Docs](https://github.com/mrXena/component-drivers/blob/main/documents/README.md) | [CI](https://github.com/mrXena/component-drivers/blob/main/ci/README.md) | External GPIO / ADC / DAC / PWM / Flash chip drivers |
| **Component** | [component-crypto](https://github.com/mrXena/component-crypto) | [Docs](https://github.com/mrXena/component-crypto/blob/main/documents/README.md) | [CI](https://github.com/mrXena/component-crypto/blob/main/ci/README.md) | SHA-256, HMAC-SHA-256, P-256, and ECDSA verification |
| **Component** | [component-xvm](https://github.com/mrXena/component-xvm) | [Docs](https://github.com/mrXena/component-xvm/blob/main/documents/README.md) | [CI](https://github.com/mrXena/component-xvm/blob/main/ci/README.md) | Extensible VM, VIDL compiler, and RV32 backend |

## Quick Start

Pick one **platform package** per project and install as many **component packages** as you need. Start with the [mrX Quick Start](https://github.com/mrXena/mrX/blob/main/README_en.md#quick-start), then explore:

- [Usage Guide](https://github.com/mrXena/mrX/blob/develop/documents/usage.md)
- [Package Management](https://github.com/mrXena/mrX/blob/develop/documents/scripts/package/package.md)
- [Documentation Index](https://github.com/mrXena/mrX/blob/main/documents/README.md)

## Contributing

Contributions of platform ports, components, tests, and documentation are welcome. File framework and toolchain issues in [mrX Issues](https://github.com/mrXena/mrX/issues), and platform- or component-specific issues in the corresponding repository with version and reproduction details.

## License

Repositories under mrXena are licensed under the [Apache-2.0](https://github.com/mrXena/mrX/blob/main/LICENSE) License.
