# EduCore – ESP32-Based Computer Architecture Trainer

**A low-cost embedded computer architecture and memory technology learning platform using ESP32, SPI Flash and I2C EEPROM.**

EduCore lets students write simple assembly programs in a web application, convert them to machine code, store them in real external memory chips through an ESP32, and read the memory contents back after a power cycle. It is built from ready-made modules, with no custom PCB, so it is cheap, portable and easy to reproduce in a college lab.

- 🌐 **Web application (compiler):** https://educore.ccbp.tech/
- 🗄️ **Firebase 1 (assembly code / cache):** https://edushet-default-rtdb.firebaseio.com/
- 💻 **Source code:** https://github.com/Shantanu-Pagar-WCE/EduCore

---

## Why EduCore?

Computer architecture is usually taught with lectures and software simulators, so students never see a processor talking to real memory. EduCore closes that gap by letting students:

- write and compile assembly programs on a website,
- watch the program move through the cloud to the ESP32 and into real memory chips,
- compare two memory technologies (**SPI Flash** vs **I2C EEPROM**) on the same board,
- see the difference between SPI and I2C communication in actual hardware.

## How it works

```
Web App ──► Firebase 1 ──► ESP32 ──► SPI Flash (W25Q32)
(assembly)  (cache)        (assemble)  I2C EEPROM (AT24C256)
                              │
                              ▼  after power cycle + Data Upload button
                          Firebase 2 ──► Web App (SHOW page)
                          (retrieved data)
```

1. **Write:** the user writes assembly code in the web editor and clicks **RUN**. The code is sent to **Firebase 1**, which acts as a temporary cache.
2. **Convert and store:** the ESP32 connects to Wi-Fi, reads the code from Firebase 1, converts it to machine code (for example `MOV R1, #10` becomes `0x10 0x01 0x0A`: opcode, register, value) and stores it in the selected memory, SPI Flash or I2C EEPROM.
3. **Power cycle:** power the kit OFF and ON to show that the stored data survives.
4. **Read back:** pressing **Data Upload** makes the ESP32 read both memories and update **Firebase 2** over Wi-Fi.
5. **View:** on the **SHOW** page the user selects SPI Flash or EEPROM and the data is fetched from Firebase 2 and displayed for comparison.

## Hardware

| Component | Details | Interface |
|---|---|---|
| ESP32 DevKit V1 (ESP32-WROOM-32) | Main MCU / CPU emulator, Wi-Fi | – |
| W25Q32 SPI Flash | 32 Mbit (4 MB), erase before rewrite | SPI |
| AT24C256 EEPROM | 256 Kbit (32 KB), byte-wise write | I2C |
| OLED display | Instruction / status display | I2C (shared bus) |
| 3 push buttons | EEPROM Clear, Flash Clear, Data Upload | GPIO |
| Power switch | Power OFF / ON for the power-cycle demo | – |
| Power | USB 5 V, memories and OLED run on 3.3 V | – |

### Pin mapping

| Signal | ESP32 GPIO |
|---|---|
| Flash CS | 5 |
| Flash MOSI (DI) | 23 |
| Flash MISO (DO) | 19 |
| Flash SCLK | 18 |
| EEPROM / OLED SDA | 21 |
| EEPROM / OLED SCL | 22 |
| EEPROM Clear button | 13 |
| Flash Clear button | 14 |
| Data Upload button | 12 |

> Add your photos here, for example `docs/hardware.jpg`, `docs/circuit.png` and `docs/architecture.png`:
>
> `![Hardware](docs/hardware.jpg)` · `![Circuit](docs/circuit.png)` · `![Architecture](docs/architecture.png)`

## Supported instructions

| Instruction | Meaning |
|---|---|
| `MOV` | Move data |
| `ADD` | Addition |
| `SUB` | Subtraction |
| `LDR` | Load data |
| `STR` | Store data |
| `END` | End of program |

Sample program:

```asm
; Sample Assembly Program
MOV R1, #10
MOV R2, #20
ADD R3, R1, R2
SUB R4, R2, R1
MOV R5, #0
END
```

## Firebase data structure

**Firebase 1** stores each instruction as a line under `programs`:

```
programs
 ├─ l1
 │   ├─ operand: "MOV"
 │   ├─ destination: "R1"
 │   └─ source: "#10"
 ├─ l2 ...
 └─ l3 ...
```

**Firebase 2** stores the values read back from the memories:

```
EEPROM
 ├─ R0 … R7
Flash
 ├─ R0 … R7
```

## Control buttons

| Button | Action |
|---|---|
| **Data Upload** (GPIO 12) | Read both memories and send the data to Firebase 2 |
| **Flash Clear** (GPIO 14) | Erase the SPI Flash data |
| **EEPROM Clear** (GPIO 13) | Clear the EEPROM data |
| **Power switch** | Power cycle to demonstrate non-volatile storage |

## Getting started

1. **Clone the repository**
   ```bash
   git clone https://github.com/Shantanu-Pagar-WCE/EduCore.git
   cd EduCore
   ```
2. **Build the hardware** using the pin mapping and circuit diagram above.
3. **Set up Firebase:** create two Realtime Databases (one for assembly code, one for retrieved data) and put their URLs and credentials in the website and ESP32 configuration.
4. **Flash the ESP32:** open the firmware in the Arduino IDE, enter your Wi-Fi name, password and Firebase details, select *ESP32 Dev Module*, then upload.
5. **Open the web app** (https://educore.ccbp.tech/ or your own deployment), write a program and click **COMPILE** then **RUN**.
6. After the ESP32 stores the data, power cycle the kit, press **Data Upload**, then open **SHOW** and choose a memory to view.

> Update the folder names and setup steps above to match the actual layout of this repository.

## Tech stack

- **Hardware:** ESP32, W25Q32 SPI Flash, AT24C256 I2C EEPROM, I2C OLED
- **Firmware:** Arduino IDE (C/C++)
- **Web application:** assembly editor with COMPILE / RUN / SHOW / HELP
- **Cloud:** Firebase Realtime Database (two instances)

## Future scope

Cache memory, interrupt handling, pipelined architecture, RISC-V support, FPGA implementation, additional communication interfaces and cloud-based learning features.

## Team (Group 08)

- Om Jathar
- Junaid Patil
- Shantanu Pagar

**Guide:** Dr. (Mrs.) A. A. Agashe  **Co-Guide:** Ms. S. U. Patil
Walchand College of Engineering, Sangli

## License

Add a license of your choice (for example MIT) in a `LICENSE` file.
