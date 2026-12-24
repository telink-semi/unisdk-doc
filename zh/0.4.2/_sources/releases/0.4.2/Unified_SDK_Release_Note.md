## V0.4.2(FR)

### Version
* SDK Version: unisdk V0.4.2
* Package Versions
  - MCU packages: B92 (TLSR922X/TLSR952X) 0.1.3, TL321X 0.1.3, TL721X 0.1.3, TL322X 0.1.0 (new)
  - Modules: ble_controller 0.2.1, ble_host 0.1.0 (new), freertos-kernel 0.1.0 (new), mcuboot 0.1.0 (new), mbedtls 0.1.2, tinyusb 0.1.2, flashdb 0.1.1 (unchanged)
  - The MCU packages are locked to this SDK: they declare `sdk: "0.4.2"`
* Chip Version
  - TLSR952x
  - TL721x A2
  - TL321x A0/A1
  - TL322x (preliminary support)
* Hardware EVK Version
  - TLSR952x: C1T266A20
  - TL721x: C1T314A20
  - TL321x: C1T331A20/C1T335A20

* Toolchain Version
  - TL321X/TL322X: TL32 ELF MCULIB V5 GCC14.2 (andes-riscv32-v5-gcc14.2)
  - TL721X/TLSR952X/TLSR922X: TL32 ELF MCULIB V5F GCC14.2 (andes-riscv32-v5f-gcc14.2)
  - Zephyr build (all series): Zephyr RISC-V64 SDK v0.17.0

<hr style="border-bottom:2.5px solid rgb(146, 240, 161)">

### Features
* [TL322X]
  - Added preliminary support for the dual-core TL322X (D25 and N22 cores) as a new MCU package, with the TL322X_EVK board.
  - Available drivers: GPIO, UART, DMA, clock, analog registers, stimer, power, power management and the mailbox between the cores. The N22 uses the GPIO, UART, DMA and power management of the D25 through remote calls.
  - Suspend and deep retention work with both cores: the chip sleeps only while the N22 is idle.
  - Each core can run its own application, and `make merged` creates one image of both (`build/merged.bin`). The new project script creates such projects with `--cores`.
  - Added the `pm_multicore_demo` sample.
* [FreeRTOS]
  - Added the FreeRTOS kernel (V11.3.2) as the `freertos-kernel` module for B92, TL321X, TL721X and the D25 core of TL322X.
  - Tickless idle: when all the tasks are blocked long enough, the idle task enters suspend or deep retention, and the tick count is corrected on wake-up.
  - One heap for the kernel, `malloc` and `new`, with static, dynamic or mixed allocation of the kernel objects.
  - The SDK drivers, the storage and the logger are synchronized between tasks, `tlk_api_sleep` delays the calling task, and tinyUSB runs in its own task.
  - Added the `freertos_demo/tasks`, `freertos_demo/isr_semaphore` and `freertos_demo/tickless_pm` samples.
* [BLE]
  - The BLE host is now available as a package (`ble_host`) with prebuilt libraries. It requires the `ble_controller` and `flashdb` packages.
  - The BLE controller 0.2.1 adds public HCI and power management headers.
  - Added the `hid_keyboard` sample: a BLE HID keyboard with bonds stored in flash that sleeps between the BLE events.
* [MCUboot]
  - The bootloader is now available as a package (`mcuboot`), including the USB Mass Storage firmware update.
* [Power Management]
  - Added `TLK_PM_RETENTION_MEMORY_MIN_SIZE`: the smallest retention memory size the chip supports that is not below it is selected, so one configuration works on chips with different sizes.
* [Memory]
  - Added the hardware stack protection: a check of the stack bounds (`TLK_MEMORY_STACK_BOUNDS_CHECK`) or recording of the lowest stack pointer (`TLK_MEMORY_STACK_TOS_CHECK`).
  - Added the heap configuration (`TLK_MEMORY_HEAP`, `TLK_MEMORY_HEAP_SIZE`).
* [Interrupts]
  - Added the software interrupt driver (`tlk_swi.h`), which replaces the PLIC SW driver (see BREAKING CHANGES).
  - Added `tlk_plic_interrupt_is_enabled`, `tlk_core_interrupt_is_enabled` and `tlk_mtimer_irq_enable`/`tlk_mtimer_irq_disable`.
  - Added the CLIC driver, used by the N22 core of TL322X.
* [Drivers]
  - The ADC, I2C and SPI drivers have an `INVALID_ARG` status, and the UART configuration functions return `TLK_UART_BUSY` during a transfer.
* [Build System]
  - Reworked the build: one orchestrator project handles the chip selection and Kconfig, and configures the application project of each CPU.
  - Added the support for multi-core SoCs.
  - Modules can ship prebuilt libraries, one per toolchain.

