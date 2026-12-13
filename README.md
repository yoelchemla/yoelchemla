# Hi, I'm Yoel Chemla ✌️

**Software Engineer | Low-Level C/C++, Embedded & Linux**

I'm a B.Sc. graduate in Computer Science and Mathematics, focused on low-level software:
C/C++ close to the hardware, embedded firmware and Linux. I enjoy understanding how things
work at the register level and debugging problems down to their root cause.

## 🔧 Featured project: [STM32 Bare-Metal Firmware](https://github.com/yoelchemla/stm32-bare-metal)

Firmware for the STM32F405 (ARM Cortex-M4), written from scratch in C with no HAL, no vendor
libraries and no C standard library. It runs on an emulated board in QEMU, so anyone can build
and test it without hardware.

- Hand-written startup code, vector table and linker script
- Register-level drivers: UART with interrupt-driven receive into a ring buffer, and a SysTick
  timer that stays correct across counter wraparound
- Command shell over UART, including `peek` / `poke` for live register and memory access
- HardFault handler that prints a decoded crash report (PC, CFSR, BFAR, HFSR)
- 34 pytest tests that boot the firmware in QEMU, with CI on GitHub Actions

## 🤝 Open-source contributions

Code I contributed to existing projects, reviewed by their maintainers and merged:

| Project | What I did | Pull request |
|---|---|---|
| [TechImmigrants/ti-helper-bot](https://github.com/TechImmigrants/ti-helper-bot) | Automated pytest tests for the backend spam-detection logic | [#17 (merged)](https://github.com/TechImmigrants/ti-helper-bot/pull/17) |
| [coin-or/prtpy](https://github.com/coin-or/prtpy) | Implemented the Horowitz-Sahni and Schroeppel-Shamir subset-sum algorithms in Python | [#14 (merged)](https://github.com/coin-or/prtpy/pull/14) |

## 🛠️ Tech

**Languages:** C++, C Python, Bash  
**Embedded & low-level:** ARM Cortex-M4, register-level drivers, interrupts (NVIC), linker scripts  
**Tools:** Linux, GDB, QEMU, Make, Git, GitHub Actions, pytest  
**Networking:** TCP/IP, Ethernet, VLANs, Wireshark

## 📫 Contact

[LinkedIn](https://linkedin.com/in/yoelchemla/)
