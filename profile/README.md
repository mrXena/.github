# mrXena

**mrX — Modular by Design. Portable by Nature.**

简体中文 | [English](https://github.com/mrXena/.github/blob/main/profile/README_en.md)

mrXena 是 [**mrX**](https://github.com/mrXena/mrX) 的开源开发组织，负责框架、开发工具、平台适配与扩展组件的维护。mrX 是一套面向裸机和 RTOS 工程的模块化 C 框架与工具链，帮助开发者在不同硬件和产品之间复用固件代码。

嵌入式产品在迭代中经常需要更换芯片、调整板级设计，或同时维护多种硬件版本。当应用代码直接依赖厂商 SDK，且引脚分配、设备参数和初始化逻辑散落在各个模块中时，一次硬件改版就可能牵动多个功能。mrX 的设计目标是让这些变化尽量留在平台实现和板级配置中，让不同产品能够共享应用逻辑、驱动和测试。

mrX 由两部分组成。**C 框架**运行在目标设备上，为应用提供统一的系统服务和设备接口。**Python 工具链** 运行在开发主机上，负责管理依赖、配置功能和编译硬件描述。团队可以将这些配置与源码一起纳入版本管理，直接对照不同产品启用的功能和占用的硬件资源。

## 框架设计

### 按需集成

已有工程可以保留启动代码、厂商 SDK 和构建方式，从需要的模块开始接入。mrX 提供对象管理、软件定时器、工作队列和内存管理等基础服务，也提供独立 C 库、设备驱动框架和虚拟文件系统。开发者通过 **Kconfig** 选择参与编译的功能，并根据目标设备的内存和性能要求调整资源配置。

### 统一设备模型

mrX 按设备类别定义公共接口，统一管理设备的注册、查找和生命周期。平台包负责对接芯片和厂商 SDK，外接设备驱动则可以通过框架的总线接口访问硬件。只要目标平台提供相应的总线能力，同一份外接设备驱动就能在多个平台间复用。

### 将板级配置与驱动分开

**HardTree** 集中描述一块板上有哪些设备、设备如何连接，以及各自使用哪些资源。硬件树编译器在构建前检查描述并生成 C 头文件。同一产品的不同板卡可以各自维护硬件描述，共用驱动实现，板级差异也能在代码审查中直接对照。

### 独立演进与验证

框架、平台和组件分别维护版本。应用工程可以在 `packages.toml` 中记录依赖来源和经过验证的提交，团队成员和持续集成环境据此安装相同版本。项目还提供单元测试、跨仓库集成测试和基准测试，便于在升级依赖时检查功能、运行性能和固件体积的变化。

## 项目导航

| 仓库 | 文档入口 | 持续集成 |
|---|---|---|
| [mrX](https://github.com/mrXena/mrX) | [mrX](https://github.com/mrXena/mrX/blob/main/documents/README.md) | [CI](https://github.com/mrXena/mrX/blob/main/ci/README.md) |
| [platform-st](https://github.com/mrXena/platform-st) | [STM32](https://github.com/mrXena/platform-st/blob/main/documents/README.md) | [CI](https://github.com/mrXena/platform-st/blob/main/ci/README.md) |
| [platform-wch](https://github.com/mrXena/platform-wch) | [CH32](https://github.com/mrXena/platform-wch/blob/main/documents/README.md) | [CI](https://github.com/mrXena/platform-wch/blob/main/ci/README.md) |
| [platform-xilinx](https://github.com/mrXena/platform-xilinx) | [Zynq-7000](https://github.com/mrXena/platform-xilinx/blob/main/documents/README.md) | [CI](https://github.com/mrXena/platform-xilinx/blob/main/ci/README.md) |
| [platform-windows](https://github.com/mrXena/platform-windows) | [Windows](https://github.com/mrXena/platform-windows/blob/main/documents/README.md) | [CI](https://github.com/mrXena/platform-windows/blob/main/ci/README.md) |
| [component-drivers](https://github.com/mrXena/component-drivers) | [外接芯片驱动](https://github.com/mrXena/component-drivers/blob/main/documents/README.md) | [CI](https://github.com/mrXena/component-drivers/blob/main/ci/README.md) |
| [component-crypto](https://github.com/mrXena/component-crypto) | [密码组件](https://github.com/mrXena/component-crypto/blob/main/documents/README.md) | [CI](https://github.com/mrXena/component-crypto/blob/main/ci/README.md) |
| [component-xvm](https://github.com/mrXena/component-xvm) | [XVM](https://github.com/mrXena/component-xvm/blob/main/documents/README.md) | [CI](https://github.com/mrXena/component-xvm/blob/main/ci/README.md) |

一个工程选择一个平台包，可同时使用多个组件包。首次接入请阅读[工程接入指南](https://github.com/mrXena/mrX/blob/develop/documents/usage.md)，已有工程可查阅[包管理](https://github.com/mrXena/mrX/blob/develop/documents/scripts/package/package.md) 和[文档索引](https://github.com/mrXena/mrX/blob/develop/documents/README.md)。

## 参与开发

欢迎贡献平台适配、组件、测试和文档。公共接口与工具链问题请提交到 [mrX Issues](https://github.com/mrXena/mrX/issues)，特定平台或组件的问题请在对应仓库反馈，并附上版本信息和复现步骤。

mrX 采用 [Apache License 2.0](https://github.com/mrXena/mrX/blob/main/LICENSE)。
