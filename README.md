# Smart Parking System

An Arduino-based smart parking prototype that combines vehicle detection, automated access control, parking-space indicators, and environmental sensing to demonstrate intelligent parking management and energy-conscious lighting.

**Technologies:** Arduino Uno · C++ · Arduino IDE · HC-SR04 · HC-05 Bluetooth · I²C · PIR · LDR · Servo control

<div align="center">
  <img src="https://github.com/user-attachments/assets/32bdad10-7669-47e7-b744-7a1d0a85ff65" alt="Smart parking system project visual" width="640">
</div>

## Key Features

- **Voice-controlled entry and exit:** two ultrasonic sensors detect vehicles approaching and passing the gate. A Bluetooth serial command (`open` or `Open`) triggers the servo when the capacity conditions allow it.
- **Parking capacity:** the gate controller maintains a count initialized to four spaces, decrements it after an entry and increments it after an exit. A 16×2 LCD displays the count or a full-capacity message.
- **Individual space monitoring:** four ultrasonic sensors drive red/green LED pairs to indicate occupied and available spaces. A zero-distance reading retains the previous occupancy state.
- **Smart lighting:** an LDR determines whether the area is dark; lights stay on in darkness and are motion-activated by a PIR sensor in daylight.
- **Flame alert:** an analog flame sensor activates an LED and buzzer when its reading falls below the configured threshold.

## System Architecture

The project divides the functions across three Arduino Uno controllers. Each board runs an independent sketch.

| Controller | Sketch | Function |
|---|---|---|
| Gate | [`SERVOFINAL.ino`](firmware/SERVOFINAL/SERVOFINAL.ino) | Entry/exit detection, Bluetooth serial input, servo and LCD |
| Parking spaces | [`Parkingslotsonepin.ino`](firmware/Parkingslotsonepin/Parkingslotsonepin.ino) | Four distance measurements and occupancy LEDs |
| Environment | [`PIRLDRFlame.ino`](firmware/PIRLDRFlame/PIRLDRFlame.ino) | Ambient light, motion and flame sensing |

```mermaid
flowchart TD
    A[Smart Parking System] --> B[Gate controller]
    A --> C[Parking occupancy controller]
    A --> D[Environmental controller]
    B --> E[Ultrasonic sensors + Bluetooth]
    B --> F[Servo + LCD]
    C --> G[Four ultrasonic sensors]
    C --> H[Red / green LEDs]
    D --> I[LDR + PIR + flame sensor]
    D --> J[Lighting LEDs + buzzer]
```

## Circuit Design

<div align="center">
  <img src="docs/images/circuit-design.png" alt="Three-Arduino parking system circuit design" width="900">
</div>

The circuit illustrates the three subsystems. For the gate LCD, use the I²C interface specified in the firmware rather than the parallel LCD wiring shown in the conceptual drawing.

## Hardware

| Component | Purpose |
|---|---|
| 3 × Arduino Uno | Independent embedded controllers |
| 6 × HC-SR04 ultrasonic modules | Two gate sensors and four parking-space sensors |
| HC-05 Bluetooth module | Serial commands from a smartphone |
| SG90 servomotor | Gate actuation |
| 16×2 LCD with I²C backpack | Available-space display |
| LDR and PIR | Ambient light and motion sensing |
| Analog flame sensor module | Experimental flame detection |
| LEDs, buzzer, resistors, breadboards and wiring | Status indication and prototyping |

## Firmware and Pin Assignments

### 1. Gate controller

| Signal | Arduino Uno pin |
|---|---|
| Entrance TRIG / ECHO | D3 / D2 |
| Exit TRIG / ECHO | D11 / D12 |
| Servo | D10 |
| Status LED | D13 |
| HC-05 UART | D0 (RX), D1 (TX) |
| LCD I²C | A4 (SDA), A5 (SCL) |

The gate uses a 2–5 cm detection range (integer distance, `>= 2` and `< 6`), a 0° closed position and a 90° open position. The serial baud rate is 9600 and the LCD address is `0x27`.

### 2. Parking occupancy controller

| Space | TRIG | ECHO | Red LED | Green LED |
|---|---|---|---|---|
| 1 | D3 | D2 | A5 | A4 |
| 2 | D5 | D4 | A3 | A2 |
| 3 | D7 | D6 | A1 | A0 |
| 4 | D9 | D8 | D13 | D12 |

The ultrasonic time-of-flight measurements are converted into centimeters using `distance = duration * 0.034 / 2`. Distances greater than zero and up to 5 cm indicate occupancy.

### 3. Environmental controller

| Signal | Arduino Uno pin |
|---|---|
| PIR | D2 |
| Buzzer | D5 |
| Flame alert LED | D6 |
| Lighting LEDs | D8–D11 |
| Flame sensor analog output | A4 |
| LDR analog input | A5 |

The sketch uses an LDR threshold of 100, a four-second motion lighting delay and a flame threshold of 1010 (10-bit ADC readings). These thresholds depend on sensor orientation, wiring and calibration.

## Prototype

<div align="center">
  <img src="https://github.com/user-attachments/assets/0e01059e-8418-48bf-af5d-771f26cbff39" alt="Smart parking system prototype" width="720">
</div>

## Getting Started

1. Install Arduino IDE and select Arduino Uno as the target board.
2. Install the Arduino `Servo` and a compatible `LiquidCrystal_I2C` library with `init()` and `backlight()` support.
3. Open each `.ino` file from its matching folder under `firmware/` and upload it to a separate Uno.
4. Wire the sensors and actuators according to the corresponding pin table. Use current-limiting resistors for LEDs, a suitable power supply for the servo with a common ground, and appropriate voltage-level protection for the HC-05 RX input.
5. Pair a smartphone with the HC-05 in serial data mode and configure the connection for 9600 baud. Send `open` or `Open` as text without trailing line endings. A compatible phone app may translate spoken words into serial text; speech recognition is not performed on the Arduino itself.
6. Disconnect the Bluetooth module from D0/D1 while uploading firmware if it interferes with the USB serial connection. Test the gate, space LEDs, lighting and alert modules individually.

This is a tabletop educational prototype. The available-space counter is based on gate events, not synchronized with the individual occupancy sensors. Sensor thresholds require calibration, and the design is not intended for real vehicle barriers or certified fire detection. Debug messages and Bluetooth commands share the gate's serial interface.

## Team

Developed as an undergraduate **CC415 – Data Acquisition Systems** team project.

- Zyad Shrin
- Farah Atef
- Habiba Ahmed
- Norin HossamEldin
