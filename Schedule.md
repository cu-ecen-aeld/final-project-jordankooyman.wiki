## Team Collaborators

- [[@jordankooyman](https://github.com/jordankooyman)](https://github.com/jordankooyman) - sole contributor.

## GitHub Projects Page

> **[Link to GitHub Projects board - add after creation]**
>
> Reference example: [[cu-ecen-aeld Project #17](https://github.com/orgs/cu-ecen-aeld/projects/17)](https://github.com/orgs/cu-ecen-aeld/projects/17)

---

## Sprint Schedule Overview

| Sprint | Focus | Estimated Hours | Goal |
|--------|-------|-----------------|------|
| **Sprint 1** | RPi setup, RPiOS bring-up, SPI/HAL implementation | **18-28 hrs** | Board configured, SPI wiring confirmed, LD7138 initializes and displays pixels on RPiOS |
| **Sprint 2** | Buildroot integration & graphics layer | **9-14 hrs** | Working Buildroot image boots on RPi4B with LD7138 library installed; graphics primitives complete |
| **Sprint 3** | Demo application & final polish | **8-12 hrs** | Compelling demo running under Buildroot; code documented and ready for peer review |
| **Total** | | **35-54 hrs** | - |

> **Sprint 2 balance note:** Sprint 2 is currently lighter than Sprint 1. If Sprint 1 runs long (particularly Issue #3 - the LD7138 initialization sequence - which carries the most uncertainty), Issue #4 (graphics layer) is a natural candidate to slide into Sprint 2. This rebalancing can be done once Sprint 1 progress is clearer.

> **Development strategy:** Initial development is done on Raspberry Pi OS (Debian-based, native toolchain, easy to iterate) to bring up the hardware and get the library working end-to-end. Once the code is confirmed functional, it is migrated into a Buildroot external package. This avoids the overhead of cross-compilation and SD card reflashing during the most exploratory, hardware-facing phase of work.

---

## Sprint 1 - RPi Setup, RPiOS Bring-Up & SPI/HAL Implementation

**Goal:** Board set up and configured with RPiOS, SPI wiring confirmed, LD7138 initializes and writes pixels to the display - all running natively on Raspberry Pi OS for fast iteration.

**Sprint 1 estimated total: 18-28 hours**

---

### Issue #1 - Raspberry Pi 4B Hardware Setup and RPiOS Installation

**Assigned to:** [[@jordankooyman](https://github.com/jordankooyman)](https://github.com/jordankooyman)
**Sprint:** 1
**Estimated effort:** 2-4 hours

**Description:**
Set up the Raspberry Pi 4 Model B hardware, flash Raspberry Pi OS (64-bit) to a microSD card, complete initial configuration, and verify the board is accessible via SSH or serial console for development.

**Definition of Done (DoD):**

- [ ] Raspberry Pi OS (64-bit, Lite or Desktop) flashed to microSD card using Raspberry Pi Imager or equivalent
- [ ] RPi4B boots successfully and reaches a login prompt
- [ ] SSH access is confirmed from the development machine (hostname, user, and key-based auth configured)
- [ ] System clock is set correctly and `apt update && apt upgrade` completes without errors
- [ ] `git`, `gcc`, `make`, `libgpiod-dev`, `linux-headers-$(uname -r)` installed and verified
- [ ] A working directory / git repository is initialized on the board or accessible via network share

**Blockers:** None - first task.

---

### Issue #2 - Wire LD7138 to RPi4B and Confirm SPI Connectivity

**Assigned to:** [[@jordankooyman](https://github.com/jordankooyman)](https://github.com/jordankooyman)
**Sprint:** 1
**Estimated effort:** 2-3 hours
**Blocked by:** Issue #1 (board must be set up and accessible)

**Description:**
Physically wire the LD7138 display module to the Raspberry Pi 4B SPI0 bus. Enable `spidev` in RPiOS (`dtparam=spi=on` in `/boot/config.txt`) and confirm `/dev/spidev0.0` is present. Use a simple loopback or `spidev_test` utility to verify the SPI bus is functional before writing any display code.

**Definition of Done (DoD):**

- [ ] LD7138 wired to RPi4B: MOSI, SCLK, CSB (CE0), A0 (GPIO), RSTB (GPIO)
- [ ] `dtparam=spi=on` confirmed in `/boot/config.txt` and system rebooted
- [ ] `/dev/spidev0.0` is present on the running RPiOS system
- [ ] `spidev_test` or equivalent confirms SPI bus is not returning errors
- [ ] Pin mapping table (RPi4B GPIO header pin -> LD7138 signal) committed to `docs/wiring.md` in the repository

**Blockers:** Issue #1.

---

### Issue #3 - Implement SPI/GPIO Abstraction Layer (Linux spidev + libgpiod)

**Assigned to:** [[@jordankooyman](https://github.com/jordankooyman)](https://github.com/jordankooyman)
**Sprint:** 1
**Estimated effort:** 3-5 hours
**Blocked by:** Issue #2 (SPI bus must be confirmed working)

**Description:**
Implement the SPI/GPIO platform abstraction layer (`ld7138_spi_linux.c`) that wraps `ioctl(SPI_IOC_MESSAGE)` for SPI transfers and `libgpiod` for controlling the A0 (command/data select) and RSTB (reset) GPIO pins. This is the only platform-specific code in the project - everything above it is portable.

**Definition of Done (DoD):**

- [ ] `spi_open()` opens `/dev/spidev0.0` and configures SPI mode, bits-per-word, and max speed via `ioctl`
- [ ] `spi_write_command(uint8_t cmd)` sets A0 low via `libgpiod`, then sends the byte via `ioctl(SPI_IOC_MESSAGE)`
- [ ] `spi_write_data(uint8_t *buf, size_t len)` sets A0 high, then sends the buffer
- [ ] `gpio_reset()` pulses RSTB low for the required duration (per datasheet §8 timing)
- [ ] All functions return error codes; errors are logged to stderr
- [ ] Layer compiles and links on RPiOS with `libgpiod` (`sudo apt install libgpiod-dev`)

**Blockers:** Issue #2.

---

### Issue #4 - Implement LD7138 HAL: Initialization Sequence and Framebuffer Write

**Assigned to:** [[@jordankooyman](https://github.com/jordankooyman)](https://github.com/jordankooyman)
**Sprint:** 1
**Estimated effort:** 6-10 hours
**Blocked by:** Issue #3 (SPI/GPIO layer must be functional)

**Description:**
Implement `ld7138_hal.c`: the hardware reset + power-on initialization sequence, and a function to write a full 128x128 RGB565 framebuffer to the display's GRAM. This requires careful reading of the LD7138 datasheet §5 (command registers), §7 (software reset), §8 (hardware reset), and §11 (application guide).

**Definition of Done (DoD):**

- [ ] `ld7138_init()` performs: hardware reset via RSTB, software reset (`0x01`), oscillator/timing config, set column address (`0x06`), set row address (`0x07`), set write direction (`0x09`), set color depth, display-on (`0x02`)
- [ ] `ld7138_write_framebuffer(uint16_t *fb)` sets address window to full 128×128 and streams 32,768 bytes of RGB565 pixel data with A0 high
- [ ] Solid-color fill test (red, green, blue) visually confirms the display initializes and renders correctly
- [ ] No SPI transfer errors or segfaults during the test
- [ ] Initialization sequence and any deviations from the datasheet are documented in code comments

**Blockers:** Issue #3.

---

### Issue #5 - Implement Graphics Layer (draw_pixel, fill_screen, draw_rect)

**Assigned to:** [[@jordankooyman](https://github.com/jordankooyman)](https://github.com/jordankooyman)
**Sprint:** 1
**Estimated effort:** 3-4 hours
**Blocked by:** Issue #4 (framebuffer write must be working)

> **Note:** This issue is a candidate to move to Sprint 2 if Sprint 1 runs long, particularly if Issue #4 takes longer than expected. The graphics layer has no hardware uncertainty - it is pure C - so it can be deferred without risk.

**Description:**
Implement `ld7138_gfx.c`: a software framebuffer and basic drawing primitives that operate on it. The graphics layer writes to an in-memory `uint16_t fb[128*128]` array; the caller flushes to the display with `ld7138_write_framebuffer()`.

**Definition of Done (DoD):**

- [ ] `gfx_fill(uint16_t color)` fills the entire framebuffer with a solid color
- [ ] `gfx_draw_pixel(int x, int y, uint16_t color)` sets a single pixel with bounds checking
- [ ] `gfx_draw_rect(int x, int y, int w, int h, uint16_t color)` draws a filled rectangle
- [ ] RGB565 color packing helper macro (e.g., `RGB565(r, g, b)`) defined in the header
- [ ] A test program exercises all three functions and produces correct visual output on the display

**Blockers:** Issue #4.

---

## Sprint 2 - Buildroot Integration & Graphics Layer

**Goal:** Build a minimal Buildroot image for RPi4B, cross-compile and package the LD7138 library, and confirm it runs correctly on hardware. Complete the graphics layer if deferred from Sprint 1.

**Sprint 2 estimated total: 9-14 hours** *(+3-4 hrs if Issue #5 is deferred here)*

---

### Issue #6 - Set Up Buildroot Environment for RPi4B

**Assigned to:** [[@jordankooyman](https://github.com/jordankooyman)](https://github.com/jordankooyman)
**Sprint:** 2
**Estimated effort:** 3-5 hours

> **Note:** This issue has no dependency on the display code and can be started at any time - even in parallel with Sprint 1 - if capacity allows.

**Description:**
Configure a Buildroot build targeting the Raspberry Pi 4 Model B (`raspberrypi4_64` defconfig). Enable `spidev`, `libgpiod`, and SSH or serial console access. Verify the image boots and `/dev/spidev0.0` is present.

**Definition of Done (DoD):**

- [ ] `raspberrypi4_64_defconfig` builds a bootable SD card image without errors
- [ ] `dtparam=spi=on` applied via Buildroot RPi config fragment or `config.txt` overlay
- [ ] `CONFIG_SPI_SPIDEV=y` and `CONFIG_SPI_BCM2835=y` confirmed in kernel config
- [ ] `BR2_PACKAGE_LIBGPIOD=y` enabled in Buildroot config
- [ ] System boots, shell accessible (serial or SSH), and `/dev/spidev0.0` is present
- [ ] Buildroot `.config` and any config fragments committed to the repository

**Blockers:** None.

---

### Issue #7 - Create Buildroot External Package for LD7138 Library

**Assigned to:** [[@jordankooyman](https://github.com/jordankooyman)](https://github.com/jordankooyman)
**Sprint:** 2
**Estimated effort:** 3-5 hours
**Blocked by:** Issues #5 and #6 (library source complete; Buildroot environment working)

**Description:**
Create a Buildroot external tree with a custom package (`ld7138.mk`) that cross-compiles the LD7138 userspace library and installs it into the target rootfs. Confirm the library and a minimal test binary are present on the Buildroot image and function correctly on hardware.

**Definition of Done (DoD):**

- [ ] `buildroot-external/` structure (`Config.in`, `external.mk`, `package/ld7138/`) committed to repo
- [ ] `BR2_EXTERNAL` points to the external tree; package appears in `make menuconfig`
- [ ] Package cross-compiles cleanly for `aarch64` using the Buildroot toolchain
- [ ] Library and test binary are present in the Buildroot target rootfs
- [ ] Test binary runs on the Buildroot image and produces correct display output on hardware
- [ ] No missing library errors at runtime (`libgpiod.so` present on target)

**Blockers:** Issues #5 and #6.

---

## Sprint 3 - Demo Application & Final Polish

**Goal:** Build a compelling demo application running under Buildroot, clean up the codebase, and prepare for peer review.

**Sprint 3 estimated total: 8-12 hours**

---

### Issue #8 - Develop Demo Application

**Assigned to:** [[@jordankooyman](https://github.com/jordankooyman)](https://github.com/jordankooyman)
**Sprint:** 3
**Estimated effort:** 5-8 hours
**Blocked by:** Issue #7 (Buildroot package working end-to-end)

**Description:**
Develop a demo application (`demo/main.c`) that showcases the LD7138 library in a visually interesting way under the Buildroot image. The demo should exercise multiple graphics primitives and run as a standalone binary.

**Definition of Done (DoD):**

- [ ] Demo application compiles via the Buildroot package and runs on hardware without errors
- [ ] Demo exercises at minimum: `fill_screen`, `draw_rect`, and `draw_pixel` with multiple colors
- [ ] Demo runs to completion without crashes or display artifacts
- [ ] Demo binary is included in the Buildroot package and auto-installed to target rootfs
- [ ] A short video or photo of the demo running on hardware is linked from the Project Overview wiki

**Blockers:** Issue #7.

---

### Issue #9 - Code Cleanup, Documentation, and Peer Review Prep

**Assigned to:** [[@jordankooyman](https://github.com/jordankooyman)](https://github.com/jordankooyman)
**Sprint:** 3
**Estimated effort:** 3-4 hours
**Blocked by:** Issue #8 (all implementation complete)

**Description:**
Final cleanup pass: ensure all source files are commented, README and wiki pages are up to date, repository structure matches the layout described in the Project Overview, and the submission meets all peer review rubric requirements.

**Definition of Done (DoD):**

- [ ] All public API headers (`ld7138_hal.h`, `ld7138_spi.h`, `ld7138_gfx.h`) have function-level comments
- [ ] `README.md` links to the Project Overview wiki page
- [ ] Project Overview wiki contains all required sections per the assignment rubric
- [ ] Schedule page issues are up to date with final status
- [ ] Repository is public and accessible for peer review
- [ ] Final project course page updated with project entry

**Blockers:** Issue #8.

---

## AI Assistance Log

Links to AI chatbot conversations used in developing this document and the project plan:

| Date | Tool | Topic / Link |
|------|------|-------------|
| 2026-03-06 | Claude (claude.ai) | Initial proposal drafting, schedule and overview writing, timeline estimation - [https://claude.ai/share/a267eef2-ef16-4761-8308-0fcea6868335](https://claude.ai/share/a267eef2-ef16-4761-8308-0fcea6868335) |
| | | |

<!--Add a new row for each AI-assisted session related to scheduling, issue writing, or project planning.-->