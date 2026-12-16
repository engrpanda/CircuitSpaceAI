<div align="center">

# ⚡ CircuitSpace AI

### Describe it. Watch it actually run.

**An AI-assisted visual circuit studio for Arduino and ESP32.**
Design a circuit, validate it live, get production-ready firmware, simulate it, learn with hands-on lessons, and turn it into a PCB, all in your browser.

![Status](https://img.shields.io/badge/status-beta-blueviolet)
![Boards](https://img.shields.io/badge/boards-Uno%20%7C%20Nano%20%7C%20Mega%20%7C%20ESP32-00b4d8)
![Works offline](https://img.shields.io/badge/works-offline-brightgreen)
![Bring your own key](https://img.shields.io/badge/AI-bring%20your%20own%20key-orange)
![Tests](https://img.shields.io/badge/tests-2000%2B%20passing-success)

**[🌐 Website](https://engrpanda.github.io/CircuitSpaceAI/)** &nbsp;·&nbsp; **[▶ Open the app](https://circuitspace-ai.vercel.app)** &nbsp;·&nbsp; **[⬇ Download for Windows](https://github.com/engrpanda/CircuitSpaceAI/releases/latest)** &nbsp;·&nbsp; **[☕ Buy me a coffee](https://ko-fi.com/engrpanda)**

![CircuitSpace AI home](assets/home.png)

</div>

> **Note:** this repository is the public showcase for CircuitSpace AI. The source code is maintained privately.

---

## Get Started

Use it two ways. Pick what suits you.

| | 🌐 **Browser** | 💻 **Desktop app (Windows)** |
|---|---|---|
| **Get it** | **[Open CircuitSpace AI →](https://circuitspace-ai.vercel.app)** | **[Download the beta →](https://github.com/engrpanda/CircuitSpaceAI/releases/latest)** |
| **Install** | Nothing, just open the link | One installer, no admin rights |
| **Design, wire, validate** | ✅ | ✅ |
| **Code generation and simulation** | ✅ | ✅ |
| **Offline assistant recipes** | ✅ | ✅ |
| **AI assistant (your own key)** | ✅ | ✅ |
| **Works with no internet** | ❌ needs the page loaded | ✅ fully offline (Uno, Nano, Mega) |
| **Upload to a board over USB** | ❌ | ✅ PlatformIO is bundled |
| **Native file dialogs** | ❌ | ✅ |

**Not sure?** Start in the browser to try it, then install the desktop app when you want to flash a real board.

### Installing the desktop app
1. Download `CircuitSpace-AI_0.5.0_x64-setup.exe` from the [latest release](https://github.com/engrpanda/CircuitSpaceAI/releases/latest).
2. Run it. It installs for your user only.
3. If Windows shows **"Windows protected your PC"**, click **More info → Run anyway**. The beta isn't code-signed yet, so Windows shows this for any new unsigned app.
4. From now on the app tells you when a new version is out and installs it for you.

PlatformIO and the AVR toolchain are bundled, so Uno, Nano and Mega uploads need nothing else installed. ESP32 boards download their large toolchain the first time you upload.
Verify the download by comparing its SHA-256 with `SHA256SUMS.txt` on the release. macOS is planned.

---

## 🚀 New in 0.5.0

A virtual electronics bench, out now in the browser and the Windows app:

- **Oscilloscope, function generator and multimeter** in the Components panel. The scope has CH1, CH2, GND, MATH, trigger, cursors, measurements and Save PNG; the generator makes sine, square and triangle up to 20 kHz. Each can pop out into its own window, and can be dragged and resized.
- **Chips, transistors and modules simulate:** 555, logic gates, regulators such as the 7805, transistors, plus LDR and thermistor sensors that react.
- **Transformer and AC wall-plug cord** for AC to DC supplies, and a regulator that draws its load from its input like a real one.
- **Electronics lessons e1 to e7** (555 blinker through AC to 5 V supply).
- **Editable schematic:** text, labels, colours, drawn lines and shapes, wire colours.
- Faster solver for larger circuits; Save PNG for instrument screens.
- **A more truthful engine:** coils (inductors), Zener breakdown, bridge rectifiers, and LEDs that glow by the current through them. Motor drivers (L9110, 2 A shield, ULN2003) now show real voltages on the multimeter. The simulator warns about short circuits, supplies wired against each other, resistors over their watts, backwards electrolytics, and an ESP32 now reads its 12-bit analog inputs.

---

## Previous release: 0.4.0

Out now in the browser and the Windows app:

- **12 more boards:** ATtiny85, Raspberry Pi Pico and Pico W, ESP32 DevKitC V4, ESP32-S3 DevKitC-1, ESP32-C3 DevKitM-1, ESP32-CAM, and Raspberry Pi 1B+, 2B, 3B, 4B and 5. The microcontrollers simulate and generate code with their own pin names.
- **GSM modules:** SIM800L, SIM800L V2.0 5V and SIM900A Mini. In the simulator they answer AT commands, "send" SMS (shown in a log, nothing really leaves) and receive texts you type in.
- **Motors that really turn:** a gear motor through an L298N or L9110 spins forward or backward at its PWM speed ("CW 75%"), and steppers through a ULN2003 or DRV8825 turn at their real speed ("CW 14 RPM"). Swap the wires and they reverse, like on the bench.
- **DC power adapter** you set to any volts and amps. The checks warn when the voltage is wrong for what it feeds or the parts draw more current than it can give.
- **Mini breadboard** (170 holes) next to the full and half boards.
- **New warning** when a motor is wired straight to a board pin instead of through a driver.
- **Community:** the public board and private feedback in one place, plus a **Part request** post type. Want a part added? Just ask there.
- A redesigned Lessons page and a lighter layout on phones.

---

## Why CircuitSpace AI

Most circuit tools make you do everything by hand, or hand everything to an AI you can't check. CircuitSpace sits in the middle:

- **The AI proposes, you decide.** Every change, from a recipe or an AI model, arrives as a reviewable diff. Nothing touches your circuit until you approve it.
- **The engine is the authority.** A validation engine, not the AI, decides whether a circuit is safe. Errors block upload.
- **No account, no install, no lock-in.** It runs in the browser, works with no API key, and your circuits stay on your machine.

## The Core Loop

```
describe a circuit → AI builds it → edit it visually → validate → generate code → simulate → upload to hardware
```

---

## Screenshots

### The studio
Component library, live sketch, canvas, inspector, pin tree and validation in one workspace.

![Studio](assets/studio.png)

### Review every change before it lands
Both the offline recipes and the AI produce the same diff view: what's added, changed and removed.

![Review diff](assets/review-diff.png)

### Run it before you build it
Simulate the generated sketch against the circuit, with a serial monitor and speed control.

![Simulation](assets/simulation.png)

### Bring your own AI
Choose a provider, follow the step-by-step key guide, and test the connection.

![AI providers](assets/ai-providers.png)

---

## Features

### 🎛️ Visual circuit canvas
- Searchable component library across boards, prototyping, output, passive, input, sensors, displays, modules and power
- Drag-to-wire between colour-coded pins (digital, analog, PWM, power, ground, passive)
- Fritzing-style manual routing: pull bends out of a wire, snap them square, straighten back to automatic routing
- **Realistic** and **Schematic** views of the same circuit
- Full undo/redo, context menus, and continuous autosave with restore

### 🌲 Pin Tree
Connect pins from a dropdown instead of dragging, which is faster on boards with many pins. Unused pins are dimmed and conflicts are flagged immediately.

### ✅ Live validation
Rules run as you wire, including:
- LED driven from a digital pin with no series resistor
- Component voltage rating exceeded by the pin it's on
- 5V or 3V3 shorted straight to ground
- Two components fighting over one pin
- Power budget exceeded

**Errors block upload; warnings don't.** The gate is enforced in the upload code path itself, not just in the UI.

### 💻 Live code generation
- The sketch regenerates on every change, as a live view of the circuit rather than a one-off export
- Variable names follow your component labels, and pin numbering follows the active board (Uno pins or ESP32 GPIOs)
- Anything without a code pattern is called out in the editor, never silently ignored
- Copy it, download it, or edit it

### 🧪 Built-in simulation
Run the sketch against the circuit with a serial monitor, step-through, reset and adjustable speed, to catch mistakes before you solder. LEDs light, buzzers sound, displays draw and servos move, and sensors get controls you can change while it runs.

### 🎓 Lessons
Eight hands-on modules, from blinking an LED to an IoT smart home: lights, tone, motors, LCD, ultrasonic, servo and more. Each lesson builds a real circuit in the studio, with quizzes, wiring practice, printable lessons and a certificate at the end. Teachers can write their own lessons and run classes from a teacher dashboard.

### 🧩 PCB view
Lay the circuit out as a real board. Arduino boards use their real outlines, auto-arrange places the parts, and the factory export produces Gerber and drill files ready for a PCB maker.

### 💬 Community
A public board for bugs, questions, how-tos and ideas, and a private way to send feedback straight to the maker.

### 🤖 Assistant: offline *and* AI

| | Offline | AI |
|---|---|---|
| Needs an API key | No | Yes |
| Needs internet | No | Yes (unless the provider is local) |
| Builds | Fixed recipes | Anything you can describe |
| Result | Identical every time | Varies per run |

**Offline recipes** build real circuits with no key and no network: blink an LED, read a push button, read a potentiometer, sweep a servo, measure distance, read temperature and humidity. They place a board if one is missing, skip pins that are already wired, avoid the Uno's serial pins, and respect the active board.

**AI mode** works with Google Gemini, Groq, OpenRouter, Mistral, Claude, OpenAI, xAI, DeepSeek, Together, Ollama, LM Studio, and any OpenAI-compatible endpoint. Keys stay in your browser and are sent only to the provider you choose. Local providers keep everything on your machine.

### 🔌 Upload to hardware
The desktop app builds a temporary PlatformIO project from the generated sketch and flashes your board over USB, only after validation passes.

---

## By the Numbers

| | |
|---|---|
| **249** | components in the library |
| **11** | boards, from the Arduino Uno and ESP32 to the Raspberry Pi Pico |
| **238** | parts, modules, chips and breadboards to wire up |
| **8** | lesson modules |
| **11** | categories |
| **15** | Arduino libraries understood by the code generator and simulator |
| **12** | AI providers, plus any OpenAI-compatible endpoint |

## Supported Hardware

### Boards (4)
Arduino Uno · Arduino Nano · Arduino Mega 2560 · ESP32 DevKit

**New in 0.4.0:** ATtiny85 · Raspberry Pi Pico / Pico W · ESP32 DevKitC V4 · ESP32-S3 DevKitC-1 · ESP32-C3 DevKitM-1 · ESP32-CAM · Raspberry Pi Zero, 1B+, 2B, 3B, 4B, 5

### Parts and modules by category (117)

| Category | Count | Examples |
|---|---:|---|
| **Output** | 35 | LEDs, RGB LEDs, NeoPixels, buzzers, servos, stepper and DC motors, relays, motor drivers |
| **Sensor** | 25 | HC-SR04, DHT22, MPU6050, gas, sound, heart-rate, flame, hall, load cell |
| **Input** | 20 | Push buttons, potentiometers, switches, keypads, joystick, rotary encoder |
| **Module** | 10 | Bluetooth, RFID, MP3 player, RTC, microSD |
| **Power** | 10 | Batteries and power sources |
| **Display** | 10 | LCD 1602/2004, OLED SSD1306, TFT, 7-segment |
| **Passive** | 5 | Resistor, diode, inductor, capacitors |
| **Prototyping** | 2 | Full and half breadboards |

The library also includes the KY series of sensor and module breakouts.

---

## Design Principles

1. **The AI never draws.** It proposes JSON that is schema-validated before it reaches the engine.
2. **One mutation path.** Dragging, pin-tree edits, offline recipes and AI changes all go through the same engine, so undo and validation behave identically.
3. **Validation is a hard gate.** A bypassed button can't reach your hardware.
4. **Honest tooling.** The AI is not treated as authoritative about electronics, so every change is a reviewable diff.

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
| Backend services | Supabase |
| Testing | Vitest, Testing Library (2,000+ tests) |
| Tooling | oxlint, Prettier |

## Browser vs Desktop

| | What you get |
|---|---|
| **Browser** ([open it](https://circuitspace-ai.vercel.app)) | Everything except USB upload |
| **Desktop (Windows installer)** | Adds USB upload and native file dialogs, with PlatformIO bundled |

## Keyboard Shortcuts

| Key | Action |
|---|---|
| `Ctrl` + `Z` | Undo |
| `Ctrl` + `Y` / `Ctrl` + `Shift` + `Z` | Redo |
| `Ctrl` + `S` | Save circuit |
| `Delete` / `Backspace` | Delete selection |
| `Esc` | Close menu or dialog |

## Project Status

CircuitSpace AI is in **beta**.

- ✅ Design, wiring, validation, code generation, simulation and the offline assistant are working
- ✅ Lessons, community board and PCB view with factory files
- ✅ Generated sketches compile end-to-end to real firmware
- ✅ Windows desktop installer with bundled PlatformIO (see [Get Started](#get-started))

## About

> **Find the mistake here. Not after you've soldered it.**

CircuitSpace AI pairs an AI assistant with a real Arduino/ESP32 simulator. Describe a circuit, watch it actually run, and catch the wiring mistake in the browser instead of on the bench. It exists because the gap between "I have an idea" and "I know if it works" should be minutes, not a trip to the parts drawer.

### Who built this
**[engrpanda](https://github.com/engrpanda)**, an electronics engineer (ECE, ECT) who builds robotics and embedded systems and bridges hardware with software to turn ideas into working prototypes. CircuitSpace AI grew out of that same habit: wanting to validate a circuit before committing a single wire to a breadboard.

*"Just a simple guy who loves panda and building stuff."*

---

## Credits

CircuitSpace AI is built on real hardware artwork and open-source software.

### Part artwork
Part of the artwork comes from open-source libraries of real hardware. The rest is original artwork drawn in code for this project, with the help of AI. None of it is stock icons.

| Source | License | Used for |
|---|---|---|
| [**wokwi-elements**](https://github.com/wokwi/wokwi-elements) by Wokwi | MIT | Boards, breadboards and common parts, including the Arduino Uno, resistor colour bands and most sensor modules |
| [**Fritzing**](https://fritzing.org) core parts library | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) | Breadboard-view graphics for the parts wokwi-elements doesn't cover: the KY sensor series, batteries, relays, the DFPlayer Mini, the SIM800L V2 GSM board, diodes and other discretes |
| **Original artwork** made for CircuitSpace AI, with the help of AI | This project's own | Drawn in code rather than copied from anywhere: the newer boards (ATtiny85, Raspberry Pi Pico and Pico W, the newer ESP32 boards, the Raspberry Pi models) and many newer parts such as chips, transistors and other semiconductors |

The part images in `assets/parts/` are captures of the app's component library, so they include all of this artwork. Fritzing artwork is reused and credited under the same CC BY-SA 3.0 terms.

### Built with
[React](https://react.dev) · [Vite](https://vitejs.dev) · [React Flow](https://reactflow.dev) · [Zod](https://zod.dev) · [Tauri](https://tauri.app) · [PlatformIO](https://platformio.org) · [Supabase](https://supabase.com) · [Vitest](https://vitest.dev)

Thank you to every maintainer and contributor behind these projects.

### Built by
**[@engrpanda](https://github.com/engrpanda)** · [engrpanda.github.io](https://engrpanda.github.io/)

---

## ☕ Support

If CircuitSpace AI helped you learn or build something, you can **[buy me a coffee on Ko-fi](https://ko-fi.com/engrpanda)**. It's completely optional, and the app stays free either way.

## Contact

Questions or suggestions? Email **[support.engrpanda@gmail.com](mailto:support.engrpanda@gmail.com)**, or open an [issue](https://github.com/engrpanda/CircuitSpaceAI/issues).

Built by [@engrpanda](https://github.com/engrpanda).
