# LPC2129 CAN Fire-Detection and Response System

## Overview

This project contains firmware for a two-node firefighting prototype built around the **NXP LPC2129**. The first LPC2129 node reads an active-low flame sensor, moves a servo using PWM, and sends the detected state and scan position over CAN. The second LPC2129 node receives CAN messages, displays the status on a 16x2 LCD, and briefly activates its pump-control output, LED, and buzzer when fire is reported.

The firmware uses the LPC2129's on-chip CAN controllers. A CAN transceiver is required to connect the controller pins to the physical CANH/CANL bus.

## System Layout

```mermaid
flowchart LR
    S["Active-low flame sensor<br/>P0.10"] --> E1["LPC2129 ECU1<br/>PWM servo and CAN transmit"]
    V["Servo<br/>PWM3 on P0.1"] <--> E1
    E1 -->|"CAN controller 2<br/>ID 0x100"| BUS["CAN transceivers and CAN bus"]
    BUS --> E2["LPC2129 ECU2<br/>CAN receive and outputs"]
    E2 --> LCD["16x2 LCD"]
    E2 --> OUT["Pump-control output, LED, buzzer"]
```

Each ECU is a separate LPC2129-based node running its corresponding firmware.

## Hardware Connections

| ECU | Function | LPC2129 port pin | Notes |
|---|---|---|---|
| ECU1 | Flame sensor output | P0.10 | Active low |
| ECU1 | Servo signal | P0.1 / PWM3 | Position controlled by PWM |
| ECU1 and ECU2 | CAN2 receive | P0.23 / RD2 | Connect through a CAN transceiver |
| ECU1 and ECU2 | CAN2 transmit | P0.24 / TD2 | Connect through a CAN transceiver |
| ECU2 | Pump-control output | P0.10 | Active-low 200 ms pulse on fire report |
| ECU2 | LED | P0.12 | Active-low 200 ms pulse on fire report |
| ECU2 | Buzzer | P0.13 | Active-low 200 ms pulse on fire report |
| ECU2 | LCD control | P0.8 (RS), P0.9 (Enable) | 4-bit interface |
| ECU2 | LCD data | P0.14-P0.17 | 4-bit interface |

P0.11 is configured as an ECU2 output but is not used by the current response logic. The pump must be driven through an appropriately rated driver or relay, not directly from an LPC2129 GPIO pin. Use the required CAN transceiver and bus termination for the hardware setup.

## Firmware Behavior

### ECU1

1. Configures P0.1 for PWM3, P0.10 as the flame-sensor input, and CAN controller 2.
2. Steps through PWM match values `0`, `500`, `1000`, `1500`, and `2000`, with a one-second delay between steps.
3. Checks the active-low flame input at each position.
4. On detection, sends CAN ID `0x100` with fire state `1` and the current scan value (`0`, `90`, `180`, `270`, or `360`), then holds the position while the sensor remains active.
5. Resumes scanning after the sensor becomes inactive.

### ECU2

1. Initializes CAN controller 2 and the LCD.
2. Waits for CAN messages and handles messages with ID `0x100`.
3. When the received fire state is `1`, displays the fire status and scan value and pulses the pump-control output, LED, and buzzer low for 200 ms.
4. If a message with fire state `0` is received, displays the no-fire status and leaves the outputs off.

The current ECU1 main loop sends a fire-detected message but does not send a fire-cleared message. Therefore, ECU2's no-fire display branch is available in its receiver logic but is not reached through the current ECU1 main loop.

## CAN Configuration

- Controller: CAN controller 2 on each LPC2129
- CAN identifier: `0x100`
- Bit rate configured in `CAN.h`: 125 kbps at a 60 MHz peripheral clock
- Data length configured by ECU1: 8
- ECU1 places the fire state and scan value in the CAN message structure's `byteA` and `byteB` fields

Both nodes must use matching CAN bit timing and connect via suitable transceivers. CAN2's LPC2129 controller pins are not direct CANH/CANL bus pins.

## Project Files

| File | Purpose |
|---|---|
| `ecu1.c` | Flame sensing, PWM3 servo scan, and CAN transmission |
| `ecu2.c` | CAN reception, LCD status, and response outputs |
| `CAN.h` | CAN message structure and CAN controller 2 functions |
| `lcd4.h` | 4-bit LCD routines |
| `delay.h` | Millisecond delay routine |

## Build and Hardware Notes

Build the ECU1 and ECU2 source files as separate firmware images using a toolchain configured for the LPC2129 and its startup/device files. Check the target MCU and clock settings in the project configuration before programming either board. Confirm the pin mux, transceiver wiring, CAN bit rate, sensor polarity, servo supply, and output-driver ratings on the assembled hardware.

This is a prototype implementation, not a certified fire-safety device. The current firmware does not implement a CAN timeout/watchdog, pump dry-run protection, or emergency-stop handling. Do not rely on it as the sole protection for people, equipment, or facilities.
