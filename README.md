# 🔌 Embedded Systems Programming Training Course

> Hands-on embedded systems coursework covering ATmega32 microcontroller programming, Arduino hardware interfacing, and low-level C/C++ for real embedded applications.

---

## 📌 About This Repository

This repository contains my completed work from a professional **Embedded Systems Programming Training Course** undertaken during my time at UST Global. The course covered the full stack of embedded development — from understanding 8-bit microcontroller architecture and memory layout, to writing, compiling, and deploying working programs onto real hardware.

Every assignment was built to run on physical hardware, not just simulate — giving me practical experience with the kind of embedded environments used in industrial and semiconductor validation contexts.

---

## 🧠 What I Learned

| Topic | Details |
|---|---|
| **Microcontroller Architecture** | ATmega32 internal registers, memory map, I/O ports |
| **Embedded C Programming** | Operators, data types, control flow for constrained hardware |
| **C/C++ Fundamentals** | Low-level programming concepts applied to embedded targets |
| **Arduino Programming** | Sketch development, GPIO control, peripheral libraries |
| **AVR Assembly** | Reading and understanding compiled `.hex` and `.asm` output |
| **Peripheral Interfacing** | LED control, RGB LED driver (TLC59731 via SPI), keypad input, alarm clock |
| **Memory Management** | Stack, heap, registers, and memory architecture in embedded systems |
| **Hardware Debugging** | Testing programs on physical circuits, tracing hardware behaviour |

---

## 📁 Repository Structure

```
📦 Embedded-Systems-Programming-Training-Course
│
├── 📄 Assignments (8 graded)
│   ├── Midhul M S_Assignment_1.pdf    — Embedded C basics & operators
│   ├── Midhul M S_Assignment_2.pdf    — Data types & memory concepts
│   ├── Midhul M S_Assignment_3.pdf    — ATmega32 I/O port programming
│   ├── Midhul M S_Assignment_4.pdf    — Peripheral interfacing
│   ├── Midhul M S_Assignment_5.pdf    — Timers & interrupts
│   ├── Midhul M S_Assignment_6.pdf    — Serial communication
│   ├── Midhul M S_Assignment_7.pdf    — Advanced embedded C
│   └── asignment 8.txt                — Final embedded project
│
├── 🔧 Arduino / AVR Code
│   ├── Blink.ino.hex                  — Basic LED blink (compiled Arduino sketch)
│   ├── Blink1.ino.hex                 — LED blink variant
│   ├── Blink1.ino.hex.asm             — AVR Assembly output of blink sketch
│   ├── RGB_LED_TLC59731.ino.hex       — RGB LED driver via TLC59731 (SPI)
│   ├── RGB_LED_TLC59731.ino.hex.asm   — Assembly output for RGB LED program
│   ├── alaram clock.txt               — Alarm clock program (ATmega32)
│   ├── code keypad.txt                — Keypad input handling
│   ├── keypad number save.txt         — Keypad number storage program
│   └── atmega 32.txt                  — ATmega32 register-level code
│
├── 📊 Training Presentations
│   ├── c and c++.pptx                 — C/C++ fundamentals for embedded
│   ├── operators in Embedded C.pptx   — Operators and expressions in embedded C
│   ├── memory.pptx                    — Memory architecture in microcontrollers
│   ├── Assignment for Embedded Processors.pptx
│   ├── Presentation1.pptx
│   └── Presentation2.pptx
│
└── 📸 Hardware Photos
    └── Screenshots & circuit images   — Real hardware setup and testing
```

---

## ⚙️ Hardware & Tools Used

| Category | Details |
|---|---|
| **Microcontroller** | ATmega32 (AVR 8-bit) |
| **Development Board** | Arduino (AVR-based) |
| **RGB Driver IC** | TLC59731 (SPI protocol) |
| **Input Peripheral** | 4x4 Matrix Keypad |
| **IDE / Toolchain** | Arduino IDE · AVR-GCC · AVRDUDE |
| **Languages** | Embedded C · C++ · AVR Assembly |
| **OS** | Windows · Linux |

---

## 💡 Key Projects

### 🔴 LED Blink — Digital I/O Control
Basic GPIO programming on ATmega32 — controlling digital output pins to blink an LED at defined intervals. Compiled to `.hex` and flashed to hardware.

### 🌈 RGB LED Driver (TLC59731)
Programmed an RGB LED using the TLC59731 driver IC over SPI communication. Includes full `.ino.hex` compiled output and AVR Assembly disassembly for inspection.

### ⏰ Alarm Clock
Timer-based alarm clock program using ATmega32 timers and interrupt service routines. Demonstrates timing precision and real hardware I/O output.

### ⌨️ Keypad Input Handler
Matrix keypad scanning and number storage program — handles debouncing, key mapping, and memory storage for entered values.

---

## 🏗️ How to Run

### Prerequisites
- [Arduino IDE](https://www.arduino.cc/en/software) (v1.8+ or v2.x)
- AVR-GCC toolchain
- AVRDUDE (for ATmega32 flashing)

### Flash a `.hex` file to ATmega32
```bash
avrdude -p atmega32 -c usbasp -U flash:w:Blink.ino.hex:i
```

### Open an Arduino sketch (`.ino`)
Open Arduino IDE → File → Open → select the `.ino` file → Upload to board.

---

## 🎯 Why Embedded Systems?

My interest in embedded systems grew directly from my professional work validating GPU and display drivers at Intel (via UST Global). Working daily with hardware-level tools — WPA, ETW, GPU Trace, and code-level debugging in C/C++ — made me curious about what happens below the driver layer: how microcontrollers manage memory, handle peripherals, and execute instructions at the register level.

This training course gave me hands-on answers to those questions. It strengthened my foundation in embedded C, hardware interfacing, and low-level system behaviour — skills I now apply when reasoning about validation failures, test plan design, and root-cause analysis in embedded software environments.

---

## 👤 Author

**Midhul M S**
Validation & Test Engineer | Data & AI Analytics
📍 Paris, France
📧 midhulmsofficial@gmail.com
🔗 [LinkedIn](https://linkedin.com/in/midhulms)

---

## 📄 License

This repository contains personal coursework and training materials. Code samples are free to reference for educational purposes.
