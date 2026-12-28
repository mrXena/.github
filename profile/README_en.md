# mrXena

**mrX — Modular by Design. Portable by Nature.**

[简体中文](https://github.com/mrXena) · English

mrXena develops and maintains [mrX](https://github.com/mrXena/mrX), a modular C framework and toolchain for bare-metal and RTOS firmware. It helps teams reuse application code across hardware platforms while keeping their existing vendor SDKs, startup code and build systems.

## Design

mrX separates the interfaces applications use from their hardware implementations. Applications access peripherals through a common device model. Platform packages connect that model to the hardware and vendor SDKs, so most porting work stays in the platform code and board configuration.

Projects use **Kconfig** to select features and set resource limits, and **HardTree** to describe devices and their connections on a board. The framework, platforms and components are maintained independently, so teams can pin and update each dependency separately.

## Explore the project

| Repository group | What it provides |
|---|---|
| [mrX framework](https://github.com/mrXena/mrX/blob/master/README_en.md) | Kernel services, a standalone C library, the device driver framework, a virtual file system and development tools. |
| [Platforms](https://github.com/orgs/mrXena/repositories?q=platform-%20in%3Aname) | Clock, interrupt and peripheral implementations for each target, with porting notes and configuration examples. |
| [Components](https://github.com/orgs/mrXena/repositories?q=component-%20in%3Aname) | Individually installable drivers for external devices and optional software libraries. |

Choose one platform package and add any components your project needs. Start with the [integration guide](https://github.com/mrXena/mrX/blob/master/document/usage.md), or browse the [package guide](https://github.com/mrXena/mrX/blob/master/document/scripts/package/package.md) and [documentation index](https://github.com/mrXena/mrX/blob/master/document/README.md). These detailed guides are in Chinese.

## Contributing

Contributions to platform ports, components, tests and documentation are welcome. Report shared API and tooling issues in [mrX Issues](https://github.com/mrXena/mrX/issues). For a specific platform or component, open an issue in its repository with the relevant versions and steps to reproduce the problem.

mrX is licensed under the [Apache License 2.0](https://github.com/mrXena/mrX/blob/master/LICENSE).
