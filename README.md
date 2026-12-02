# C8051F380 & SeeSys SCLA-5 Browser Simulator

Built during my **Electronics Practical Engineering (הנדסאי אלקטרוניקה)** studies, this is a zero-install, single-file web simulator for the **Silicon Labs C8051F380** microcontroller and the **SeeSys SCLA-5 (CS-SLA-IoT-V1.0)** development board, tailored for students and educators using the **Keil C51** workflow.

🔗 **Live Demo:** https://mr3x-3x.github.io/c8051f380-scla5-simulator/

## Why This Project Exists
Thousands of practical engineering and high school electronics students learn embedded C programming on the Silicon Labs C8051F380 and SCLA-5 hardware board as part of our national curriculum and certification lab exams. While studying for my degree, I ran into the main bottleneck every student faces: physical lab boards are only accessible during classroom hours, leaving students with no way to test pin-level wiring, Silicon Labs Configuration Wizard 2 settings, or hardware interrupts from home. This tool replicates the complete lab environment directly in any browser with zero installation.

## Key Features
* **Keil µVision-Style Workflow:** Enforces C51 rules (`compiler_defs.h`, `C8051F380.h`, `initSYS.h`, global `sbit` declarations, top-of-block variable declarations), complete with Build diagnostics, Breakpoints, Step Over debugging, and a live **SFR & Memory Watch** panel.
* **Interactive Configuration Wizard 2:** Visual configuration for **Port I/O (Priority Crossbar, Analog/Digital, Push-Pull/Open-Drain, Pin Skip)**, **PCA0 / Module 4 (Watchdog Timer)**, **Timers (0–3)**, **Interrupts (`IE`, `TCON`, `IT01CF`)**, and **ADC0**.
* **Accurate SCLA-5 Hardware Board:**
  * 3.95" TFT display emulator supporting `printf`, `LCD_setCursor`, and `LCD_setTextSize`
  * 8 Active-Low LEDs, dual 7-Segment display (`SEL1`/`SEL2` multiplexing), RGB LED, and Web Audio buzzer (`SPEAKER`)
  * 4 tactile push buttons (`PUSH_1`–`PUSH_4`), 8-bit DIP switch matrix (`S0`–`S7`), and analog potentiometer (`0.00V–3.30V`)
* **Pin-to-Pin Jumper Wiring:** Freely wire any component pin to `P0.0`–`P2.7`, `GND`, `5V`, or `NC` with real-time conflict detection.
* **Multi-Channel Oscilloscope / Logic Analyzer & Signal Generator:** Real-time digital & analog waveform viewer (`Time/Div`, edge triggers, `Δt` cursors) alongside a configurable single-pulse, square-wave, and analog curve generator.
* **Built-in Lab Examples & `.c` Export:** One-click loading of curriculum exercises (external interrupts, LED shifting, DIP switch logic, and ADC0) plus clean `main.c` export for lab hardware flashing.

## Quick Start
1. Open the [Live Simulator](https://mr3x-3x.github.io/c8051f380-scla5-simulator/) (or download `index.html` and open it locally in any modern browser).
2. Choose a ready-made lab example or write your C51 code in the editor.
3. Click **Build (F7)**, verify settings in **Configuration Wizard 2** and **Pin Wiring**, and click **Debug / Run**.

## License
Distributed under the **MIT License**. Free for students, educators, and open-source contributors.
