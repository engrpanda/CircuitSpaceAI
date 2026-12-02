# CircuitSpace AI

**An AI-assisted visual circuit editor for Arduino and ESP32.**
Place components, wire them up, and CircuitSpace validates the circuit and writes the firmware for you.

> This repository is a public overview of the project. The source code is maintained privately.

---

## Overview

CircuitSpace AI turns circuit design into a single, tight loop:

**describe a circuit → AI builds it → edit it visually → validate → generate code → upload to hardware**

The AI is **optional**. The canvas, pin tree, validation and code generation all work with no API key and no internet. Even the assistant has an **Offline** mode that builds common circuits from built-in recipes.

## Key Features

### Visual circuit canvas
- Click-to-place component library with search by name, category and keyword
- Drag-to-wire between colour-coded pins (digital, analog, PWM, power, ground, passive)
- Fritzing-style manual wire routing: pull bends out of a wire, snap them square, straighten back to automatic routing
- Context menus, full undo/redo, and continuous autosave with restore

### Pin Tree
- An alternative to dragging: connect pins from a dropdown, which is easier on boards with many pins
- Unused pins are dimmed; conflicts are flagged immediately

### Live validation
Seven rules run as you wire, including:
- LED driven from a digital pin with no series resistor
- Component voltage rating exceeded by the pin it is on
- 5V / 3V3 shorted to ground
- Two components fighting over one pin
- Power budget exceeded

**Errors block upload; warnings don't.** The gate is enforced in the upload code path itself, not just the UI.

### Live code generation
- The sketch regenerates on every change: a live view of the circuit, not a one-off export
- Code for LED, push button, potentiometer, piezo buzzer, servo (SG90), HC-SR04 and DHT11, with no AI needed
- Variable names follow your component labels; pin numbering follows the active board (Uno or ESP32 GPIO)
- Anything without a code pattern is called out, never silently ignored

### Assistant: offline and AI
| | Offline | AI |
|---|---|---|
| Needs an API key | No | Yes |
| Needs internet | No | Yes (unless the provider is local) |
| Builds | Fixed recipes | Anything you can describe |
| Result | Identical every time | Varies per run |

Both modes propose changes into the **same diff review**. Nothing touches your circuit until you approve it.

**Offline recipes:** blink an LED, read a push button, read a potentiometer, sweep a servo, measure distance, read temperature and humidity.

**AI providers:** Google Gemini, Groq, OpenRouter, Mistral, Claude (Anthropic), OpenAI, xAI, DeepSeek, Together, Ollama, LM Studio, and any OpenAI-compatible endpoint. Keys stay in your browser and are only sent to the provider you choose. Local providers keep everything on your machine.

### Upload to hardware
The desktop app builds a temporary PlatformIO project from the generated sketch and flashes your board over USB, after validation passes.

## Supported Hardware

| Boards | Components |
|---|---|
| Arduino Uno | LED, push button, potentiometer, piezo buzzer |
| ESP32 DevKit | Servo (SG90), HC-SR04, DHT11 |
| | Resistor, breadboard, jumper wire |

## Design Principles

1. **The AI never draws.** It proposes JSON that is schema-validated before it reaches the engine.
2. **One mutation path.** Dragging, pin-tree edits, offline recipes and AI changes all go through the same engine, so undo and validation behave identically.
3. **Validation is a hard gate.** A bypassed button can't reach your hardware.
4. **Honest tooling.** The AI is not treated as authoritative about electronics; every change is a reviewable diff.

```
AI chat  ─┐
recipes  ─┤
canvas   ─┼─→ CircuitEngine ─┬─→ canvas
pin tree ─┘   (undo/redo,    ├─→ pin tree
              transactions)  ├─→ code view
                             └─→ validation
```

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, TypeScript, Vite |
| Canvas | React Flow (`@xyflow/react`), Wokwi Elements |
| Schema validation | Zod |
| Desktop shell | Tauri 2 (Rust) |
| Firmware build / flash | PlatformIO |
| Testing | Vitest, Testing Library (300 tests) |
| Tooling | oxlint, Prettier |

## Runs Two Ways

| | What you get |
|---|---|
| **Browser** | Everything except USB upload |
| **Desktop (Tauri)** | Adds USB upload and native file dialogs |

## Project Status

- Design, wiring, validation, code generation and the assistant are working
- Generated sketches compile end-to-end to real firmware
- USB flashing has **not yet been tested on physical hardware**

## Keyboard Shortcuts

| Key | Action |
|---|---|
| `Ctrl` + `Z` | Undo |
| `Ctrl` + `Y` / `Ctrl` + `Shift` + `Z` | Redo |
| `Ctrl` + `S` | Save circuit |
| `Delete` / `Backspace` | Delete selection |
| `Esc` | Close menu or dialog |

## Contact

Built by [engrpanda](https://github.com/engrpanda).
