# CAN-Bus Enabled Smart Firefighting Robot

## 1. Project Overview

This project is a low-cost embedded firefighting and industrial safety prototype. It uses two electronic control units:

- **ECU1** detects fire and controls the servo position.
- **ECU2** receives the CAN status and controls the dashboard, pump, LED, and buzzer.

The system is designed to detect a flame, identify the servo direction, send that information over CAN bus, and activate an extinguishing response. It provides a simple, reliable alternative to systems that depend on only one controller.

## 2. System Architecture

ECU1 reads an active-low flame sensor, moves a PWM-controlled servo, and sends a CAN frame with the fire state and angle. ECU2 receives the frame and updates the LCD and output devices.

```mermaid
flowchart LR
    A["Flame Sensor - P0.10"] --> B["ECU1 - Detection Unit"]
    C["Servo Motor - PWM3"] --> B
    B -->|"CAN ID 0x100"| D["CANH and CANL"]
    D --> E["ECU2 - Dashboard Unit"]
    E --> F["16x2 LCD"]
    E --> G["Pump Relay and Pump"]
    E --> H["LED"]
    E --> I["Buzzer"]

    style A fill:#E8F3FF,stroke:#7AA7D8,color:#000000
    style B fill:#DFF5E7,stroke:#78B38A,color:#000000
    style C fill:#FFF2CC,stroke:#D1B85A,color:#000000
    style D fill:#ECE5F5,stroke:#A58DBD,color:#000000
    style E fill:#DFF5E7,stroke:#78B38A,color:#000000
    style F fill:#E8F3FF,stroke:#7AA7D8,color:#000000
    style G fill:#FFE7E7,stroke:#D49A9A,color:#000000
    style H fill:#FFF2CC,stroke:#D1B85A,color:#000000
    style I fill:#FFE7E7,stroke:#D49A9A,color:#000000
```

### CAN Communication

- Protocol: CAN 2.0A
- Fire status ID: `0x100`
- Baud rate: 125 kbps in the existing CAN configuration
- CAN receive pins: P0.23
- CAN transmit pins: P0.24
- Frame fields:
  - `byteA`: fire state, `1` for detected and `0` for no fire
  - `byteB`: detected servo angle

## 3. Working Principle

1. ECU1 initializes P0.1 as PWM3, P0.10 as a flame sensor input, and the CAN controller.
2. ECU1 moves the servo across PWM positions from `0` to `2000`.
3. ECU1 checks P0.10 after moving to each position.
4. P0.10 is active low, so a low level indicates that fire or flame is detected.
5. ECU1 sends CAN ID `0x100` containing fire state `1` and the current angle value.
6. ECU1 holds the current servo position while flame is continuously detected.
7. ECU2 receives the frame through CAN and clears the 16x2 LCD.
8. ECU2 displays `Fire Detected`, the angle, and `PS:ON`.
9. ECU2 pulses P0.10, P0.12, and P0.13 low for 200 ms to activate the pump-related output, LED, and buzzer.
10. ECU2 turns the outputs off after the pulse and continues waiting for CAN frames.

## 4. ECU1: Detection and Servo Control

```mermaid
flowchart LR
    A["Input: Flame sensor P0.10"] --> B["Initialize PWM and CAN"]
    B --> C["Move servo through scan positions"]
    C --> D["Read P0.10"]
    D -->|"No flame"| C
    D -->|"Flame detected"| E["Hold servo position"]
    E --> F["Send CAN ID 0x100"]
    F --> G["Send fire = 1 and angle"]

    style A fill:#E8F3FF,stroke:#7AA7D8,color:#000000
    style B fill:#DFF5E7,stroke:#78B38A,color:#000000
    style C fill:#FFF2CC,stroke:#D1B85A,color:#000000
    style D fill:#ECE5F5,stroke:#A58DBD,color:#000000
    style E fill:#FFE7E7,stroke:#D49A9A,color:#000000
    style F fill:#ECE5F5,stroke:#A58DBD,color:#000000
    style G fill:#DFF5E7,stroke:#78B38A,color:#000000
```

### ECU1 Pin and Output Details

| Function | LPC2148 Pin | Behavior |
|---|---|---|
| Flame sensor | P0.10 | Active-low fire detection |
| Servo PWM | P0.1, PWM3 | Servo position control |
| CAN receive | P0.23 | Receives CAN2 input |
| CAN transmit | P0.24 | Transmits CAN2 output |

The existing source scans five servo PWM positions and sends the current angle as `0`, `90`, `180`, `270`, or `360`. These values represent the source code angle sequence, not necessarily exact mechanical degrees.

## 5. ECU2: Dashboard and Output Control

