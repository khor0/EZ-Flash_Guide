---
title: Getting Started
weight: 900
---


[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Status: Active](https://img.shields.io/badge/status-active-brightgreen.svg)]()
[![Help Wanted](https://img.shields.io/badge/contributions-welcome-blue)](../../issues)
[![Models: 11](https://img.shields.io/badge/models-11-blueviolet)](./Models)
[![Features: Cheats, Saves, Themes](https://img.shields.io/badge/features-cheats%2C%20saves%2C%20themes-orange)](./Docs)

Future Guide: https://chimeragaming.github.io/ez-flash/
> Probably gonna scrap the current Future Guide and start over, as I've learned a much better and cleaner way to code it.
---

## Open Source & Community-Driven

This guide is open source — feel free to use, modify, or share it however you'd like.

> Credit Disclaimer:  
> I take zero credit for creating or discovering any of this information.  
> I'm simply consolidating and cleaning up what’s already out there — scattered across forums, Reddit, PDFs, and YouTube — into one clean, centralized place.

---

## Purpose

This project is meant to fix and enhance the often lacking or outdated EZ-Flash documentation.  
It includes everything from setup, themes, save handling, cheats, directory structure, and more — tailored for every model, from Advance to Omega DE.

If you find incorrect, outdated, or missing information, please open an issue — I’ll update the guide as soon as possible.

---

## Core Docs

- [Setup Guide](./Docs/Setup.md)  
- [Directory Structure](./Docs/Directory_Structure.md)  
- [Save Behavior Guide](./Docs/Save.md)  
- [Cheat Code Conversion](./Tutorials/Cheats.md)  
- [Theme Files](./Docs/Theme_Files.md)  
- [Troubleshooting Index](./Troubleshooting/README.md)  
  - [RTC Issues](./Troubleshooting/Real_Time_Clock.md)  
  - [No Nintendo Logo Fix](./Troubleshooting/Crystal_Oscillator_Failure_No_Nintendo_Logo_Fix.md)  
- [FAQ](./FAQ.md)  
- [Creating Thumbnails](./Tutorials/Creating_Thumbnails.md)  
- [Creating Themes](./Tutorials/Creating_Themes.md)  
- [Editing Save Files](./Tutorials/Editing_Save_Files.md)  
- [Recommended Tools](./Docs/Recommended_Tools.md)  
- [ROM Dumping & Patching](./Tutorials/ROM_Dumping_and_Patching.md)  
- [Homebrew Apps](./Docs/Homebrew.md)

---

## EZ-Flash Model Reference

Each flashcart model now has its own dedicated page for specs, features, and caveats:  
View all: [`/Models`](./Models)

### Sorted by Release Year:
- [2001 – EZ-Flash Advance](./Models/GBA/2001_EZ-Flash_Advance.md)  
- [2005 – EZ-Flash III](./Models/GBA/2005_EZ-Flash_III.md)  
- [2005 – EZ-Flash IV](./Models/GBA/2005_EZ-Flash_IV.md)  
- [2007 – EZ-Flash 3-in-1](./Models/GBA_NDS/2007_EZ-Flash_3in1.md)  
- [2007–2010 – EZ-Flash V & Vi](./Models/GBA_NDS/2007_2010_EZ-Flash_V_Vi.md)  
- [2017 – EZ-Flash Reform](./Models/GBA/2017_EZ-Flash_Reform.md)  
- [2018 – EZ-Flash Omega](./Models/GBA/2018_EZ-Flash_Omega.md)  
- [2019 – EZ-Flash Junior](./Models/GB/2019_EZ-Flash_Junior.md)  
- [2021 – EZ-Flash Omega Definitive Edition](./Models/GBA/2021_EZ-Flash_Omega_Definitive_Edition.md)  
- [2023 – EZ-Flash Parallel](./Models/All_DS/2023_EZ-Flash_Parallel.md)  
- [2025 – EZ-Flash Air](./Models/GBA/2025_EZ-Flash_Air.md)

---

## Official Resources

- [EZ-Flash Official Website (China-based)](https://www.ezflash.cn/)  
- [EZ Flash Omega Website](https://www.ezflashomega.com/)  
- [EZ-Flash Omega DE PDF Manual](https://www.ezflash.cn/omegade-en.pdf)  
- [EZ-Flash Parallel PDF Manual](https://www.ezflash.cn/zip/EZP_E.pdf)  
- [EZ-Flash Air PDF Manual](https://www.ezflash.cn/air.pdf)

---

## Must-Read: Save Behavior

Saving isn’t automatic on many models — check out the [Save Guide](./Docs/Save.md) to avoid corruption and understand how FRAM, SRAM, and 128K Flash saves work.

---

---
---
---


# EZ-Flash Models Overview

This section documents every major EZ-Flash flashcart model from 2001 to present, including their features, compatibility, and quirks. Use this to compare models or look up specifics for the one you own.
If you notice any mistakes that need correcting please put it in [EZ-Flash Guide Issues](https://github.com/ChimeraGaming/EZ-Flash_Guide/issues)


---

## Currently Supported Models (Newest → Oldest)

> Note: *The EZ-Flash Parallel is **not recommended** for most users. See its section below for details.*

- <img src="https://upload.wikimedia.org/wikipedia/commons/e/e2/VisualBoyAdvance.png" alt="GBA Icon" width="50" /> **[EZ-Flash Air](https://github.com/ChimeraGaming/EZ-Flash_Guide/blob/main/Models/GBA/2025_EZ-Flash_Air.md)** (2025)  
  DS/DS Lite/DSi flashcart in a GBA shell with support for DS and GBA ROMs via NOR flash. Features RTC, cheat support, and Slot-2 expansion compatibility.

- <img src="https://icons.iconarchive.com/icons/sykonist/console/256/Nintendo-DS-icon.png" alt="DS Icon" width="40" /> **[EZ-Flash Parallel](https://github.com/ChimeraGaming/EZ-Flash_Guide/blob/main/Models/All_DS/2023_EZ-Flash_Parallel.md)** (2023)  
  Dual-slot NDS/GBA combo cart compatible with Omega DE. Designed to work in tandem with slot-1 cards.  
  Not recommended due to poor compatibility and user experience. [See full entry.](https://github.com/ChimeraGaming/EZ-Flash_Guide/blob/main/Models/All_DS/2023_EZ-Flash_Parallel.md)

- <img src="https://i.ibb.co/MDtWSqY8/imageedit-4-5525518392.png" alt="GBA SP Icon" width="36" /> **[EZ-Flash Omega Definitive Edition](https://github.com/ChimeraGaming/EZ-Flash_Guide/blob/main/Models/GBA/2021_EZ-Flash_Omega_Definitive_Edition.md)** (2021)  
  The definitive GBA flashcart — fast, reliable, with RTC, real-time save, and full theme support.

- <img src="https://www.freeiconspng.com/uploads/gameboy-icon-17.png" alt="GBC Icon" width="36" /> **[EZ-Flash Junior](https://github.com/ChimeraGaming/EZ-Flash_Guide/blob/main/Models/GB/2019_EZ-Flash_Junior.md)** (2019)  
  A sleek, modern flashcart for Game Boy and Game Boy Color with RTC and save support.

- <img src="https://upload.wikimedia.org/wikipedia/commons/e/e2/VisualBoyAdvance.png" alt="GBA Icon" width="50" /> **[EZ-Flash Omega](https://github.com/ChimeraGaming/EZ-Flash_Guide/blob/main/Models/GBA/2018_EZ-Flash_Omega.md)** (2018)  
  Budget-friendly and powerful, though not as refined as the DE version. Some early units had slowdowns or RTC issues.

---

### Omega vs. Omega Definitive Edition

| Feature             | Omega DE (2021)             | Omega (2018)                     |
|---------------------|------------------------------|----------------------------------|
| RTC Support         | Yes (Improved & reliable)     | Yes (Buggy in early units)       |
| Themes              | Full `.skn` theme support     | Limited / Unofficial             |
| Save Handling       | Auto NOR/PSRAM save handling  | Manual save required for NOR     |
| Performance         | Fast loading, fewer bugs      | Some slowdowns (e.g. Mother 3)   |
| Build Quality       | Refined shell & battery       | Some early batches had issues    |
| Firmware Updates    | Still supported               | Largely outdated                 |

> If you're buying new, go with Omega DE. It’s worth the upgrade for the added reliability and polish.

---

## Discontinued / Legacy Models

These are older flashcarts no longer sold or officially supported, but included for archival and reference purposes.

- <img src="https://upload.wikimedia.org/wikipedia/commons/e/e2/VisualBoyAdvance.png" alt="GBA Icon" width="50" /> **[EZ-Flash Reform](https://github.com/ChimeraGaming/EZ-Flash_Guide/blob/main/Models/GBA/2017_EZ-Flash_Reform.md)** (2017)  
  A low-profile, shell-friendly GBA flashcart based on the EZ-Flash IV.

- <img src="https://icons.iconarchive.com/icons/sykonist/console/256/Nintendo-DS-icon.png" alt="DS Icon" width="40" /> **[EZ-Flash V & Vi](https://github.com/ChimeraGaming/EZ-Flash_Guide/blob/main/Models/GBA_NDS/2007_2010_EZ-Flash_V_Vi.md)** (2007–2010)  
  Slot-1 cards for the Nintendo DS and DSi era. Vi added DSi compatibility.

- <img src="https://upload.wikimedia.org/wikipedia/commons/e/e2/VisualBoyAdvance.png" alt="GBA Icon" width="50" /> **[EZ-Flash 3-in-1](https://github.com/ChimeraGaming/EZ-Flash_Guide/blob/main/Models/GBA_NDS/2007_EZ-Flash_3in1.md)** (2007)  
  A combo rumble/RAM/GBA expansion for use with slot-1 DS flashcarts.

- <img src="https://upload.wikimedia.org/wikipedia/commons/e/e2/VisualBoyAdvance.png" alt="GBA Icon" width="50" /> **[EZ-Flash IV](https://github.com/ChimeraGaming/EZ-Flash_Guide/blob/main/Models/GBA/2005_EZ-Flash_IV.md)** (2005)  
  The go-to GBA flashcart of its time, popular for its microSD support.

- <img src="https://upload.wikimedia.org/wikipedia/commons/e/e2/VisualBoyAdvance.png" alt="GBA Icon" width="50" /> **[EZ-Flash III](https://github.com/ChimeraGaming/EZ-Flash_Guide/blob/main/Models/GBA/2005_EZ-Flash_III.md)** (2005)  
  Required a PC linker and software suite. Mostly obsolete today.

- <img src="https://upload.wikimedia.org/wikipedia/commons/e/e2/VisualBoyAdvance.png" alt="GBA Icon" width="50" /> **[EZ-Flash Advance](https://github.com/ChimeraGaming/EZ-Flash_Guide/blob/main/Models/GBA/2001_EZ-Flash_Advance.md)** (2001)  
  The original model — old-school and requires special hardware to flash ROMs.

---

Return to the main guide: [EZ-Flash Guide 2025](https://github.com/ChimeraGaming/EZ-Flash_Guide/blob/main/README.md)
