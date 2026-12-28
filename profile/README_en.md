# mrXena

**mrX — Modular by Design. Portable by Nature.**

[简体中文](https://github.com/mrXena) · English

[**mrX framework**](https://github.com/mrXena/mrX/blob/master/README_en.md) · [Integration guide (Chinese)](https://github.com/mrXena/mrX/blob/master/document/usage.md) · [Documentation (Chinese)](https://github.com/mrXena/mrX/blob/master/document/README.md) · [Report an issue](https://github.com/mrXena/mrX/issues)

mrXena maintains [mrX](https://github.com/mrXena/mrX), a modular C framework and toolchain for bare-metal and RTOS firmware. Keep your startup code, vendor SDK and build system. Select the services your application needs, from timers and work queues to peripheral drivers, a standalone C library and a virtual file system.

For example, you can develop a serial protocol on Windows by feeding test frames into an in-memory UART and checking the bytes your application sends back. To move to a board, switch platform packages and configure the physical UART and pins. Your application keeps using the mrX UART API. Check baud rate accuracy, interrupt latency and electrical behavior on the board.

## Find your starting point

| Goal | Repository | What you'll find |
|---|---|---|
| Integrate mrX into an existing project | [mrX](https://github.com/mrXena/mrX/blob/master/README_en.md) | Framework sources, configuration tools, build and linker instructions, unit tests and benchmarks |
| Test on a PC | [platform-windows](https://github.com/mrXena/platform-windows/blob/main/README_en.md) | In-memory UART, TCP terminals, file-backed flash and simulated GPIO, ADC, CAN, SPI and I²C devices |
| Target STM32 | [platform-st](https://github.com/mrXena/platform-st/blob/main/README_en.md) | STM32Cube HAL and CMSIS integration with F103, F407, H563 and H743 examples |
| Target WCH CH32 | [platform-wch](https://github.com/mrXena/platform-wch/blob/main/README_en.md) | RISC-V support, EVT SDK selection and CH32V003, V203 and V307 examples |
| Target Xilinx Zynq-7000 | [platform-xilinx](https://github.com/mrXena/platform-xilinx/blob/main/README_en.md) | Cortex-A9 CPU0 support with the classic Vitis Standalone BSP, GIC and PS peripherals |
| Add an external chip | [component-drivers](https://github.com/mrXena/component-drivers/blob/main/README_en.md) | GPIO expanders, ADCs, DACs, PWM controllers and SPI NOR flash, with wiring notes and C examples for each chip |
| Hash data or verify a signature | [component-crypto](https://github.com/mrXena/component-crypto/blob/main/README_en.md) | Selectable software modules for SHA-256, HMAC-SHA-256, P-256 and ECDSA P-256 verification |

## How the packages fit together

Choose **one platform package** and install **as many components as you need**. Consider an STM32 board with a PCA9555 that adds 16 GPIO pins:

```text
Application → mrX GPIO API
              ├── On-chip pins → STM32 GPIO
              └── Extra pins   → PCA9555 driver → STM32 I²C → PCA9555
```

- The **framework** defines common GPIO and I²C interfaces and manages device lookup and lifetimes.
- The **platform** connects mrX to the vendor SDK and supplies clock, interrupt and on-chip peripheral support. Its sources install under `platform/`.
- A **component** implements a chip protocol or a standalone algorithm. The [PCA9555 driver](https://github.com/mrXena/component-drivers/blob/main/gpio/pca9555/README.md) in this example installs under `components/pca9555/`.

Use **Kconfig** to choose which features to compile and **HardTree** to describe the wiring. For the PCA9555, reference the I²C controller and specify the 7-bit address selected by the address pins. The HardTree compiler turns this board description into a C header from the `.hts` file.

## First run: test simulated devices on Windows

Install Git, Python 3.11+ and a 64-bit MinGW-w64 GCC toolchain. Open PowerShell in an empty directory and run:

```powershell
git clone https://github.com/mrXena/mrX.git
git clone https://github.com/mrXena/platform-windows.git
python -m pip install -r mrX/scripts/requirements.txt
cd platform-windows
python ci/run.py --mrx ../mrX --job win64
```

The script installs the Windows package in an isolated copy of the framework, builds the `win_sim` suite and runs it. Look for `[  PASSED  ]` in the output. The [test source](https://github.com/mrXena/platform-windows/blob/main/tests/sim_test.c) shows how to inject inputs and check outputs.

When you're ready for hardware, follow the installation instructions for your platform in the table above. For reproducible builds, record each package's source, subdirectory and tested full commit ID in `packages.toml`. Run `python scripts package sync` to install those revisions. See the [package guide (Chinese)](https://github.com/mrXena/mrX/blob/master/document/scripts/package/package.md).

## Contributing

Report shared API and tooling issues in [mrX Issues](https://github.com/mrXena/mrX/issues). For a specific platform or chip, open an issue in its repository. Include the board or chip model, SDK and compiler versions, framework and package revisions, minimal reproduction steps, and expected and actual results.

Before submitting changes, run the relevant checks from the [framework CI guide (Chinese)](https://github.com/mrXena/mrX/blob/master/ci/README.md) or the package repository's `ci/README.md`. Contributions of board examples, drivers, tests and documentation are welcome.

mrX is licensed under the [Apache License 2.0](https://github.com/mrXena/mrX/blob/master/LICENSE). Vendor SDKs are subject to their own license terms.
