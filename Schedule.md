## Team Collaborators

- [@jordankooyman](https://github.com/jordankooyman) - sole contributor.

## GitHub Projects Page

> **[SPI Display Sprint Schedule](https://github.com/users/jordankooyman/projects/1/)**

---

## Sprint Schedule Overview

| Sprint | Focus | Hours | Goal |
|--------|-------|-------|------|
| **Sprint 1** | RPi setup, RPiOS bring-up, Display bring-up | **16 hrs** | Board configured, SPI wiring confirmed, LD7138 initializes and displays pixels on RPiOS |
| **Sprint 2** | Buildroot integration & graphics layer | **20 hrs** | Working Buildroot image boots on RPi4B; SPI/HAL implementation; ILI9488 Display working |
| **Sprint 3** | Demo application & final polish | **16 hrs** | Graphics primitives completed; Library & demo running under Buildroot; code documentation polished |
| **Total** | | **52 hrs** | - |

> **Development strategy:** Initial development is done on Raspberry Pi OS (Debian-based, native toolchain, easy to iterate) to bring up the hardware and get the library working end-to-end. Once the code is confirmed functional, it is migrated into a Buildroot external package. This avoids the overhead of cross-compilation and SD card reflashing during the most exploratory, hardware-facing phase of work.

Future work ideas can be found [here](https://github.com/cu-ecen-aeld/final-project-jordankooyman/wiki/Project-Overview#future-work).

---

## Sprint 1 - RPi Setup, RPiOS Bring-Up & Display Bring-Up

**Goal:** Board set up and configured with RPiOS, SPI wiring confirmed, Display wiring confirmed, LD7138 initializes and writes pixels to the display - all running natively on Raspberry Pi OS for fast iteration. Due to LD7138 issues, revised to getting documentation cleaned up and pivoting to fallback display

**Sprint 1 total: 16 hours**

### [Raspberry Pi 4B Hardware Setup and RPiOS Installation](https://github.com/jordankooyman/ld7138-userspace-driver/issues/1)

### [Wire LD7138 to RPi4B and Confirm SPI Connectivity](https://github.com/jordankooyman/ld7138-userspace-driver/issues/2)

### [Confirm Display Functionality](https://github.com/jordankooyman/ld7138-userspace-driver/issues/10)

### [Fallback: Create New Repo and update documentation for backup display plan](https://github.com/jordankooyman/ld7138-userspace-driver/issues/12)

---

## Sprint 2 - Fallback Display Setup & Basic Implementation, Buildroot Setup, & Graphics Layer

**Goal:** Build a minimal Buildroot image for RPi4B, write and test the ~~LD7138~~ ILI9488 library, and confirm it runs correctly on hardware. Start the graphics layer.

**Sprint 2 total: 20 hours**

### [Wire ILI9488 to RPi4 and confirm functionality](https://github.com/jordankooyman/ili9488-userspace-driver/issues/7)

### [Implement SPI/GPIO Abstraction Layer (Linux spidev + libgpiod)](https://github.com/jordankooyman/ili9488-userspace-driver/issues/1)

### [Implement ILI9488 HAL: Initialization Sequence and Control Commands](https://github.com/jordankooyman/ili9488-userspace-driver/issues/8)

### [Set Up Buildroot Environment for RPi4B](https://github.com/jordankooyman/ili9488-userspace-driver/issues/2)

---

## Sprint 3 - Demo Application & Final Polish

**Goal:** Buildroot image fully working. Graphics layer completed and fully tested. Demo written. Library & demo running under Buildroot. Code documentation polished. Bonus: Extend graphics library to display text.

**Sprint 3 total: 16 hours**

### [Buildroot Image Building with Appropriate Configurations](https://github.com/jordankooyman/ili9488-userspace-driver/issues/9)

### [Implement Graphics Layer (draw_pixel, fill_screen, draw_rect)](https://github.com/jordankooyman/ili9488-userspace-driver/issues/3)

### [Create Buildroot External Package for ILI9488Library](https://github.com/jordankooyman/ili9488-userspace-driver/issues/4)

### [Develop Demo Application](https://github.com/jordankooyman/ili9488-userspace-driver/issues/5)

### [Add Text Rendering Functions (Bonus)](https://github.com/jordankooyman/ili9488-userspace-driver/issues/10)

### [Code Cleanup & Documentation](https://github.com/jordankooyman/ili9488-userspace-driver/issues/6)

---

## AI Assistance Log

Links to AI chatbot conversations used in developing this document and the project plan:

| Date | Tool | Topic / Link |
|------|------|-------------|
| 2026-03-06 | Claude (claude.ai) | Initial proposal drafting, schedule and overview writing, timeline estimation - [https://claude.ai/share/a267eef2-ef16-4761-8308-0fcea6868335](https://claude.ai/share/a267eef2-ef16-4761-8308-0fcea6868335) |
| | | |

<!--Add a new row for each AI-assisted session related to scheduling, issue writing, or project planning.-->