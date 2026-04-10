## Project Goals and Motivation

The goal of this project is to develop a **userspace display library** for the ~~**LD7138**, a 128x128 pixel 65K-color OLED display controller/driver IC manufactured by LDT Inc~~ ILI9488, a popular 320x480 Color TFT LCD driver IC with some Linux drivers and thorough microcontroller drivers. ~~No existing Linux (or other open source) driver exists for this IC, making it a greenfield implementation.~~ The library will enable a Raspberry Pi 4 Model B to communicate with the ~~LD7138~~ ILI9488 over SPI using Linux's existing `spidev` kernel driver and `libgpiod` for GPIO control, rendering pixel data to the display entirely from userspace.

The motivation is to gain hands-on experience integrating a ~~novel~~ display IC into a Linux embedded system - including reading and translating a hardware datasheet into an initialization sequence, managing SPI command/data framing via GPIO, and structuring portable embedded C code with a clean hardware abstraction boundary. A layered architecture is used so that the SPI/GPIO platform layer can later be replaced to port the library to other platforms (e.g., Arduino/ESP32) without touching the display logic.

Since the LD7138 display cannot be made functional in the time available, due to lacking supporting documentation around the display module itself, with the LD7138 driver IC integrated, the project has documented all findings for the novel display and has fallen back to using a much more common SPI display (ILI9488) and proceed with development using that proven hardware to still explore the same concepts but not produce a novel product.

This project has made extensive use of AI tools for development, debugging, and documentation in order to achieve as much as possible in the limited time available as an individual project. Links or chat exports are provided for all chat sessions and a note is included everywhere AI was used.

### Why Userspace (`spidev`) Instead of a Kernel Driver

> **Design Decision Note:** A kernel-space driver (e.g., registering with the Linux framebuffer subsystem `fbdev`, or writing a custom `spi_driver`) would be the more "Linux-correct" approach for a production display driver. However, for the scope of this solo course project, the userspace `spidev` approach was deliberately chosen for the following reasons:
>
> 1. **Scope management** - Writing a correct `fbdev` or DRM/KMS kernel driver from scratch is substantial work on its own, separate from the display IC bring-up work. Combining both in a solo 30-45 hour project would make it very difficult to produce a working, complete result.
> 2. **Faster iteration** - Userspace code can be edited, compiled, and run without rebooting or reloading kernel modules, which significantly shortens the debug loop when working through an untested initialization sequence from a datasheet.
> 3. **Future portability goal** - The primary long-term goal is a library portable to Arduino/ESP32, which have no kernel. A userspace library with a clean HAL boundary achieves this directly; a kernel driver would need to be fully rewritten for that portability goal.
> 4. **`spidev` is a legitimate Linux interface** - The `spidev` driver is a mainline, well-supported kernel interface specifically designed for userspace SPI access. Using it is the intended approach for exactly this use case.
>
> A future extension could wrap this library behind a thin `fbdev` kernel shim, but that is out of scope here.

### System Architecture Diagram

```
+-------------------------------------------------------+
|               Userspace Library (C)                   |
|                                                       |
|  +-----------------+    +-------------------------+   |
|  |  Graphics Layer |    |     ILI9488 HAL Layer   |   |
|  |                 |    |  (command encoder,      |   |
|  |  draw_pixel()   |───▶|   framebuffer mgmt,    |   |
|  |  draw_rect()    |    |   init sequence,        |   |
|  |  fill_screen()  |    |   RGB565 pixel writes)  |   |
|  +-----------------+    +----------+--------------+   |
|                                    |                  |
|                     +--------------▼--------------+   |
|                     |  SPI/GPIO Abstraction Layer |   |
|                     |  (Linux: spidev ioctl,      |   |
|                     | libgpiod for RESET & DC/RS) |   |
|                     +--------------+--------------+   |
+------------------------------------|-----------------+
                                     |
                      +--------------▼--------------+
                      |  Kernel (unmodified)        |
                      |  spidev + spi-bcm2835       |
                      |  gpiolib / gpiochip         |
                      +-------------+---------------+
                                    | SPI Bus + GPIO pins
                                    |
                                    |
                                    |
                                ILI9488 IC
                                    |
                             TFT LCD (320x480)
```

**Data flow:**

1. **Display Initialized** - Initializes SPI and GPIO, then performs display initialization sequence
2. **Graphics drawn to framebuffer in memory or directly to display** - Framebuffer allows for significantly more advanced graphics and decouples graphics computation time from display writing, but direct functions for basic operations do exist and may be optimal for some tasks.
3. **Framebuffer gets flushed to display** - Framebuffer tracks changes roughly and can do a partial flush/write to display of only changed region or full buffer flush/write to display as desired.

***

1. User uses Graphics functions and hal_init_display
2. Graphics functions interface to display using display HALfunctions
3. Display HAL functions interface to hardware using SPI library functions to send communication packets
4. SPI library maps standard library functions to spidev and gpiod calls, platform dependent

