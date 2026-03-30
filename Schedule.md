## Team Collaborators

- [@jordankooyman](https://github.com/jordankooyman) - sole contributor.

## GitHub Projects Page

> **[SPI Display Sprint Schedule](https://github.com/users/jordankooyman/projects/1/)**

---

## Sprint Schedule Overview (estimate)

| Sprint | Focus | Estimated Hours | Goal |
|--------|-------|-----------------|------|
| **Sprint 1** | RPi setup, RPiOS bring-up, Display bring-up | **10-18 hrs** | Board configured, SPI wiring confirmed, LD7138 initializes and displays pixels on RPiOS |
| **Sprint 2** | Buildroot integration & graphics layer | **15-22 hrs** | Working Buildroot image boots on RPi4B; SPI/HAL implementation; Graphics primitives started|
| **Sprint 3** | Demo application & final polish | **10-18 hrs** | Graphics primitives completed; Library & demo running under Buildroot; code documentation polished |
| **Total** | | **35-58 hrs** | - |

> **Development strategy:** Initial development is done on Raspberry Pi OS (Debian-based, native toolchain, easy to iterate) to bring up the hardware and get the library working end-to-end. Once the code is confirmed functional, it is migrated into a Buildroot external package. This avoids the overhead of cross-compilation and SD card reflashing during the most exploratory, hardware-facing phase of work.

---

## Sprint 1 - RPi Setup, RPiOS Bring-Up & Display Bring-Up

**Goal:** Board set up and configured with RPiOS, SPI wiring confirmed, Display wiring confirmed, LD7138 initializes and writes pixels to the display - all running natively on Raspberry Pi OS for fast iteration.

**Sprint 1 estimated total: 10-18 hours**

### [Raspberry Pi 4B Hardware Setup and RPiOS Installation](https://github.com/jordankooyman/ld7138-userspace-driver/issues/1)

### [Wire LD7138 to RPi4B and Confirm SPI Connectivity](https://github.com/jordankooyman/ld7138-userspace-driver/issues/2)

---

## Sprint 2 - Buildroot Setup, SPI/HAL Implementation, & Graphics Layer

**Goal:** Build a minimal Buildroot image for RPi4B, write and test the LD7138 library, and confirm it runs correctly on hardware. Start the graphics layer.

**Sprint 2 estimated total: 15-22 hours**

### [Implement SPI/GPIO Abstraction Layer (Linux spidev + libgpiod)](https://github.com/jordankooyman/ld7138-userspace-driver/issues/3)

### [Implement LD7138 HAL: Initialization Sequence and Framebuffer Write](https://github.com/jordankooyman/ld7138-userspace-driver/issues/4)

### [Implement Graphics Layer (draw_pixel, fill_screen, draw_rect)](https://github.com/jordankooyman/ld7138-userspace-driver/issues/5)

### [Set Up Buildroot Environment for RPi4B](https://github.com/jordankooyman/ld7138-userspace-driver/issues/6)

---

## Sprint 3 - Demo Application & Final Polish

**Goal:** Graphics layer completed and fully tested. Demo written. Library & demo running under Buildroot. Code documentation polished.

**Sprint 3 estimated total: 10-18 hours**

### [Implement Graphics Layer (draw_pixel, fill_screen, draw_rect)](https://github.com/jordankooyman/ld7138-userspace-driver/issues/5)

### [Create Buildroot External Package for LD7138 Library](https://github.com/jordankooyman/ld7138-userspace-driver/issues/7)

### [Develop Demo Application](https://github.com/jordankooyman/ld7138-userspace-driver/issues/8)

### [Code Cleanup & Documentation](https://github.com/jordankooyman/ld7138-userspace-driver/issues/9)

---

## AI Assistance Log

Links to AI chatbot conversations used in developing this document and the project plan:

| Date | Tool | Topic / Link |
|------|------|-------------|
| 2026-03-06 | Claude (claude.ai) | Initial proposal drafting, schedule and overview writing, timeline estimation - [https://claude.ai/share/a267eef2-ef16-4761-8308-0fcea6868335](https://claude.ai/share/a267eef2-ef16-4761-8308-0fcea6868335) |
| | | |

<!--Add a new row for each AI-assisted session related to scheduling, issue writing, or project planning.-->