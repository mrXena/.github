# mrXena

<p align="left">
  <a href="https://github.com/mrXena/mrX"><img src="https://img.shields.io/badge/Core-mrX-00599C?style=flat-square&logo=github" alt="mrX"></a>
  <a href="https://github.com/mrXena/mrX/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-blue?style=flat-square" alt="License"></a>
  <img src="https://img.shields.io/badge/Language-C99-00599C?style=flat-square" alt="Language">
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
</p>

简体中文 | [English](https://github.com/mrXena/.github/blob/main/profile/README_en.md)

**mrXena** 是 [**mrX**](https://github.com/mrXena/mrX) 的开源维护组织。mrX 是一套面向裸机和 RTOS 工程的模块化 C 基础框架与主机工具链，通过统一的端口契约、设备模型与硬件描述，让应用代码在不同芯片和板卡之间高效复用。

## 生态架构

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

## 核心设计

- **按需裁剪与低侵入接入**：保留原有工程目录、启动文件与厂商 SDK，通过 Kconfig（`MR_USE_*` / `MR_CFG_*`）精确控制功能与资源预算。
- **统一设备模型**：按外设类别定义公共接口与生命周期；平台包对接片上外设，外扩芯片驱动基于总线接口实现跨平台复用。
- **硬件描述与驱动解耦**：HardTree（`.hts`）集中描述板级设备与资源分配，由 HTC 编译器生成 C 头文件 `mr_hardgen.h`，同一驱动可在不同板卡间共享。
- **独立演进与可复现构建**：框架、平台与组件分仓维护；通过 `packages.toml` 锁定依赖来源与提交版本，配套单元测试与跨仓 CI 验证。

## 仓库导航

| 类别 | 仓库 | 文档入口 | CI | 说明 |
|:---|:---|:---|:---|:---|
| **框架核心** | [mrX](https://github.com/mrXena/mrX) | [文档](https://github.com/mrXena/mrX/blob/main/documents/README.md) | [CI](https://github.com/mrXena/mrX/blob/main/ci/README.md) | 内核服务、C 库、驱动框架、VFS 与主机 CLI |
| **平台包** | [platform-st](https://github.com/mrXena/platform-st) | [文档](https://github.com/mrXena/platform-st/blob/main/documents/README.md) | [CI](https://github.com/mrXena/platform-st/blob/main/ci/README.md) | STM32 Cortex-M（STM32Cube HAL） |
| **平台包** | [platform-wch](https://github.com/mrXena/platform-wch) | [文档](https://github.com/mrXena/platform-wch/blob/main/documents/README.md) | [CI](https://github.com/mrXena/platform-wch/blob/main/ci/README.md) | WCH CH32 RISC-V（WCH EVT SDK） |
| **平台包** | [platform-xilinx](https://github.com/mrXena/platform-xilinx) | [文档](https://github.com/mrXena/platform-xilinx/blob/main/documents/README.md) | [CI](https://github.com/mrXena/platform-xilinx/blob/main/ci/README.md) | Zynq-7000 Cortex-A9 CPU0（Classic Vitis BSP） |
| **平台包** | [platform-windows](https://github.com/mrXena/platform-windows) | [文档](https://github.com/mrXena/platform-windows/blob/main/documents/README.md) | [CI](https://github.com/mrXena/platform-windows/blob/main/ci/README.md) | Windows 主机仿真与驱动测试 |
| **组件包** | [component-drivers](https://github.com/mrXena/component-drivers) | [文档](https://github.com/mrXena/component-drivers/blob/main/documents/README.md) | [CI](https://github.com/mrXena/component-drivers/blob/main/ci/README.md) | GPIO / ADC / DAC / PWM / Flash 外扩芯片驱动 |
| **组件包** | [component-crypto](https://github.com/mrXena/component-crypto) | [文档](https://github.com/mrXena/component-crypto/blob/main/documents/README.md) | [CI](https://github.com/mrXena/component-crypto/blob/main/ci/README.md) | SHA-256、HMAC-SHA-256、P-256 与 ECDSA 验签 |
| **组件包** | [component-xvm](https://github.com/mrXena/component-xvm) | [文档](https://github.com/mrXena/component-xvm/blob/main/documents/README.md) | [CI](https://github.com/mrXena/component-xvm/blob/main/ci/README.md) | 可扩展虚拟机、VIDL 编译器与 RV32 后端 |

## 快速开始

一个工程选择一个**平台包**，可按需同时安装多个**组件包**。从 [mrX 快速开始](https://github.com/mrXena/mrX#快速开始) 入门，完整接入流程与包管理命令见：

- [工程接入指南](https://github.com/mrXena/mrX/blob/develop/documents/usage.md)
- [源码包管理](https://github.com/mrXena/mrX/blob/develop/documents/scripts/package/package.md)
- [文档总入口](https://github.com/mrXena/mrX/blob/main/documents/README.md)

## 参与贡献

欢迎贡献平台适配、外设组件、测试与文档。公共接口与工具链问题请提交到 [mrX Issues](https://github.com/mrXena/mrX/issues)，特定平台或组件的问题请在对应仓库反馈并附上版本信息与复现步骤。

## 许可证

mrX 生态各仓库基于 [Apache-2.0](https://github.com/mrXena/mrX/blob/main/LICENSE) 许可证开源。
