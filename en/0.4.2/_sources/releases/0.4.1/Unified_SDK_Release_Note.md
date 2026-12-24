## V0.4.1(FR)

### Version
* SDK Version: unisdk V0.4.1
* Package Versions
  - MCU packages: B92 (TLSR922X/TLSR952X) 0.1.2, TL321X 0.1.2, TL721X 0.1.2
  - Modules: flashdb 0.1.1, mbedtls 0.1.1, tinyusb 0.1.1 (unchanged from v0.4.0)
  - The MCU packages are locked to this SDK: they declare `sdk: "0.4.1"`
* Chip Version
  - TLSR952x
  - TL721x A2
  - TL321x A0/A1
* Hardware EVK Version
  - TLSR952x: C1T266A20
  - TL721x: C1T314A20
  - TL321x: C1T331A20/C1T335A20

* Toolchain Version
  - TL321X: TL32 ELF MCULIB V5 GCC14.2 (andes-riscv32-v5-gcc14.2)
  - TL721X/TLSR952X/TLSR922X: TL32 ELF MCULIB V5F GCC14.2 (andes-riscv32-v5f-gcc14.2)
  - Zephyr build (all series): Zephyr RISC-V64 SDK v0.17.0

<hr style="border-bottom:2.5px solid rgb(146, 240, 161)">

### Features
* [UART]
  - Reworked the UART driver API (`tlk_uart.h`): every call now takes a device pointer (`&tlk_uart0`) instead of a UART number, and TX, RX, RTS and CTS are configured and started separately.
  - Added synchronous and asynchronous transfers (`tlk_uart_tx`/`tlk_uart_rx`, `tlk_uart_tx_async`/`tlk_uart_rx_async`) with abort functions, and per-direction blocking, IRQ or DMA modes.
  - Added cyclic RX into a ring of buffers (`tlk_uart_rx_cycle`).
  - Added `tlk_uart_tx_panic`, which sends from a fault or assert handler, and the `TLK_UART_INVALID_ARG` status.
  - Split the RTS/CTS flow control into its own API (`tlk_uart_rts_start`/`tlk_uart_cts_start`).
  - Added the `uart_demo/echo_demo` and `uart_demo/ring_demo` samples, which replace `uart_demo`.
* [Logger]
  - Refactored the logger: the UART and USB backends are separate from the common sources, and log messages can be printed immediately or queued.
  - Added truncation and drop detection, and a panic level that prints through `tlk_uart_tx_panic`.
  - The debug options were regrouped under `TLK_DEBUG_*` (see BREAKING CHANGES).
* [GPIO]
  - Added GPIO auto-configuration (`TLK_GPIO_AUTO_CONFIG`) and an LED API (`TLK_API_LED`).
  - Added the debug GPIO API (`TLK_DEBUG_GPIO`) for driving spare pins while debugging.
* [Pinmux]
  - Added pinmux aliases, including debug GPIO aliases for the boards.
  - `pinmux.h` now has macros that tell whether a function or alias is assigned, so code can check it with `TLK_IS_ENABLED`.
  - Added pinmux reservation for peripherals. It can be turned off per pin group: ADC differential mode (`TLK_ADC_DIFF_RESERVE_PINMUX`), I2C (`TLK_I2C<n>_RESERVE_PINMUX`) and SPI MISO/IO2-IO3 (`TLK_SPI<n>_MISO_RESERVE_PINMUX`, `TLK_SPI<n>_IO23_RESERVE_PINMUX`).
* [Power Management]
  - Added the mtimer recovery: the mtimer state is saved before sleep and restored on wake-up. Saving and restoring from PM hooks is now safe.
* [USB]
  - Added the USB Mass Storage class to the tinyUSB port, with endpoint stall and control ZLP support in the USB drivers of all three cores.
  - Added a USB Mass Storage firmware update (DFU) to the MCUboot bootloader sample (`msc` config).
* [Modules]
  - MCUboot, the BLE controller and the BLE host are now modules under `modules/`, found by module autodiscovery like the other modules. The `subsystem/` directory is gone.
  - Projects can build against the modules installed in their own `modules/` folder (`TLK_PROJECT_MODULES`, on by default in projects created by the new project wizard).
* [Toolchain]
  - The toolchain is now chosen by each SoC series of the MCU package. The common `soc.yaml` no longer maps SoCs to toolchains.
* [Python]
  - The setup scripts check the Python version and install a supported one where possible.

### Bug Fixes
* Critical Bugs：
  - [UART]
    - Fixed the UART interrupt handling logic.
      - Impact Scope: Applications that use the UART in IRQ mode.
      - Update Recommendation: Mandatory update for UART users (requires the new UART API, see BREAKING CHANGES).
  - [Power Management]
    - The critical section now also covers the prevent-sleep check, so an interrupt can no longer slip in between the check and entering sleep.
      - Impact Scope: Applications that use the PM with peripherals that prevent sleep.
      - Update Recommendation: Recommended for every application that uses sleep.