### Bug Fixes
* Critical Bugs：
  - [Power Management]
    - Fixed the handling of a wake-up source that is already active when the chip enters deep retention, including a hang on TL321X and TL721X when the wake-up GPIO is active.
      - Impact Scope: Applications that use deep retention.
      - Update Recommendation: Mandatory update for applications that use deep retention.
    - TL321X and TL721X: fixed the state restored after a deep retention wake-up: the PLIC interrupts (TL321X), the resume path (TL721X) and the SKE, whose missing state could hang the BLE pairing.
      - Impact Scope: Applications that use deep retention, especially with BLE.
      - Update Recommendation: Mandatory update for these applications.
* General Bugs：
  - [Clock]
    - B92: the MSPI/XIP clock now runs at 48 MHz, which code running from flash needs to keep a BLE connection.
  - [Power Management]
    - B92: fixed the deep retention wake-up time.
    - TL721X: the real wake-up source is kept after a suspend.
  - [RF]
    - B92: fixed the RX filter and the access code threshold for BLE.
  - [MCUboot]
    - The stack protection of the bootloader no longer stays active in the application.
  - [Package Manager]
    - The integrity check of installed packages ignores the line endings, so packages installed from git on Linux are no longer reported as modified.

### BREAKING CHANGES
* Change Description: The PLIC SW driver was replaced by the software interrupt driver. `tlk_plic_sw.h` → `tlk_swi.h`, `tlk_plic_sw_*` → `tlk_swi_*`, `TLK_PLIC_SW*` → `TLK_SWI*`, `TLK_PLIC_NEST_PLIC_SW` → `TLK_PLIC_NEST_SWI` and `TLK_MTIMER_IRQ_NEST_PLIC_SW` → `TLK_MTIMER_IRQ_NEST_SWI`. The claim and complete functions were removed, the driver handles them itself.
  - Impact Scope: Applications that use the software interrupt.
  - Update Recommendation: Rename the calls and options (see `samples/irq_demo`).
* Change Description: Dynamic memory allocation has to be enabled with `TLK_MEMORY_HEAP`, which replaces `ALLOW_DYNAMIC_MEMORY_ALLOCATION`. Without it, using `malloc` fails the link. The modules that need the heap select it.
  - Impact Scope: Applications that use `malloc` or `new`.
  - Update Recommendation: Set `CONFIG_TLK_MEMORY_HEAP=y` in `prj.conf`.
* Change Description: Renamed `TLK_STACK_STATISTIC` → `TLK_MEMORY_STACK_PAINTING`, the PM status `TLK_PM_SLEEP_WAKEUP_TRIGGER_PREVENT` → `TLK_PM_SLEEP_CANT_ENTER` and the type `tlk_func_isr_t` → `tlk_isr_func_t`.
  - Impact Scope: Code and configs that use the old names.
  - Update Recommendation: Use the new names.
* Change Description: Applications are configured through the orchestrator project (`cmake/orchestrator`), not directly with `cmake -S <application>`. The build output moved from `build/` to `build/<CPU>/`, e.g. `build/D25/Telink.bin`.
  - Impact Scope: Projects created with an earlier SDK, and scripts that call CMake directly or read the build output.
  - Update Recommendation: Create the project again with the new project wizard, or take over the Makefile of a new project. Update the paths of the images in your scripts.
* Change Description: The MCU packages are locked to the SDK version: B92, TL321X and TL721X 0.1.3 and TL322X 0.1.0 install only into UniSDK 0.4.2.
  - Impact Scope: Updating an SDK installation while keeping the installed MCU packages.
  - Update Recommendation: Install UniSDK 0.4.2, then install these MCU packages into it.

### Note
* Development Note: TL322X support is preliminary: RF, BLE, USB, crypto and the I2C, SPI, ADC and audio drivers aren't available yet. The CI samples and configs built for it are `gpio_demo`, `uart_demo`, `pm_demo` and `freertos_demo`.
* Development Note: On the N22 core of TL322X the UART driver has blocking modes only, so the `uart_demo` samples run on the D25 core only.
* Development Note: FreeRTOS can't be combined with the BLE controller or the BLE host yet.
* Development Note: With FreeRTOS and deep retention the heap has to be in the retention memory, so 32 KB of retention memory isn't enough.
* Development Note: The TLSR9528A_DONGLE board has no pinmux definition, so samples that use LEDs or peripheral pins don't build for it.

### CodeSize

Full CI memory report for all samples and configs built in this release (sizes in bytes, for TL322X the image of the D25 core): {download}`memory_report.log <memory_report.log>`

Compared with v0.4.1, flash usage of the samples present in both releases grows by about 0.2 KB on average (0.5 KB at most), and RAM usage is practically unchanged. The exceptions are `ble_controller_demo` and `ble_host_demo`, whose flash usage grows by 16-21 KB; their RAM usage grows by 6-8 KB on TL721X and TLSR952X and drops by 5-6 KB on TL321X. The `freertos_demo` samples, `hid_keyboard` and the `ret`, `non_ret` and `suspend` configs of `pm_demo` are new.

```{literalinclude} memory_report.log
:language: text
```
