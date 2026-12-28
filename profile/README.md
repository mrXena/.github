# mrXena

**mrX — Modular by Design. Portable by Nature.**

简体中文 · [English](https://github.com/mrXena/.github/blob/main/profile/README_en.md)

[**mrX 主仓库**](https://github.com/mrXena/mrX) · [工程接入](https://github.com/mrXena/mrX/blob/master/document/usage.md) · [文档索引](https://github.com/mrXena/mrX/blob/master/document/README.md) · [问题反馈](https://github.com/mrXena/mrX/issues)

mrXena 维护 [mrX](https://github.com/mrXena/mrX)，一套面向裸机和 RTOS 工程的模块化 C 框架与工具链。你可以保留现有的启动代码、厂商 SDK 和构建方式，按需引入定时器、工作队列、外设驱动、独立 C 库和虚拟文件系统。

如果你正在开发一套串口协议，可以先在 Windows 上把测试数据注入内存串口，检查应用返回的字节。移到开发板时，换用目标平台包，在板级配置中指定实际的 UART 和引脚。应用仍然使用 mrX 的串口接口，波特率误差、中断延迟和电气特性则在实板上验证。

## 从哪里开始

| 目标 | 推荐入口 | 可以找到什么 |
|---|---|---|
| 接入已有工程 | [mrX](https://github.com/mrXena/mrX) | 框架源码、配置工具、构建与链接说明、单元测试和基准测试 |
| 在 PC 上验证功能 | [platform-windows](https://github.com/mrXena/platform-windows) | 内存串口、TCP 终端、文件模拟 Flash，以及 GPIO、ADC、CAN、SPI、I²C 仿真 |
| 使用 STM32 | [platform-st](https://github.com/mrXena/platform-st) | STM32Cube HAL 与 CMSIS 接入，F103、F407、H563、H743 板级配置样例 |
| 使用 WCH CH32 | [platform-wch](https://github.com/mrXena/platform-wch) | RISC-V 平台、EVT SDK 选择，CH32V003、V203、V307 配置样例 |
| 使用 Xilinx Zynq-7000 | [platform-xilinx](https://github.com/mrXena/platform-xilinx) | 基于经典 Vitis Standalone BSP 的 Cortex-A9 CPU0 支持、GIC 和 PS 外设 |
| 添加外接芯片 | [component-drivers](https://github.com/mrXena/component-drivers) | GPIO 扩展、ADC、DAC、PWM 和 SPI NOR Flash 驱动，按芯片提供接线说明与 C 示例 |
| 计算摘要或验证签名 | [component-crypto](https://github.com/mrXena/component-crypto) | 可独立选择的软件模块：SHA-256、HMAC-SHA-256、P-256 与 ECDSA P-256 验签 |

## 框架、平台和组件如何配合

一个工程选择**一个平台包**，可以同时安装**多个组件包**。例如，一块 STM32 开发板用 PCA9555 扩展了 16 个 GPIO：

```text
应用 → mrX GPIO 接口
       ├── 片上引脚 → STM32 GPIO
       └── 扩展引脚 → PCA9555 驱动 → STM32 I²C → PCA9555
```

- **框架**定义 GPIO、I²C 等公共接口，负责设备查找和生命周期管理。
- **平台包**连接厂商 SDK，提供时钟、中断和片上外设实现。安装后的源码位于 `platform/`。
- **组件包**实现外接芯片协议或独立算法。示例中的 [PCA9555 驱动](https://github.com/mrXena/component-drivers/blob/main/gpio/pca9555/README.md) 安装到 `components/pca9555/`。

用 **Kconfig** 选择需要编译的功能，用 **HardTree** 描述板上连接。例如，PCA9555 节点需要引用所接的 I²C 控制器，并填写由地址引脚决定的 7 位地址。硬件树编译器把这些信息从 `.hts` 文件生成到 C 头文件中。

## 第一次运行：在 Windows 上测试仿真外设

准备 Git、Python 3.11+ 和 64 位 MinGW-w64 GCC。在同一个空目录中打开 PowerShell，执行：

```powershell
git clone https://github.com/mrXena/mrX.git
git clone https://github.com/mrXena/platform-windows.git
python -m pip install -r mrX/scripts/requirements.txt
cd platform-windows
python ci/run.py --mrx ../mrX --job win64
```

脚本会在独立的框架副本中安装 Windows 平台、编译并运行 `win_sim` 测试。看到 `[  PASSED  ]` 表示测试通过。想了解如何注入输入、检查输出，可以直接阅读[测试源码](https://github.com/mrXena/platform-windows/blob/main/tests/sim_test.c)。

准备接入实板时，从上表选择平台，按对应指南安装和配置。团队工程可以用 `packages.toml` 记录包来源、子目录和经过验证的完整提交 ID，再运行 `python scripts package sync` 复现依赖。详见[包管理指南](https://github.com/mrXena/mrX/blob/master/document/scripts/package/package.md)。

## 参与开发

公共接口和工具链问题请提交到 [mrX Issues](https://github.com/mrXena/mrX/issues)。特定平台或外接芯片的问题，请在对应仓库反馈，并附上芯片或开发板型号、SDK 与编译器版本、框架和包的提交 ID、最小复现步骤以及预期与实际结果。

提交改动前，可参考[框架 CI 指南](https://github.com/mrXena/mrX/blob/master/ci/README.md)或对应仓库的 `ci/README.md` 运行相关测试。欢迎补充板级样例、驱动、测试用例和文档。

mrX 采用 [Apache License 2.0](https://github.com/mrXena/mrX/blob/master/LICENSE)。使用厂商 SDK 时，请同时遵守其授权条款。
