# ☀️ Solar Powered Wireless EV Charging Station

A hardware prototype that charges an electric-vehicle model **without cables**, using **solar energy** and **inductive wireless power transfer**. An Arduino Nano detects the vehicle with an IR sensor, switches the wireless transmitter through a relay, and shows live status on an I2C LCD.

![Prototype](images/prototype.jpg)

---

## 📌 Table of Contents
- [Features](#-features)
- [How It Works](#-how-it-works)
- [System Block Diagram](#-system-block-diagram)
- [Hardware Required](#-hardware-required)
- [Pin Connections](#-pin-connections)
- [Circuit Diagrams](#-circuit-diagrams)
- [Software Setup](#-software-setup)
- [Operating States](#-operating-states)
- [Limitations](#-limitations)
- [Future Improvements](#-future-improvements)
- [Applications](#-applications)
- [License](#-license)

---

## ✨ Features
- Solar energy harvesting with a polycrystalline panel
- Reverse-current protection (1N4007) and ripple filtering (1000 µF / 16 V)
- Li-ion (18650) battery storage with a charging module
- Automatic vehicle detection using an IR obstacle sensor
- Relay-controlled wireless transmitter, ON only when a vehicle is present (no standby loss)
- Low-drop Schottky full-wave bridge rectifier (4 × 1N5819) on the vehicle
- Live status on a 16×2 I2C LCD
- COB LED on the vehicle as a visible charging/load indicator

---

## ⚙️ How It Works

**1. Solar generation and storage**
The solar panel output passes through a 1N4007 blocking diode and a 1000 µF / 16 V filter capacitor. This feeds (a) a battery charging module that charges the Li-ion pack and (b) a 7805 regulator that supplies +5 V to the Arduino Nano, IR sensor, LCD and relay through a master switch.

**2. Vehicle detection**
The IR sensor output is connected to Arduino pin **D2**. When the EV model parks over the pad, D2 goes LOW.

**3. Wireless transmission**
The Arduino sets pin **D3** HIGH, which energizes the relay. The relay connects regulated power to the wireless TX module, whose coil produces an alternating magnetic field. The LCD shows `CAR DETECTED / CHARGING ON`.

**4. Reception on the vehicle**
The RX coil on the EV picks up the field and induces an AC voltage. Four 1N5819 Schottky diodes rectify it, a 470 µF / 25 V capacitor smooths it, a 7805 regulates it, and a charging module charges the onboard battery and lights the COB LED.

**Theory used**
- Faraday's law: `E = -N · dΦ/dt`
- Mutual inductance: `M = k · √(L1 · L2)`
- Resonant frequency: `f0 = 1 / (2π√(LC))`
- Transfer efficiency: `η = (P_received / P_transmitted) × 100%`

---

## 🧩 System Block Diagram
![Block Diagram](images/block-diagram.png)

---

## 🔧 Hardware Required

| # | Component | Qty | Function |
|---|-----------|-----|----------|
| 1 | Polycrystalline solar panel | 1 | Converts sunlight to DC |
| 2 | 18650 Li-ion battery packs | 2 | Station and EV storage |
| 3 | Solar charge controller / step-up charger module | 2 | Battery charging |
| 4 | Arduino Nano (ATmega328P) | 1 | Main controller |
| 5 | IR obstacle sensor module | 1 | Detects EV on pad |
| 6 | L7805CV regulator IC | 3 | +5 V rails (control, TX stage, RX stage) |
| 7 | 5 V single-channel relay module | 1 | Switches power to wireless TX |
| 8 | Wireless power transmitter (TX) coil + driver | 1 | Generates magnetic field |
| 9 | Wireless power receiver (RX) coil | 1 | Picks up energy on EV |
| 10 | 16×2 LCD with I2C (PCF8574) adapter | 1 | Status display |
| 11 | COB LED | 1 | Load indicator on EV |
| 12 | TP4056 Li-ion charging module | 1 | CC-CV charging and protection |
| 13 | SPST rocker switches | 2 | Station and EV power switches |
| 14 | Perforated PCB (zero PCB) | 2 | Mounts Nano and 7805 circuit |
| 15 | 1N4007 diode | 1 | Reverse-current blocking |
| 16 | 1N5819 Schottky diodes | 4 | RX bridge rectifier |
| 17 | 1000 µF / 16 V and 470 µF / 25 V capacitors | 1 each | Filtering |
| 18 | Battery holders, DC jack, jumper wires | – | Connections |
| 19 | EV chassis (toy car) | 1 | Carries RX coil and load |

---

## 🔌 Pin Connections

| Module | Pin | Connects To |
|--------|-----|-------------|
| IR sensor | OUT | Arduino **D2** |
| IR sensor | VCC / GND | 5 V / GND |
| Relay module | IN | Arduino **D3** |
| Relay module | VCC / GND | 5 V / GND |
| Relay module | COM → NO | Regulated supply → Wireless TX |
| I2C LCD | SDA | Arduino **A4** |
| I2C LCD | SCL | Arduino **A5** |
| I2C LCD | VCC / GND | 5 V / GND |
| Solar panel (+) | via 1N4007 | Filter capacitor, 7805 IN, charger module |
| Wireless RX coil | AC output | 4× 1N5819 bridge → 470 µF → 7805 → charger → EV battery / LED |

---

## 📐 Circuit Diagrams

**Transmitter and control unit**
![Transmitter Circuit](images/circuit-transmitter.png)

**Receiver (EV side)**
![Receiver Circuit](images/circuit-receiver.png)

---

## 💻 Software Setup

1. Install the [Arduino IDE](https://www.arduino.cc/en/software)
2. Install the **LiquidCrystal I2C** library (Sketch → Include Library → Manage Libraries)
3. Open `code/solar_wireless_ev_charger.ino`
4. Select **Board:** Arduino Nano, **Processor:** ATmega328P (try "Old Bootloader" if upload fails)
5. Select the correct COM port and click **Upload**
6. If the LCD shows nothing, change the address `0x27` to `0x3F` and adjust the contrast trimpot

---

## 🔄 Operating States

| State | IR Sensor (D2) | Relay (D3) | EV LED | LCD Message |
|-------|----------------|------------|--------|-------------|
| Standby (no EV) | HIGH | LOW (OFF) | OFF | PLACE EV ON PAD / CHARGING OFF |
| EV on pad | LOW | HIGH (ON) | ON | CAR DETECTED / CHARGING ON |
| EV leaves | HIGH | LOW (OFF) | OFF | PLACE EV ON PAD / CHARGING OFF |

![Flowchart](images/flowchart.png)

---

## ⚠️ Limitations
- Solar output drops in cloudy, rainy, or night conditions, so battery backup is needed
- Efficiency falls quickly as the air gap grows or the coils are misaligned
- Linear 7805 regulators waste power as heat
- No foreign-object detection (metal near the pad can heat up)
- Prototype scale only, not suitable for real EV power levels

---

## 🚀 Future Improvements
- Resonant (LC-compensated) coupling for better range and efficiency
- MPPT solar charge controller
- Battery voltage and current monitoring on the LCD
- Foreign-object and over-temperature protection
- Automatic coil alignment guidance
- IoT dashboard (ESP32) for charging status

---

## 🌍 Applications
- Home garages and private parking
- Malls, offices, and hotels
- Bus terminals and highway rest areas
- Warehouse AGVs and forklifts
- Off-grid and rural charging points
- Foundation for future in-road dynamic charging

---

## 📄 License
Released under the [MIT License](LICENSE).

## 👤 Author
**YOUR_NAME**: [GitHub](https://github.com/YOUR_USERNAME)

⭐ If you found this project useful, please star the repo!