```mermaid
flowchart LR
    A["Input: CAN frame 0x100"] --> B["Receive and decode frame"]
    B --> C["Clear LCD"]
    C --> D["Fire state = 1?"]
    D -->|"Yes"| E["Display Fire Detected"]
    E --> F["Display angle"]
    F --> G["Pulse pump, LED and buzzer"]
    G --> H["Turn outputs off"]
    D -->|"No"| I["Display No fire and System Normal"]

    style A fill:#ECE5F5,stroke:#A58DBD,color:#000000
    style B fill:#F3F7FA,stroke:#9CAAB5,color:#000000
    style C fill:#E8F3FF,stroke:#7AA7D8,color:#000000
    style D fill:#FFF2CC,stroke:#D1B85A,color:#000000
    style E fill:#FFE7E7,stroke:#D49A9A,color:#000000
    style F fill:#E8F3FF,stroke:#7AA7D8,color:#000000
    style G fill:#FFE7E7,stroke:#D49A9A,color:#000000
    style H fill:#F3F7FA,stroke:#9CAAB5,color:#000000
    style I fill:#DFF5E7,stroke:#78B38A,color:#000000
```

### ECU2 Pin and Output Details

| Function | LPC2148 Pin | Behavior |
|---|---|---|
| Pump-related output | P0.10 | Active low pulse |
| LED | P0.12 | Active low pulse |
| Buzzer | P0.13 | Active low pulse |
| LCD RS | P0.8 | 4-bit LCD control |
| LCD Enable | P0.9 | 4-bit LCD control |
| LCD Data | P0.14-P0.17 | 4-bit LCD data |

P0.11 is initialized as an output in the source, but it is not used by the ECU2 control logic.

## 6. Important Files

| File | Purpose |
|---|---|
| `ecu1.c` | ECU1 initialization, flame sensing, PWM servo control, and CAN transmission |
| `ecu2.c` | CAN reception, LCD dashboard, pump output, LED, and buzzer control |
| `CAN.h` | CAN message structure and CAN initialization, transmit, and receive functions |
| `lcd4.h` | 4-bit LCD initialization, commands, characters, and text functions |
| `delay.h` | Timer-based millisecond delay function |
| `README.md` | Project documentation and system overview |
| `result` | Repository reference entry |

## 7. Hardware Setup

Typical hardware components are:

- Two LPC2148 or LPC2138-compatible boards
- One IR flame sensor module
- One servo motor, such as SG90 or MG90S
- One 16x2 LCD
- One relay module
- One submersible pump
- LED and buzzer
- CAN transceiver support for P0.23 and P0.24
- 120-ohm CAN termination resistors at the two bus ends
- Separate pump power supply with a common ground for the logic circuit

For a real LPC2148 build, the pump supply and motor side must remain isolated from the logic side using a suitable relay and protection components.

## 8. CAN Frame Summary

| CAN ID | Direction | DLC | Payload |
|---|---|---|---|
| `0x100` | ECU1 to ECU2 | 8 | Fire state in `byteA`, angle in `byteB` |

The current source uses a frame with 8 data-length bits and CAN 125 kbps. The description is a focused implementation guide rather than the full Arduino-level CAN protocol suggested in the reference document.

## 9. Safety and Fault-Handling Design

The reference project recommends the following safety improvements:

- Add a CAN watchdog that turns the pump off when ECU1 data stops.
- Add a three-level fire warning system for safe, warning, and confirmed fire states.
- Add a tank-level float switch and block pump operation when the tank is empty.
- Add a three-second pump soak time after the flame disappears.
- Limit continuous pump operation to protect the pump motor.
- Add emergency stop CAN support with high priority.
- Confirm fire only after repeated sensor readings to reduce false alarms.

These features are useful design enhancements, but they are not all implemented in the current source code.

## 10. Testing and Expected Results

| Test | Expected Result |
|---|---|
| System startup | LCD shows `FIRE ROBOT` and `SYSTEM READY` |
| Servo scan | Servo moves through the PWM scan positions |
| Flame detected | LCD shows `Fire Detected` and the angle |
| Fire response | Pump-related output, LED, and buzzer pulse for 200 ms |
| Flame removed | ECU1 continues scanning again after detecting the sensor release |
| CAN frame monitoring | ECU2 receives ID `0x100` and updates the LCD |
| CAN disconnection | A hardware/software watchdog should be added for fail-safe shutdown |

## 11. Limitations

- The current implementation uses only one active-low flame sensor.
- The servo is moved in fixed PWM steps rather than reading a flame intensity value.
- ECU2 does not implement a full CAN timeout or watchdog in the current source.
- There is no tank-level float switch or pump dry-run protection in the existing code.
- The source does not implement separate green, yellow, and red status LEDs.
- Water is suitable only for appropriate fire classes and is unsafe for some electrical or oil fires.

## 12. Future Improvements

- Add analog flame intensity and 180-degree 5-degree scanning.
- Add Level 0, Level 1, and Level 2 fire states.
- Implement the three-second pump soak and pump run-time limit.
- Add CAN alive counters and watchdog frames.
- Add a tank float switch and emergency stop frame.
- Upgrade to a mobile chassis with obstacle detection.
- Add a gas sensor, temperature sensor, camera, or remote dashboard.