* General Bugs：
  - [Linker]
    - Fixed the MCUboot linker error when the MCUboot module isn't installed.
  - [Kconfig]
    - Fixed the I2C Kconfig dependencies.
  - [Pinmux]
    - Renamed the GPIO "input no pull" pinmux function to a consistent name.
  - [tinyUSB]
    - Reverted the tinyUSB patch workaround.
  - [VS Code Extension]
    - Fixed switching between SDK and SRC installations, the cooperation with CMake and the SRC functionality.
    - Improved the Kconfig UX and updated the project Makefile.
  - [CI]
    - Fixed the `chip.config` insertion, the samples build and the fetching of submodules.

### BREAKING CHANGES
* Change Description: The UART API uses device pointers. Functions take `struct tlk_uart_device*` (e.g. `&tlk_uart0`) instead of a UART number, the TX/RX/flow-control configuration is split, and the old flow-control and IRQ helpers were removed.
  - Impact Scope: All application code that calls `tlk_uart_*`.
  - Update Recommendation: Port the code to the new `tlk_uart.h` API. `samples/uart_demo/echo_demo` and `samples/uart_demo/ring_demo` show the new usage.
* Change Description: The UART Kconfig options were reorganized per direction:
  - `TLK_UART_USE_BLOCKING/IRQ/DMA` → `TLK_UART_TX_BLOCKING/IRQ/DMA` and `TLK_UART_RX_BLOCKING/IRQ/DMA`
  - `TLK_UART_USE_FLOW_CONTROL`, `TLK_UART_RTS_TRIG_LEVEL` → `TLK_UART_FC_RTS`, `TLK_UART_FC_CTS`, `TLK_UART_FC_RTS_TRIG_LEVEL`
  - The per-instance `TLK_UART<n>_TX_*`/`RX_*`/`FLOW_CONTROL*`/`AC_*` options and `TLK_UART_USE_AUTO_CONFIG` were removed
  - Impact Scope: `prj.conf`, defconfigs and code that use the old UART options.
  - Update Recommendation: Set the new options in `prj.conf` (see the UART samples).
* Change Description: Critical print was removed. `TLK_CRITICAL_PRINT*` and `tlk_critical_print.h` are gone; use the logger's panic level and `tlk_uart_tx_panic` instead.
  - Impact Scope: Code and configs that use critical print.
  - Update Recommendation: Remove the `TLK_CRITICAL_PRINT*` options and switch to the logger.
* Change Description: The debug and logger options were regrouped. The `TLK_DEBUG_INTERFACES`, `TLK_DEBUG_LOG_CONSOLE` and `TLK_DEBUG_ASSERT` menus were replaced, and several options were renamed, e.g. `TLK_DEBUG_LOG_COLOR` → `TLK_DEBUG_LOG_COLORING`, `TLK_DEBUG_LOG_INTERFACE_USB_CDC` → `TLK_DEBUG_LOG_INTERFACE_USB`, `TLK_DEBUG_LOG_PERIODIC_PUMP_PERIOD` → `TLK_DEBUG_LOG_FLUSH_PERIOD`; the `TLK_DEBUG_LOG_PRIO_HIGH`/`LOW` priorities were replaced by `TLK_DEBUG_LOG_PRIO_QUEUED` (next to `TLK_DEBUG_LOG_PRIO_IMMEDIATE`), and `TLK_DEBUG_LOG_CONSOLE_ENABLE_CTRL_CALLBACK` was removed.
  - Impact Scope: Projects that configure logging or debug interfaces.
  - Update Recommendation: Reconfigure logging in menuconfig, or update `prj.conf` (see `samples/system_demo/log_demo`).
* Change Description: The MCU packages are locked to the SDK version. MCU packages 0.1.2 install only into UniSDK 0.4.1, and the earlier 0.1.1 packages were re-released to install only into UniSDK 0.4.0.
  - Impact Scope: Updating an SDK installation while keeping the installed MCU packages.
  - Update Recommendation: Install UniSDK 0.4.1, then install the 0.1.2 MCU packages into it.

### Note
* Development Note: The MCUboot bootloader sample needs the MCUboot module, and its `msc` config also needs a tinyUSB module with Mass Storage support. These module versions aren't published as packages yet, so in an installed SDK the sample can only be built from the SRC tree.
* Development Note: The TLSR9528A_DONGLE board has no pinmux definition, so samples that use LEDs or peripheral pins don't build for it.

### CodeSize

Full CI memory report for all samples and configs built in this release (sizes in bytes): {download}`memory_report.log <memory_report.log>`

Compared with v0.4.0, flash usage is lower for every sample present in both releases, by about 1.2-1.4 KB on average (up to 3.2 KB for `umode_demo`), mainly because critical print was removed and the UART driver changed. RAM grows by about 0.2 KB on average. `uart_demo` was replaced by `uart_demo/echo_demo` and `uart_demo/ring_demo`, and the `log_demo` configs were renamed.

```{literalinclude} memory_report.log
:language: text
```
