# AltusOS

**Arch Linux taken to its ultimate simplicity.**

AltusOS is an Arch-based Linux distribution designed to offer the power, speed, and *rolling-release* philosophy of the Arch ecosystem, while eliminating unnecessary complexity right from the start.

---

### Key Features

* **Our own TUI installer ([`altusinstall`](https://github.com/Altus-Project-Community/altusinstall)):** Written from scratch in Rust. Fast, intuitive, and straight to the point to get your system up and running in minutes.
* **Extremely lightweight:** A complete base installation with a graphical environment takes up **less than 4 GB** of disk space.
* **Ready-to-use environment:** **LXQt** desktop paired with the **Ly** display manager and with minimal resource consumption.
* **Custom-made A11Y ISO:** Our new testing releases feature an A11Y ISO for the visually impaired right next to the standard one and make so nobody suffers on bootloader beeps!
* **100% Arch-compatible:** Direct access to the official Arch repositories and ready-to-use tools (`base-devel` and `git`) so you can freely choose your favorite AUR manager (`paru` or `yay`).

---

### Minimum Requirements (UEFI)

* **Architecture:** x86_64 with **UEFI** firmware
* **RAM:** 700 MB minimum (2 GB recommended)
* **Storage:** 4 GB available of disk space

---

### Download and Installation

1. Download the latest ISO from [Releases](https://github.com/Altus-Project-Community/altus-iso/releases) and verify its SHA-256 checksum directly on the release page.
2. Burn the image to a USB drive using **Ventoy**, **Rufus**, or `dd`:
   ```bash
   sudo dd bs=4M if=AltusOS-*.iso of=/dev/sdX status=progress oflag=sync
   ```
3. Boot from the USB drive in **UEFI** mode: Connect to the internet with `nmtui` and launch `altusinstall`. The installer will guide you until reboot time. If you are on BIOS, suffer.

### Social links

[AUnixLarper's YT](https://www.youtube.com/@aunixlarper)

[yosoyteo64's YT](https://www.youtube.com/@yosoyteo64_official)

[Discord Server](https://discord.gg/2DwZWkmwNy)

[Webpage](https://sites.google.com/view/the-altus-project)

### Made with love and hard work by:

[yosoyteo64](https://github.com/yosoyteo67): Branding, base ideas, (Arch to Fedora to Arch again), website creator, and leader of the project.

[AUnixLarper](https://github.com/aunixlarper): ISO creation, installer idea, tester, most of the ideas...

