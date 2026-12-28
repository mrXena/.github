# mrXena

**mrX — Modular by Design. Portable by Nature.**

简体中文 · [English](https://github.com/mrXena/.github/blob/main/profile/README_en.md)

mrXena 负责 [mrX](https://github.com/mrXena/mrX) 嵌入式框架及配套工具链的开发与维护。mrX 面向裸机和 RTOS 工程，旨在让应用代码能够跨硬件平台复用，同时保留工程原有的厂商 SDK、启动代码和构建方式。

## 设计思路

mrX 将应用使用的公共接口与硬件实现分开。应用通过统一的设备模型访问外设，平台包负责对接底层硬件和厂商 SDK。移植到新硬件时，开发者可以把改动集中在平台适配和板级配置上。

工程通过 **Kconfig** 选择功能、设置资源用量，通过 **HardTree** 描述板上的设备及其连接关系。框架、平台和组件独立维护，工程可以分别固定版本，按需升级。

## 项目导航

| 入口 | 职责 |
|---|---|
| [mrX 主仓库](https://github.com/mrXena/mrX) | 提供内核服务、独立 C 库、设备驱动框架、虚拟文件系统和开发工具。 |
| [平台适配](https://github.com/orgs/mrXena/repositories?q=platform-%20in%3Aname) | 为目标环境实现时钟、中断和外设接口，提供移植说明与配置示例。 |
| [扩展组件](https://github.com/orgs/mrXena/repositories?q=component-%20in%3Aname) | 提供可独立安装的外接芯片驱动和软件库。 |

一个工程选择一个平台包，可同时使用多个组件包。首次接入请阅读[工程接入指南](https://github.com/mrXena/mrX/blob/master/document/usage.md)，已有工程可查阅[包管理](https://github.com/mrXena/mrX/blob/master/document/scripts/package/package.md)和[文档索引](https://github.com/mrXena/mrX/blob/master/document/README.md)。

## 参与开发

欢迎贡献平台适配、组件、测试和文档。公共接口与工具链问题请提交到 [mrX Issues](https://github.com/mrXena/mrX/issues)，特定平台或组件的问题请在对应仓库反馈，并附上版本信息和复现步骤。

mrX 采用 [Apache License 2.0](https://github.com/mrXena/mrX/blob/master/LICENSE)。
