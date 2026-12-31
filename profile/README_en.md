# mrXena

**mrX — Modular by Design. Portable by Nature.**

[简体中文](https://github.com/mrXena) | English

mrXena is the open source organization behind [
**mrX**](https://github.com/mrXena/mrX). We maintain the framework, development
tools, platform ports and optional components. Built for bare-metal and RTOS
projects, mrX helps teams reuse firmware across hardware platforms and product
lines.

Embedded products often change chips, go through board revisions or ship in
several hardware variants. When application modules call vendor SDKs directly
and each module carries its own pin assignments, device settings and
initialization logic, a board revision can affect many features at once. mrX
keeps hardware differences in platform code and board descriptions so products
can share application logic, drivers and tests.

The **C framework** runs on the target and provides common system services and
device interfaces. The **Python toolchain** runs on the development host and
manages dependencies, configures features and compiles board descriptions before
the firmware build. Teams can track these files alongside their source code and
see which features and hardware resources each product uses.

## Framework design

### Adopt mrX incrementally

Keep your startup code, vendor SDK and build system, and start with the services
your project needs. mrX provides object management, software timers, work queues
and memory management, along with a standalone C library, a device driver
framework and a virtual file system. Use **Kconfig** to choose what to compile
and adjust resource limits to fit the target's memory and performance
requirements.

### A common device model

mrX defines an interface for each device class and manages device registration,
lookup and lifetimes. Platform packages connect those interfaces to the chip and
vendor SDK. Drivers for external devices use the framework's bus interfaces, so
the same driver can run on any platform that provides the required bus
capabilities.

### Board descriptions separate from drivers

**HardTree** describes which devices are present on a board, how they connect
and which resources they use. The compiler checks each description and generates
a C header before the build. Board variants can share driver implementations
while keeping their own descriptions, making hardware differences easy to
compare during code review.

### Independent releases and testing

The framework, platforms and components are versioned independently. An
application can record package sources and tested revisions in `packages.toml`
so developers and CI install the same versions. Unit tests, cross-repository
integration tests and benchmarks help teams check behavior, performance and
firmware size when upgrading dependencies.

## Explore the project

| Repository | Documentation | CI |
|---|---|---|
| [mrX](https://github.com/mrXena/mrX/blob/main/README_en.md) | [mrX](https://github.com/mrXena/mrX/blob/main/documents/README.md) | [CI](https://github.com/mrXena/mrX/blob/main/ci/README.md) |
| [platform-st](https://github.com/mrXena/platform-st/blob/main/README_en.md) | [STM32](https://github.com/mrXena/platform-st/blob/main/documents/README.md) | [CI](https://github.com/mrXena/platform-st/blob/main/ci/README.md) |
| [platform-wch](https://github.com/mrXena/platform-wch/blob/main/README_en.md) | [CH32](https://github.com/mrXena/platform-wch/blob/main/documents/README.md) | [CI](https://github.com/mrXena/platform-wch/blob/main/ci/README.md) |
| [platform-xilinx](https://github.com/mrXena/platform-xilinx/blob/main/README_en.md) | [Zynq-7000](https://github.com/mrXena/platform-xilinx/blob/main/documents/README.md) | [CI](https://github.com/mrXena/platform-xilinx/blob/main/ci/README.md) |
| [platform-windows](https://github.com/mrXena/platform-windows/blob/main/README_en.md) | [Windows](https://github.com/mrXena/platform-windows/blob/main/documents/README.md) | [CI](https://github.com/mrXena/platform-windows/blob/main/ci/README.md) |
| [component-drivers](https://github.com/mrXena/component-drivers/blob/main/README_en.md) | [External drivers](https://github.com/mrXena/component-drivers/blob/main/documents/README.md) | [CI](https://github.com/mrXena/component-drivers/blob/main/ci/README.md) |
| [component-crypto](https://github.com/mrXena/component-crypto/blob/main/README_en.md) | [Crypto](https://github.com/mrXena/component-crypto/blob/main/documents/README.md) | [CI](https://github.com/mrXena/component-crypto/blob/main/ci/README.md) |
| [component-xvm](https://github.com/mrXena/component-xvm/blob/main/README_en.md) | [XVM](https://github.com/mrXena/component-xvm/blob/main/documents/README.md) | [CI](https://github.com/mrXena/component-xvm/blob/main/ci/README.md) |

Choose one platform package and add any components your project needs. Start
with
the [integration guide](https://github.com/mrXena/mrX/blob/develop/documents/usage.md),
or browse
the [package guide](https://github.com/mrXena/mrX/blob/develop/documents/scripts/package/package.md)
and [documentation index](https://github.com/mrXena/mrX/blob/develop/documents/README.md).
These detailed guides are in Chinese.

## Contributing

Contributions to platform ports, components, tests and documentation are
welcome. Report shared API and tooling issues
in [mrX Issues](https://github.com/mrXena/mrX/issues). For a specific platform
or component, open an issue in its repository with the relevant versions and
steps to reproduce the problem.

mrX is licensed under
the [Apache License 2.0](https://github.com/mrXena/mrX/blob/main/LICENSE).