---

## Target Build System

**Buildroot**

The project uses Buildroot to produce a minimal Linux system image for the Raspberry Pi 4 Model B. A custom Buildroot external package builds and deploys the userspace library and demo application. Initial development was performed on Raspberry Pi OS for rapid iteration before migrating to the Buildroot image.

---

## Hardware Platform

**Raspberry Pi 4 Model B**

Natively supported by Buildroot via the `raspberrypi4_64` defconfig. The BCM2711 SoC includes the `spi-bcm2835` SPI controller driver in mainline Linux, exposed to userspace via `/dev/spidev0.0`. GPIO is accessed via `libgpiod` and `/dev/gpiochip0`.

**Target Display IC:** ~~LDT LD7138~~ ILI9488

- ~~128(RGB) x 128~~ 320(RGB) x 480 pixel resolution
- Serial interface: SPI-compatible
- VDD: 3.3-5.0V (compatible with RPi 3.3V GPIO)
- Control pins: CS (chip select), Data/Command (communication type), Reset (hardware reset)

---

## Open Source Projects

- **[Linux `spidev` kernel driver](https://github.com/torvalds/linux/blob/master/drivers/spi/spidev.c)** - mainline kernel driver exposing SPI bus access to userspace via `/dev/spidev0.x`. Used as-is; no modifications.
- **[`libgpiod`](https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git/)** - mainline Linux userspace GPIO library used to control the command/data and reset pins. Available as a standard Buildroot package (`BR2_PACKAGE_LIBGPIOD`), but 2024 Buildroot branch uses v1 so had to manually update package to v2.
- **[Buildroot](https://github.com/buildroot/buildroot)** - embedded Linux build system. Standard packages used to configure the kernel, rootfs, and cross-toolchain.
- **[TFT_eSPI](https://github.com/Bodmer/TFT_eSPI)** - A complete ILI9488 implementation to test hardware to ensure everything is working before development work on custom code begins, targeting 32-bit microcontrollers such as the ESP32-S3.
- **[6x8 Pixel Font](https://github.com/idispatch/raster-fonts/blob/master/font-6x8.c)** - A complete ASCII pixel font in 6x8 size (repo has many sizes, only used this size). Imported directly and adapted into my code base.

No third-party display driver libraries are used. The ~~LD7138~~ ILI9488 command encoder and graphics layer are implemented from scratch based on the datasheet and testing, with only minor references against the TFT_eSPI library done to save on substantial debugging time.

---

## Previous Assignment Content

- **Buildroot custom package structure** - the external tree pattern (`Config.in`, `external.mk`, `*.mk`) established in prior assignments is reused directly to package the userspace library and demo application.
- **Userspace C application structure** - patterns from prior assignment userspace applications (such as Makefile) serve as a starting point for the library and demo app build systems.
- **Kernel Driver interaction** - how to interact with kernel modules from user space applications

---

## Previously Discussed Course Content Used in This Project

| Course Topic | How It Is Used |
|---|---|
| Buildroot custom packages | Custom external package builds and deploys the ~~LD7138~~ ILI9488 library and demo app into the Buildroot image |
| Kernel modules & device drivers | `spidev` and `spi-bcm2835` are existing kernel drivers this project depends on; configuring them in Buildroot's config is required through a rootfs overlay |
| Linux device interfaces | `ioctl()` on `/dev/spidev0.0` and the `libgpiod` API are the primary kernel interfaces used |
| Cross-compilation & toolchains | Buildroot's aarch64 cross-toolchain is used to compile the userspace library for the RPi4B |

---

## New Content Not Yet Covered in the Course

- **`spidev` userspace SPI API** - using `ioctl(SPI_IOC_MESSAGE)` and `struct spi_ioc_transfer` to perform SPI transactions from userspace; configuring SPI mode, bit order, and clock frequency via `ioctl` flags.
- **`libgpiod` API** - using `gpiod_chip_open()`, `gpiod_line_request_output()`, and `gpiod_line_set_value()` to control GPIO pins from userspace without relying on the deprecated sysfs GPIO interface.
- **Display initialization sequences** - translating the ~~LD7138~~ ILI9488 datasheet command register table, reset procedure, and application guide into a working C initialization sequence with correct reset timing and power-on ordering.
- **Display Hardware Bringup** - design, build, and test the interface circuit to connect the display module to the Raspberry Pi 4
- **RGB565 framebuffer management** - managing a ~~128x128x2~~ 320x480x2 (or larger) byte software framebuffer in userspace and efficiently transferring it to the IC's GRAM via bulk SPI writes.

---

## Shared Material

This project is not reusing any previous course content and is not being done in combination with any other courses.

---

## Source Code Organization

**a. Buildroot implementation:** This repository ([Buildroot repo](https://github.com/cu-ecen-aeld/final-project-jordankooyman))
```
final-project-jordankooyman/
├── base_external/               # Buildroot external tree
│   ├── board/rpi4/              # Boot config, cmdline, post-image script
│   ├── configs/                 # Buildroot defconfig
│   ├── package/ili9488/         # Custom Buildroot package for the driver
│   ├── patches/libgpiod/        # libgpiod v2 package files (overrides v1)
│   └── rootfs_overlay/          # Files copied into the rootfs at build time
│       └── etc/
│           ├── init.d/S99ili9488  # Autostart script for the demo
│           └── inittab
├── build.sh                     # Full build script (submodule init + make)
├── clean.sh                     # Clean build output
├── restore-libgpiod.sh          # Copies libgpiod v2 files into buildroot tree
├── save-libgpiod.sh             # Saves current libgpiod files back to patches/
├── shared.sh                    # Common variables used by build scripts
└── README.md
```

**b. Additional repository:** [ILI9488 Linux User Space Interface Driver](https://github.com/jordankooyman/ili9488-userspace-driver)
```
ili9488-userspace-driver/
├── include/
│   ├── config.h
│   ├── ili9488_spi.h
│   ├── ili9488_hal.h
│   ├── ili9488_gfx.h
│   └── ili9488_fnt.h
├── src/
│   ├── ili9488_spi.c
│   ├── ili9488_hal.c
│   ├── ili9488_gfx.c
│   └── ili9488_fnt.c
├── demo/
│   ├── main.c                      # Demo application
│   └── Makefile
├── docs/
│   ├── wiring.md
│   ├── implementation-guide.md
│   ├── command-reference.md
│   └── graphics-guide.md
└── tests/
    ├── init_test_1.sh
    ├── init_test_2.py
    ├── init_test_3.py
    └── ESP32_ILI9488_Display_Test/ # Arduino IDE Project for display hardware testing with ESP32
```

**c. Additional repository:** [LD7138 Linux User Space Interface Driver](https://github.com/jordankooyman/ld7138-userspace-driver)
```
/
├── README.md                        # links to Project Overview wiki
├── tests/
│   ├── init_test_1.sh               # Shell Commands to Run to ensure environment is set up
│   ├── init_test_2.py               # Basic python script to test SPI is operational through loopback test
│   ├── init_test_3.py               # Basic python script to test GPIO pin control is operational
│   └── init_test_4.c                # Basic C program to initialize LD7138 and draw solid colors to screen to test functionality
└── docs/
    ├── wiring.md                    # RPi4B GPIO pin mapping to LD7138
    ├── LD7138_datasheet.pdf
    ├── debug_log.md
    ├── Display Circuit.png
    ├── Display Driver Block Diagram.png
    ├── Display Product Specs.png
    ├── Display in Test Circuit.jpg
    ├── Full Test Circuit.jpg
    ├── LD7138 Display Circuit Interface Sketch.jpg
    ├── LD7138 Display Diagram.png
    ├── LD7138 Display Pinout.png
    └── Transparent OLED Display Module.jpg
```
---

## Schedule

See the [Schedule Page](https://github.com/cu-ecen-aeld/final-project-jordankooyman/wiki/Schedule) for Sprint breakdown, issues, and status.

---

## Team Members

- [@jordankooyman](https://github.com/jordankooyman)

---

## Future Work

- Add integer scaling to text rendering functions
- Add additional fonts/sizes to text rendering
- Improve modularity of wiring configuration used in SPI layer
- Add additional graphics functions to graphics library
- Improve dirty region tracking in framebuffer
- Use the graphics interface to implement a game or UI, add GPIO-based inputs for user control (interactive demo or more)
- Revisit LD7138 display and get hardware finalized
- Thoroughly review/revise/test LD7138 startup sequence code to get display functional
- Write HAL layer for LD7138, compatible with ILI9488 HAL layer interfaces
- Port LD7138 to microcontroller, ideally interfacing with existing common libraries for displays such as TFT_eSPI or similar

## Student Video Demos

[Jordan Demo Video](https://github.com/cu-ecen-aeld/final-project-jordankooyman/wiki/Jordan's-Final-Project-Video)

## AI Assistance Log

Links to AI chatbot conversations used in developing this document:

| Date | Tool | Topic / Link |
|------|------|-------------|
| 2026-03-06 | Claude (claude.ai) | Userspace vs. kernel driver Architecture Layout and Comparison - [https://claude.ai/share/7987a27a-8f37-41e5-bca1-95ed375d7dba](https://claude.ai/share/7987a27a-8f37-41e5-bca1-95ed375d7dba) |
| 2026-03-06 | Claude (claude.ai) | Initial proposal drafting, schedule and overview writing, timeline estimation - [https://claude.ai/share/a267eef2-ef16-4761-8308-0fcea6868335](https://claude.ai/share/a267eef2-ef16-4761-8308-0fcea6868335) |
| | | |

<!--Add a new row for each AI-assisted session related to this document's content.-->
