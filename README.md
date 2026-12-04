# Embedder

[![npm version](https://img.shields.io/npm/v/@embedder/embedder.svg?style=flat-square)](https://www.npmjs.com/package/@embedder/embedder)
[![npm downloads](https://img.shields.io/npm/dt/@embedder/embedder.svg)](https://www.npmjs.com/package/@embedder/embedder)

Embedder is an autonomous firmware engineer: an AI agent for embedded software
that works from your repository, the datasheets and reference manuals for your
parts, your board's schematic, and the hardware on your bench. It plans a
change, writes the code, builds and flashes it, runs tests on the target, and
debugs failures with a debugger and lab instruments. Each result comes with the
serial log, debugger state, or instrument capture it is based on.

Embedder runs in VS Code, Cursor, and Windsurf, and in a terminal. It works in
your existing repository with the compiler, build system, flasher, debugger,
and RTOS you already use.

[Quickstart](https://docs.embedder.com/quickstart) · [Documentation](https://docs.embedder.com) · [Supported hardware](https://docs.embedder.com/supported-hardware/overview) · [Pricing](https://embedder.com/pricing)

[![Getting Started with Embedder (video)](https://img.youtube.com/vi/Fv0CK-DE4lc/maxresdefault.jpg)](https://www.youtube.com/watch?v=Fv0CK-DE4lc)

## What Embedder does

| Task | What Embedder does |
| --- | --- |
| Board bring-up | Gets a new board, board revision, or peripheral to start up, verifies the first peripheral transaction, and saves a repeatable board check. |
| Driver development | Builds a driver from the part's datasheet and your board connections, then verifies the normal and failure paths. |
| Debugging and root cause analysis | Reads serial output, drives GDB to inspect the stack, memory, and peripheral registers, and takes logic analyzer, oscilloscope, and power measurements to separate hardware causes from software causes. |
| Automated testing | Writes host, target, and bench checks and runs them on real probes and instruments. When a check fails, it diagnoses the cause, proposes a fix, and reruns the check on the board. |
| Platform and RTOS migrations | Moves firmware to a new MCU, board, SDK, or RTOS while preserving its behavior and board constraints. |
| Performance optimization | Measures size, speed, or power, makes a bounded change, and measures again. |
| Coding standards | Checks each file it edits with your static analyzers, gates C and C++ edits on MISRA C:2012 or CERT C, and runs whole-project MISRA and CERT reports. |

## How Embedder differs from a general-purpose coding assistant

Embedder is built for firmware. Beyond writing code, it works from your
hardware documentation and your schematic, and it tests each change on the
target.

### Grounded in datasheets and reference manuals

Embedder indexes the datasheets, reference manuals, errata, and SVD files for
your hardware and cites the sections behind hardware-specific decisions. Its
hardware catalog covers 600+ MCU platforms from 14 chip and board manufacturers
and 6,000+ peripherals such as sensors, drivers, memories, and radios. For a
part outside the catalog, you add its datasheet.

Every file edit is checked against the part's SVD. The check flags unknown
peripherals, registers, and addresses, writes to read-only registers, and reads
from write-only ones.

### Aware of your board

Upload a KiCad, Altium, Eagle, PADS, Xpedition, or EasyEDA design, or an EDIF
netlist. Embedder parses the components, pins, nets, buses, device addresses,
and power topology, matches parts to their datasheets, and checks firmware
assumptions against the board before it changes a driver or a pin assignment.
In chat, type `@` to reference a component or net. Available formats depend on
your plan.

### Verified on real hardware

Embedder builds with your toolchain, flashes through your debug probe, and
reads what the board does: UART, RTT, ITM/SWO, and CAN traffic, GDB state,
logic analyzer and oscilloscope captures, and current and energy measurements.
Behavior the documents can't settle, such as clocks, timing, and power
sequencing, is verified on the target.

### Under your control

Plan mode writes a plan for you to review before any code changes. Every edit
lands as a pending change that you accept or reject in the editor. Approval
modes decide which commands and actions run without asking. Flashing and
erasing ask for approval unless you choose otherwise, and only one session
drives a board or probe at a time.

## What the extension adds to VS Code

| Feature | What you get |
| --- | --- |
| Chat | Act, Plan, and Debug modes beside your code. Mention files, folders, and schematic components or nets with `@`, attach files and images, and steer or queue messages while Embedder works. |
| Edit review | Changed blocks are highlighted in the editor with Accept and Reject above each one, a side-by-side diff, and keyboard shortcuts. |
| Embedder Monitor | A panel with Serial Monitor (UART, RTT, ITM, xSCOPE, CAN), Plot, Logic Analyzer, Oscilloscope, Spectrum Analyzer, Power, Trace, Coverage, Bluetooth, and Packets views. Split tabs to compare readings, and save plots and dashboards. |
| Schematic viewer | Open uploaded designs and KiCad files (`.kicad_sch`, `.kicad_pcb`, `.kicad_pro`, `.kicad_sym`, `.kicad_mod`) in the editor, then add a selected component to chat. |
| Hardware scripts | Run a Python hardware script from the editor title bar, watch its output in the Monitor, and hand the result to the agent. |
| Static analysis | Enabled analyzers such as cppcheck and clang-tidy check each file Embedder edits, and language servers such as clangd and rust-analyzer give it definitions and references. Embedder also works with your Perforce QAC, Parasoft C/C++test, and Coverity installations. |
| Skills, memory, and subagents | Reuse procedures as skills, keep confirmed project facts in memory, and split independent work across subagents. |
| MCP servers | Connect tools such as GitHub, Linear, Notion, and Sentry, or your own lab programs. |
| Interface languages | English, Japanese, German, French, Italian, and Simplified Chinese. |

## Supported hardware and tools

| Area | Supported |
| --- | --- |
| MCU platforms | STMicroelectronics STM32, NXP (LPC, Kinetis, i.MX RT, MCX, S32), Nordic nRF, Espressif ESP32, Infineon (AURIX, TRAVEO T2G, PSoC Edge), Renesas (RA, RH850), Silicon Labs EFR32, Texas Instruments (MSP430, C2000, Sitara AM2x), Microchip AVR, XMOS xcore.ai, Raspberry Pi (Pico, RP2), Arduino, Adafruit, and Teensy, plus a board guide for the Ambiq Apollo510 EVB |
| Languages and SDKs | C, C++, and Rust on bare-metal and RTOS projects, including FreeRTOS, Zephyr, nRF Connect SDK, ESP-IDF, STM32Cube, MCUXpresso, Renesas FSP, and PlatformIO |
| Debug probes | SEGGER J-Link and J-Trace, ST-LINK and CMSIS-DAP through OpenOCD, probe-rs, TI XDS, and XMOS xTAG |
| Serial and buses | UART, SEGGER RTT, ITM/SWO, XMOS xSCOPE, CAN (SLCAN, mjbots fdcanusb), and Bluetooth Low Energy |
| Logic analyzers | Saleae Logic, DSLogic, and Digilent WaveForms |
| Oscilloscopes | PicoScope, Siglent, Digilent WaveForms, and SCPI oscilloscopes from Rigol, Tektronix, Keysight, Rohde & Schwarz, Teledyne LeCroy, and GW Instek |
| Power and RF | Nordic PPK2 and Joulescope power analyzers, and the Siglent SSA3015X Plus spectrum analyzer |
| Schematics | KiCad, Altium, Eagle, PADS, Xpedition, EasyEDA, and EDIF |

A catalog listing gives Embedder hardware context. Flashing, debugging, and
measurements also depend on your board, probe, wiring, and installed tools.
Check [Supported hardware](https://docs.embedder.com/supported-hardware/overview)
and [Monitor and debug](https://docs.embedder.com/debug-mode/overview) for your
part and tool.

## Get started

1. Install Embedder from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=embedder.embedder-vscode) or Open VSX. The extension installs the matching Embedder CLI for you.
2. Open your firmware repository with **File > Open Folder**.
3. Run **Embedder: Open Embedder Chat** from the Command Palette and sign in.
4. Run `/init`. Embedder inspects the repository and records your target hardware and your build, flash, and test commands in `EMBEDDER.md`.
5. Ask for a small change, review the diff, and watch the board's serial output in the Monitor.

You need VS Code 1.106.0 or newer, or a fork built on it such as Cursor or
Windsurf, on macOS, Windows, or Linux (x64 or Arm64). Remote - SSH, WSL, and
dev container windows are supported. Embedder needs an Embedder account. Run
`/tutorial` in chat for short interactive tutorials.

## Terminal and automation

Run the same agent from a terminal or over SSH:

```bash
curl -fsSL https://embedder.com/install | bash
cd /path/to/firmware
embedder
```

On Windows, install from PowerShell:

```powershell
irm https://embedder.com/install.ps1 | iex
```

An npm install is also available:

```bash
npm install --global @embedder/embedder
```

To use hardware that isn't on your desk, set up the lab machine as a
[bench](https://docs.embedder.com/integrations/benches) with
`embedder bench start`. Your sessions on other computers can then flash, read
serial output, and debug through it. A bench can also take requests from
GitHub issues, pull requests, and Slack, and run hardware steps of your GitHub
Actions workflows. See the [automation overview](https://docs.embedder.com/headless/overview).

## Teams and security

You keep ownership of the source code, schematics, and documents you submit.
Enterprise teams can deploy Embedder single-tenant, in their own VPC, or
on-premises, so the work stays inside infrastructure they control. Embedder
maintains SOC 2 Type II and ISO 27001 controls. To point the extension at a
self-hosted instance, run `embedder connect <url>`.

## FAQ

### Which microcontrollers and boards does Embedder support?

The catalog lists 600+ platforms from 14 chip and board manufacturers,
including ST, NXP, Nordic, Espressif, Infineon, Renesas, Silicon Labs, TI,
Microchip, XMOS, Raspberry Pi, and Arduino, and 6,000+ peripherals. Search for
your part on the [supported hardware](https://docs.embedder.com/supported-hardware/overview)
pages.

### Can I use a board or part that isn't in the catalog?

Yes. Start the project from your schematic, and add a custom peripheral with
its datasheet. Embedder then works from those documents.

### Do I need a board connected?

No. Embedder can plan, write, build, and analyze firmware without hardware.
Flashing, debugging, and measurements need the board, a compatible probe, and
the tools for it installed.

### Does Embedder work in Cursor and Windsurf?

Yes, in any release built on VS Code 1.106.0 or newer. Embedder is published
on the VS Code Marketplace and on Open VSX.

### Do I have to change my toolchain?

No. Embedder uses the compiler, build system, flasher, debugger, and RTOS
already in your repository.

### How do I get help?

Read the [documentation](https://docs.embedder.com), or email
[help@embedder.com](mailto:help@embedder.com).

## Community

[X/Twitter](https://x.com/embedder_dev) · [LinkedIn](https://www.linkedin.com/company/embedder-dev) · [YouTube](https://www.youtube.com/@embedder-dev) · [Discord](https://discord.gg/NMT5ndEyxk)
