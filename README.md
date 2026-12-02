
# GameGrid

GameGrid is an accessibility-focused gaming system designed to make interactive games more approachable for individuals with cerebral palsy and other motor impairments. Developed as a first-year engineering team project at the University of Colorado Boulder, it combines a Raspberry Pi 4, a custom nine-button controller, and a graphical game interface with haptic feedback.

The physical controller uses a 3 × 3 button layout that corresponds directly to the on-screen game grid, providing an alternative to conventional gaming controllers.

## Features

- Full-screen graphical game menu built with Java Swing.
- Nine-button physical controller with a matching on-screen layout.
- Touchscreen and mouse input as alternatives to physical buttons.
- USB serial communication between the Raspberry Pi Pico W and Raspberry Pi 4.
- Haptic feedback on button presses using a DRV2605L motor driver.
- Modular game architecture that allows additional games to be integrated through a common interface.
- Automatic serial reconnection and filtering of malformed input.

## Games

| Game | Description |
| --- | --- |
| Tic-Tac-Toe | Local two-player game with turn tracking, occupied-square validation, win detection, and draw detection. |
| Simon Says | Memory game in which players repeat randomly generated sequences of illuminated grid positions with increasing difficulty. |

Both games return to the main menu after displaying their results.

## System Architecture

```mermaid
flowchart LR
    B[3 × 3 Button Grid] --> P[Raspberry Pi Pico W]
    P -->|I2C| H[DRV2605L Haptic Driver]
    H --> M[Vibration Motor]
    P -->|USB Serial| R[PicoReader]
    subgraph Pi4[Raspberry Pi 4]
        R --> A[Java Application]
        A --> G[Game Screens]
        T[Touchscreen Input] --> A
    end
    G --> D[Display]
```

The Pico W reads nine active-low GPIO inputs and transmits comma-separated button states over USB serial every 100 ms (10 Hz). A dedicated Java background thread reads these messages, validates their format, and transposes the grid to match the display orientation.

The application checks for new button presses rather than repeatedly triggering held buttons. Physical controller input and queued touchscreen events are routed to the active game screen. The application loop runs approximately 50 times per second, handling input, screen transitions, and timed game updates.

The Pico firmware independently provides haptic feedback on button presses and supports incoming serial commands for vibration presets, custom durations, intensities, and waveform sequences. The current Java application reads controller input but does not send these haptic commands.

## Technologies

| Component | Technology |
| --- | --- |
| Application | Java, Swing, AWT |
| Embedded firmware | MicroPython |
| Main computer | Raspberry Pi 4 |
| Microcontroller | Raspberry Pi Pico W |
| Communication | USB serial, I2C |
| Haptic feedback | DRV2605L and vibration motor |

## Repository Structure

```text
GameGrid/
├── main.java                 # Application entry point and game registration
├── App.java                  # Application loop, navigation, and input routing
├── Screen.java               # Common interface for game screens
├── MenuScreen.java           # Game selection menu
├── PicoReader.java           # Serial communication and input parsing
├── TicTacToeScreen.java      # Tic-Tac-Toe user interface
├── SimonScreen.java          # Simon memory game and state management
├── tik.java                  # Tic-Tac-Toe game logic
├── button.java               # Tic-Tac-Toe button representation
├── PlaceholderScreen.java    # Placeholder screen implementation
├── PicoController/
│   └── main.py               # Controller firmware and haptic driver
├── ExampleCode/              # Example implementations
├── OtherCode/                # Earlier implementations and supporting code
└── lib/                      # Bundled serial communication library
```

## Setup and Usage

### Requirements

- Raspberry Pi 4 running Linux with a graphical desktop environment.
- Java Development Kit (JDK).
- Raspberry Pi Pico W running MicroPython.
- Nine push buttons, USB data cable, and display.
- DRV2605L haptic driver and compatible vibration motor for haptic feedback.

### 1. Configure the controller

Connect the buttons between GPIO pins GP0–GP8 and ground. The firmware enables internal pull-up resistors.

For haptic feedback, connect the DRV2605L using I2C0 with SDA on GP16 and SCL on GP17. The firmware defaults to an ERM motor; adjust `MOTOR_TYPE` if using an LRA actuator.

Copy `PicoController/main.py` onto the Pico W as `main.py`, then connect the Pico to the Raspberry Pi 4 using USB.

### 2. Compile and launch the application

From the repository root on the Raspberry Pi 4:

```bash
javac *.java
java main
```

The application opens in full-screen mode. The active Java implementation uses standard Java file I/O and Linux `stty` for serial communication, so the bundled jSerialComm JAR is not required for this launch path.

The default serial device is `/dev/ttyACM0`, configured at 115200 baud. If the Pico appears under a different device path, update the default in `PicoReader.java` and ensure the current user has permission to access the device.

### 3. Controls

| Input | Action |
| --- | --- |
| Buttons 1–9 | Select a game or interact with its grid |
| Touchscreen / mouse | Select games and interact with on-screen controls |
| On-screen Menu control | Return to the main menu |
| Hold buttons 7 and 8 for 2 seconds | Exit the application |
| Hold buttons 6 and 9 for 2 seconds on the menu | Request Raspberry Pi shutdown |
| Escape | Exit full-screen application |

Shutdown requires appropriate non-interactive sudo permissions. The Java reader also supports an optional tenth back button, although the supplied Pico firmware reports only nine buttons.

## Software Design

Each game implements the `Screen` interface, which defines a consistent lifecycle for rendering, initialization, input handling, and periodic updates. This separates game-specific logic from application-level navigation and controller communication.

To add a new game, implement `Screen` and register an instance using `app.addGame(...)` in `main.java`.

## My Contributions

As the software lead, I focused on the application backend, software architecture, and communication between the Raspberry Pi 4 and Pico controller. My work centered on integrating physical controller input with the graphical application and developing the infrastructure that allows multiple games to operate within a shared interface.

## Future Improvements

- Add more accessible games and configurable difficulty levels.
- Introduce adjustable visual and input settings for different accessibility needs.
- Integrate game-specific haptic feedback commands into the Java application.
- Expand automated testing and user-centered accessibility evaluation.

## Project Context

GameGrid was developed as part of ECEN 1400 at the University of Colorado Boulder. The project brings together embedded programming, graphical application development, hardware–software integration, and accessibility-focused engineering.
