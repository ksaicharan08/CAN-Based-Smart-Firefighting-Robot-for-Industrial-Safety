# CAN-Bus Enabled Smart Firefighting Robot

## 1. Project Overview

This project is a simple firefighting robot that uses one ECU to scan for fire and a second ECU to show the status and control output devices. The two ECUs communicate through CAN bus.

The robot uses a flame sensor, a servo motor, an LCD display, a pump output, an LED, and a buzzer.

## 2. Architecture

ECU1 detects fire and sends the fire status and servo angle to ECU2 through the CAN bus. ECU2 receives the message and updates the LCD and output devices.

```mermaid
flowchart LR
    A["Flame Sensor - P0.10"] --> B["ECU1 - ecu1.c"]
    C["Servo Motor - PWM3"] --> B
    B -->|"CAN ID 0x100"| D["CAN Bus"]
    D --> E["ECU2 - ecu2.c"]
    E --> F["LCD Display"]
    E --> G["Pump Output - P0.10"]
    E --> H["LED - P0.12"]
    E --> I["Buzzer - P0.13"]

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

## 3. Working Principle

1. ECU1 initializes the PWM servo control and CAN interface.
2. ECU1 moves the servo through PWM values 0, 500, 1000, 1500, and 2000. It waits for 1 second after each position change.
3. The flame sensor at P0.10 is checked continuously. A low P0.10 level means fire is detected because the sensor is active low.
4. When fire is detected, ECU1 sends fire value `1` and the current angle value (`0`, `90`, `180`, `270`, or `360`) using CAN ID `0x100`.
5. ECU1 remains at the detected servo position while the fire sensor stays active.
6. ECU2 receives the CAN frame and clears the LCD.
7. ECU2 displays `Fire Detected` and the angle. It turns the pump output, LED, and buzzer on by pulling their pins low for 200 ms, then turns them off.
8. If ECU2 receives a frame with fire value `0`, it displays `No fire` and `System Normal`; however, the current ECU1 `main()` code sends only the fire-detected frame.

## 4. File Explanation

- `ecu1.c` - Initializes ECU1, controls the servo using PWM3, reads the flame sensor, and sends status through CAN.
- `ecu2.c` - Receives CAN messages, displays fire status and angle on a 16x2 LCD, and controls the pump, LED, and buzzer.
- `CAN_header.h` - Defines the CAN message structure and CAN initialization, transmit, and receive functions.
- `lcd4bitheader.h` - Contains the 4-bit LCD initialization and display functions.
- `delay.h` - Provides the timer-based `delay_ms()` function.
- `ECU1tx.uvproj` - Keil project configuration for the ECU1 transmitter.
- `ECU2rx.uvproj` - Keil project configuration for the ECU2 receiver.

## 5. ECU1 Diagram

```mermaid
flowchart LR
    A["Input: Flame sensor P0.10"] --> B["Read active-low signal"]
    B --> C["Servo scan: 0 to 2000 PWM"]
    C --> D["Fire detected?"]
    D -->|"Yes"| E["Create CAN frame"]
    E --> F["CAN ID: 0x100"]
    F --> G["Output: Servo and CAN status"]
    D -->|"No"| C

    style A fill:#E8F3FF,stroke:#7AA7D8,color:#000000
    style B fill:#F3F7FA,stroke:#9CAAB5,color:#000000
    style C fill:#FFF2CC,stroke:#D1B85A,color:#000000
    style D fill:#ECE5F5,stroke:#A58DBD,color:#000000
    style E fill:#DFF5E7,stroke:#78B38A,color:#000000
    style F fill:#ECE5F5,stroke:#A58DBD,color:#000000
    style G fill:#FFE7E7,stroke:#D49A9A,color:#000000
```

## 6. ECU2 Diagram

```mermaid
flowchart LR
    A["Input: CAN frame ID 0x100"] --> B["CAN receive"]
    B --> C["Read fire and angle"]
    C --> D["Clear LCD"]
    D --> E["Fire value = 1?"]
    E -->|"Yes"| F["Display Fire Detected"]
    F --> G["Display Angle"]
    G --> H["Pump, LED and buzzer ON for 200 ms"]
    H --> I["Pump, LED and buzzer OFF"]
    E -->|"No"| J["Display No fire and System Normal"]

    style A fill:#ECE5F5,stroke:#A58DBD,color:#000000
    style B fill:#F3F7FA,stroke:#9CAAB5,color:#000000
    style C fill:#DFF5E7,stroke:#78B38A,color:#000000
    style D fill:#E8F3FF,stroke:#7AA7D8,color:#000000
    style E fill:#FFF2CC,stroke:#D1B85A,color:#000000
    style F fill:#FFE7E7,stroke:#D49A9A,color:#000000
    style G fill:#E8F3FF,stroke:#7AA7D8,color:#000000
    style H fill:#FFE7E7,stroke:#D49A9A,color:#000000
    style I fill:#F3F7FA,stroke:#9CAAB5,color:#000000
    style J fill:#F3F7FA,stroke:#9CAAB5,color:#000000
```

## 7. Expected Results

- On startup, ECU2 initializes the LCD and briefly shows `FIRE ROBOT` on the first line and `SYSTEM READY` on the second line.
- ECU1 moves the servo across the five PWM positions and checks P0.10 at each position.
- If fire is detected, the LCD shows `Fire Detected` on the first line and `Angle:xxx` on the second line.
- The LCD also shows `PS:ON` while the outputs are pulsed.
- The pump output, LED, and buzzer turn on by setting P0.10, P0.12, and P0.13 low for 200 ms, then turn off.
- P0.11 is initialized as an output and is kept off. It is not used by the current ECU2 `main()` control logic.
- ECU1 holds the servo position until the active-low flame sensor goes high.
