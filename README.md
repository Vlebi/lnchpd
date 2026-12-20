<img width="2368" height="1266" alt="image" src="https://github.com/user-attachments/assets/3a19d24a-173f-4885-ba5a-d21f3011de13" />

A compact, custom-designed USB-MIDI controller built for live DJ performance, sample triggering, and live looping. Powered by a Raspberry Pi Pico (RP2040) and custom-routed PCBs, running native MicroPython.

## Features

- **USB-MIDI:** Class-compliant, so no host drivers are needed. Runs on native MicroPython with the `usb-device-midi` library.
- **Multi-Page:** 4 dynamic performance pads that switch their uses by paging, providing lots of features from a compact size.
- **4-Track Looper:** Dedicated loop page where each pad handles its own loop track (Record, Playback, Stop, and Long-Press Erase). Supports cross-page recording.

<img width="1850" height="1267" alt="image" src="https://github.com/user-attachments/assets/c37b9dcb-8b7b-4ff3-b91f-333e10884d75" />

## Button Layout and Controls

**Pads 1 to 4 (GPIO 0 to 3):** Dynamic performance pads. Function changes based on the active page:

| Page | Mode | Function |
|------|------|----------|
| 0 | Drums | General MIDI drum map (Kick, Snare, Closed Hi-Hat, Clap) |
| 1 | Sound FX | Sample triggers |
| 2 | 4-Track Looper | Control independent loop tracks 1 to 4 |
| 3 | Synth / Piano | Four melodic notes (C4, D4, E4, G4) |

| Button | GPIO | Function |
|--------|------|----------|
| Button 5 | GPIO 4 | Page Switcher (cycles through Drums, Sound FX, Looper, and Synth) |
| Button 6 | GPIO 5 | Global Looper Command (long press to wipe all tracks globally) |
| Button 7 | GPIO 6 | FX Control 1 (momentary, sends Control Change CC 16) |
| Button 8 | GPIO 7 | FX Control 2 (momentary, sends Control Change CC 17) |

## Bill of Materials (BOM)

| Item | Qty | Supplier | Cost/item | Total Cost | Link |
|------|----:|----------|----------:|-----------:|------|
| Raspberry Pi Pico (RPI-PICO) | 1 | HESTORE | $6.00 | $6.00 | [Link](https://www.hestore.hu/prod_10041243.html) |
| Tactile switch TACTR-12x12x7.5 (THT) | 8 | HESTORE | $0.22 | $1.76 | [Link](https://www.hestore.hu/prod_10042038.html) |
| PCB | 1 | NextPCB | $1.57 | $1.57 | [Link](https://www.nextpcb.com/) |
| Estimated total shipping | 1 | | | $23.50 | |
| **Total** | | | | **$32.83** | |

## Getting Started and Firmware Installation

1. Flash MicroPython 1.23 or newer onto the Pico.
2. Connect your Pico via USB.
3. Install the MIDI library, which is not built into MicroPython: `mpremote mip install usb-device-midi` (or copy this repo's `lib/` folder onto the Pico).
4. Copy the `main.py` script and save it directly onto the Pico as `main.py` so it boots automatically.
5. Open your music software's MIDI settings, enable the Pico as an active input device, and map it.
