# Bluetooth Traffic-Light Controller

CET 2411 Final Project — Richard Ramsey
New York City College of Technology, Fall 2026
Instructor: Prof. M.A. Rhode

## Purpose

An instructor or technician running a traffic-light demonstration usually has
to stand at the controller to change the lights. This project removes that
limit: a Raspberry Pi Pico 2 W runs a three-light traffic signal (red, yellow,
green), and the operator controls it wirelessly from a phone or browser over
Bluetooth Low Energy (BLE). A physical potentiometer on the board sets the
speed of the automatic blink and fade patterns, so the demonstration combines
wireless commands with a hands-on physical input.

## Features

Send one plain-text command at a time over BLE:

| Command  | Action                                                        |
|----------|---------------------------------------------------------------|
| `red`    | Red LED on solid, others off                                  |
| `yellow` | Yellow LED on solid, others off                               |
| `green`  | Green LED on solid, others off                                |
| `blink`  | Cycles red → yellow → green, one LED at a time                |
| `fade`   | Each colour fades in and out in turn (red, yellow, green)     |
| `off`    | All LEDs off                                                  |

- Commands are case-insensitive (`Red` works) and unknown words are ignored.
- Blink step is 1000 ms and fade updates every 20 ms; both are scaled by the
  potentiometer (0.5x to 1.5x timing multiplier).
- LEDs are dimmable through hardware PWM.
- Every received message is printed to the USB Serial Monitor, which makes
  the communication easy to demonstrate and debug.

## Hardware

- Raspberry Pi Pico 2 W
- 3 LEDs (red, yellow, green)
- 3 x 220 Ω resistors
- 1 x 10 kΩ potentiometer (B10K)
- Breadboard and jumper wires
- USB data cable

### GPIO assignments

| Component            | Pico pin | Notes                                  |
|----------------------|----------|----------------------------------------|
| Red LED              | GP5      | Through 220 Ω to anode, cathode to GND |
| Yellow LED           | GP10     | Through 220 Ω to anode, cathode to GND |
| Green LED            | GP15     | Through 220 Ω to anode, cathode to GND |
| Potentiometer wiper  | GP26     | ADC0; outer pins to 3V3 and GND        |

LED polarity: long leg (anode) toward the resistor/GPIO, short leg
(cathode) to GND.

### Prototype

![Prototype breadboard](prototype.jpg)

## Software design

- **Input class** — `POTENTIOMETER` (`potentiometer.h`) reads the analog
  potentiometer on ADC0 and returns a 0–4095 value.
- **Output class** — `DIMMABLE_LED` (`LED.h`) drives each LED with hardware
  PWM and sets brightness from 0 to 100 percent.
- **Timer** — `TIMER` (`timer.h`) provides non-blocking timing, so blink and
  fade patterns run while the program keeps listening for BLE commands.
- **State machine** — six operating states: OFF, RED, YELLOW, GREEN, BLINK,
  FADE. A received command changes the state; the main loop updates the LEDs
  for the current state.
- **Communication** — BLE peripheral advertising as `CET2411_01`, using the
  MicroBlue service. Commands are written to the RX characteristic as plain
  text.

## Dependencies

- Raspberry Pi Pico SDK 2.3.1 (native C++ SDK, board `pico2_w`)
- BTstack BLE libraries from the Pico SDK (`pico_btstack_ble`,
  `pico_btstack_cyw43`, `pico_cyw43_arch_poll`)
- MicroBlue course library files included in this repository
  (`microblue.h/.cpp`, `microblue_protocol.h/.cpp`, `btstack_config.h`,
  `microblue_profile.gatt`). See `THIRD_PARTY_NOTICES.md`.

## Build and upload

1. Install VS Code with the Raspberry Pi Pico extension (SDK 2.3.1).
2. Create a Pico project named `blue_commander` for the Pico 2 W with
   Console over USB, then copy the files from this repository into the
   project folder, beside `CMakeLists.txt`.
3. Compile the project. The build produces `build/blue_commander.uf2`.
4. Hold the BOOTSEL button while plugging in the Pico. Copy
   `blue_commander.uf2` onto the RP2350 drive that appears. The board
   reboots and starts advertising as `CET2411_01`.

## Operating instructions

1. Plug in the Pico with a USB cable (no BOOTSEL).
2. Optional: open the VS Code Serial Monitor at 115200 baud with CRLF line
   ending to watch received commands.
3. Open the City Tech BLE Connect page in Microsoft Edge or Chrome:
   https://quantsignals.github.io/ble/
4. Scan, select `CET2411_01`, and connect.
5. Set the message format to **Plain text (HM-10)**.
6. Type a command (`red`, `yellow`, `green`, `blink`, `fade`, `off`) and
   send it. Turn the potentiometer to change the blink/fade speed.
