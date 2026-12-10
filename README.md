# Real-Time Embedded Systems | Course Projects

A collection of practical projects developed as part of the **Real-Time Embedded Systems** course, focusing on embedded system simulation, communication protocols, Android sensor processing, sensor fusion, and real-time networking.

This repository contains two major projects exploring the interaction between software, hardware abstractions, sensors, and communication systems.

---

## Projects

### 1. Communication Protocol Simulation
**C++20 | CMake | Boost | Embedded Systems**

A software-based simulation of embedded hardware components and communication protocols, using an ESP8266 microcontroller model and VL530X distance sensor.

**Key Features:**
- Implementation of a simplified I2C communication protocol with address-based device identification and ACK handling.
- Implementation of USART serial communication with TX/RX data transmission.
- Design and implementation of an I2C Multiplexer supporting multiple devices with identical I2C addresses.
- Simulation of GPIO pins, electrical connections, communication links, and hardware components.
- Byte-level data processing, buffering, and checksum handling.
- Modular hardware and protocol abstractions using C++ classes and templates.

**Supported Simulation Modes:**
- `--i2c`: Direct communication between ESP8266 and VL530X using I2C.
- `--usart`: Serial communication between ESP8266 and a USB/Hard Disk abstraction.
- `--mux`: Communication with multiple I2C sensors through a multiplexer.

**Architecture Overview:**

```text
              ESP8266
                 |
        +--------+--------+
        |                 |
       I2C              USART
        |                 |
     VL530X            I2C MUX
                          |
                  +-------+-------+
                  |               |
                I2C CH0         I2C CH1
                  |               |
               Sensor 1        Sensor 2
```

---

### 2. Air Mouse – Smartphone-Based Motion Controller
**Kotlin | Android SDK | Jetpack Compose | Python | UDP | PyAutoGUI**

Development of an Android application that transforms a smartphone into a wireless air mouse, allowing users to control a computer cursor through phone orientation and hand gestures.

The system consists of an Android client for sensor acquisition and processing and a Python server for executing mouse operations on a computer.

**Key Features:**

- Real-time acquisition of accelerometer, gyroscope, and magnetometer data.
- Sensor calibration:
  - Gyroscope bias estimation.
  - Six-position accelerometer calibration.
  - Magnetometer offset and scale correction.
- Implementation of a Complementary Filter for sensor fusion and orientation estimation.
- Relative orientation tracking using yaw, pitch, and roll.
- Gesture recognition for:
  - Cursor movement.
  - Left-click detection.
  - Bidirectional scrolling.
- Wireless communication using UDP sockets and JSON-based packets.
- Reliable click and scroll transmission using ACK responses, timestamps, and retransmission.
- Android application interface built with Jetpack Compose.
- Performance instrumentation and trace analysis using Android Perfetto.

**System Architecture:**

```text
       Android Smartphone
                |
        Phone Sensors
                |
       Sensor Calibration
                |
      Complementary Filter
                |
     Orientation Estimation
                |
       Gesture Detection
                |
        JSON / UDP Client
                |
           Wi-Fi
                |
        Python UDP Server
                |
             PyAutoGUI
                |
        Computer Mouse
```

**Communication Protocol:**

| Packet Type | Description |
|---|---|
| `move` | Relative cursor movement |
| `click` | Mouse click |
| `scroll` | Scroll up/down |
| `ACK` | Acknowledgement for click and scroll operations |

**Performance Analysis:**

Android tracing instrumentation was added to monitor sensor processing and network communication. Perfetto traces and SQL-based analysis were used to investigate sensor event timing, CPU scheduling, and application processing overhead.

---

## Technologies & Tools

| Category | Technologies |
|---|---|
| Programming Languages | C++20, Kotlin, Python |
| Embedded Systems | ESP8266, GPIO, I2C, USART |
| Android Development | Android SDK, Jetpack Compose |
| Sensor Processing | Accelerometer, Gyroscope, Magnetometer |
| Sensor Fusion | Complementary Filter |
| Networking | UDP, JSON, Socket Programming |
| Desktop Automation | PyAutoGUI |
| Performance Analysis | Android Perfetto, SQL |
| Build Systems | CMake, Gradle |
| Libraries | Boost, Kotlin Coroutines |

---

## Repository Structure

```text
Cyber-Physical-Systems/
│
├── HW1/
│   ├── include/
│   │   └── CPS4042/
│   │       ├── Globals/
│   │       ├── Hardwares/
│   │       ├── Protocols/
│   │       ├── Sketchs/
│   │       ├── Units/
│   │       ├── Utils/
│   │       └── Wires/
│   │
│   ├── src/
│   │   └── main.cpp
│   │
│   ├── CMakeLists.txt
│   ├── Report.md
│   └── CPS-HW1.pdf
│
├── HW2/
│   ├── client/
│   │   └── app/
│   │       └── src/main/java/
│   │           └── com/example/tst2/
│   │               ├── AirMouseSensorManager.kt
│   │               ├── MainActivity.kt
│   │               └── network/
│   │                   ├── UdpClient.kt
│   │                   ├── MousePacket.kt
│   │                   └── AckPacket.kt
│   │
│   ├── server/
│   │   ├── server.py
│   │   ├── mock_client.py
│   │   └── doc.txt
│   │
│   ├── Report.md
│   └── CPS_CA2.pdf
│
└── README.md
```

---

## Running the Projects

### HW1 – C++ Simulation

**Requirements:**
- C++20 compatible compiler
- CMake 3.19+
- Boost

Build the project:

```bash
cd HW1
cmake -S . -B build
cmake --build build
```

Run a simulation:

```bash
./build/CPS4042 --i2c
./build/CPS4042 --usart
./build/CPS4042 --mux
```

**Note:** The current CMake configuration contains a machine-specific Boost installation path. Update the paths in `CMakeLists.txt` before building on another machine.

### HW2 – Air Mouse

**Requirements:**
- Android Studio
- Android 10 or later (API 29+)
- Python 3
- A smartphone with accelerometer, gyroscope, and magnetometer sensors
- A computer and smartphone connected to the same local network

**1. Start the Python Server**

```bash
cd HW2/server
pip install pyautogui
python server.py
```

**2. Run the Android Application**

- Open `HW2/client` in Android Studio.
- Build and install the application on an Android device.
- Enter the computer's local IP address in the application.
- Complete sensor calibration.
- Start the Air Mouse and control the computer using smartphone movements.

The server listens for UDP packets on port `50000`.

**Network Note:** The server accepts incoming commands on all network interfaces. Run it only on a trusted local network.

---

## Learning Outcomes

These projects provided practical experience with:

- Embedded hardware abstraction and software simulation.
- Communication protocol implementation and state machines.
- Serial communication and multiplexed I2C architectures.
- Android sensor APIs and real-time event processing.
- Sensor calibration, filtering, and sensor fusion.
- Gesture recognition and motion-based control.
- UDP socket programming and reliable message delivery.
- Cross-platform application development.
- Performance profiling and operating-system-level tracing.

---

**Course:** Real-Time Embedded Systems  
**Project Type:** University Coursework / Team Projects
