<div align="center">

# 🤖 Arduino-PaulMchworter

**Complete Arduino, C++, Sensor, and Embedded Learning Projects**

![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![PlatformIO](https://img.shields.io/badge/PlatformIO-F5822A?style=for-the-badge&logo=platformio&logoColor=white)
![Tutorial](https://img.shields.io/badge/Learning-Embedded%20Systems-orange?style=for-the-badge)
![License](https://img.shields.io/badge/License-Not%20specified-lightgrey?style=for-the-badge)

A practical collection of Arduino C++ examples covering fundamentals, sensors, actuators, motors, LEDs, displays, communication, and embedded programming concepts.

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Why This Repository Exists](#-why-this-repository-exists)
- [Learning Content](#-learning-content)
- [Repository Structure](#-repository-structure)
- [Technologies Used](#-technologies-used)
- [Required Hardware](#-required-hardware)
- [Software Requirements](#-software-requirements)
- [Getting Started](#-getting-started)
- [Using Arduino IDE](#-using-arduino-ide)
- [Using PlatformIO](#-using-platformio)
- [Running an Example](#-running-an-example)
- [Typical Project Workflow](#-typical-project-workflow)
- [Understanding Arduino C++](#-understanding-arduino-c)
- [Breadboard and Wiring Safety](#-breadboard-and-wiring-safety)
- [Troubleshooting](#-troubleshooting)
- [Learning Roadmap](#-learning-roadmap)
- [Repository Conventions](#-repository-conventions)
- [Contributing](#-contributing)
- [Credits](#-credits)
- [License](#-license)

---

## 🚀 Overview

**Arduino-PaulMchworter** is a collection of Arduino C++ sketches and embedded-system experiments based on Paul McWhorter's Arduino tutorial series.

The repository is designed for learners who want to move beyond theory and understand how electronics and software work together.

Each example demonstrates a practical idea such as:

- Configuring Arduino pins
- Controlling LEDs
- Reading push buttons
- Measuring sensor values
- Driving motors
- Using pulse-width modulation
- Controlling displays
- Reading analog voltages
- Communicating with external hardware
- Understanding timing
- Building complete small projects

The repository is most suitable for:

- Arduino beginners
- C++ learners
- Mechatronics students
- Robotics students
- Electronics hobbyists
- Embedded-software learners
- Makers
- STEM educators

---

## 💡 Why This Repository Exists

Arduino programming is easier to understand through complete, working examples. This repository provides a practical code reference for Arduino concepts such as:

```text
Digital Input
Digital Output
Analog Input
PWM Output
Sensors
Actuators
Serial Communication
Timers
Functions
State Machines
```

Instead of only reading tutorials, users can upload the code to hardware and observe the behavior directly.

---

## 🧩 Learning Content

The repository may include examples for the following topics:

### Arduino Fundamentals
- `setup()` and `loop()`
- Digital output
- Digital input
- Internal pull-up resistors
- Serial printing
- Boolean variables
- Functions
- Time delays
- Debouncing
- State machines

### Electronic Components
- LEDs
- Resistors
- Push buttons
- Potentiometers
- Photoresistors
- Ultrasonic sensors
- Temperature sensors
- Servo motors
- DC motors
- Motor controllers
- OLED displays
- LCD displays
- Buzzers
- Relays
- Keypads
- RGB LEDs

### Intermediate Concepts
- Pulse-width modulation
- Analog-to-digital conversion
- Interrupts
- Variables and scopes
- Arrays
- Structures
- Classes
- Memory-efficient programming
- Sensor calibration
- Communication protocols
- Modular C++ code

---

## 📁 Repository Structure

The repository structure may vary depending on the source tutorial and project. A typical Arduino project is organized as:

```text
Arduino-PaulMchworter/
│
├── README.md
│
├── ExampleName/
│   ├── ExampleName.ino
│   └── assets/
│
├── Sensors/
│   ├── SensorProject/
│   └── README.md
│
├── Motors/
│   ├── MotorProject/
│   └── README.md
│
└── Displays/
    ├── DisplayProject/
    └── README.md
```

Open the project folder and read comments in the `.ino` file before uploading it.

---

## 🛠️ Technologies Used

| Technology | Purpose |
| :--- | :--- |
| **C++** | Arduino application logic |
| **Arduino** | Embedded board framework |
| **Arduino IDE** | Writing and uploading sketches |
| **PlatformIO** | Optional advanced development workflow |
| **Serial Monitor** | Viewing runtime values |
| **Sensors** | Reading physical signals |
| **Actuators** | Controlling motors, LEDs, and relays |
| **Breadboards** | Prototyping circuits |
| **Jumper wires** | Connecting components |

---

## 🔌 Required Hardware

Hardware requirements differ between examples. Common components include:

- Arduino Uno or compatible board
- USB cable
- Breadboard
- Jumper wires
- LEDs
- Resistors
- Push buttons
- Potentiometers
- Multimeter
- Servo motors
- DC motors
- Motor drivers
- Sensors
- OLED or LCD displays
- Buzzer
- External power supply

### General Microcontroller Boards

The examples may work with:

- Arduino Uno
- Arduino Nano
- Arduino Mega
- ESP32
- Other Arduino-compatible boards

> **Note:** Some examples require changes to pin numbers or libraries for boards other than the original target board.

---

## 💻 Software Requirements

### Arduino IDE
Required for the simplest workflow:
- Arduino IDE 2.x or newer
- The board package for the connected Arduino
- Any external libraries used by an example
- A USB driver for the selected board

Download Arduino IDE:
```text
[https://www.arduino.cc/en/software](https://www.arduino.cc/en/software)
```

### PlatformIO
Optional for VS Code users:
- Visual Studio Code
- PlatformIO extension
- Board definition
- Project dependencies

---

## ⚡ Getting Started

### 1. Install Arduino IDE
Download and install Arduino IDE from the official Arduino website.

### 2. Connect the Arduino
1. Connect the board to the computer using USB.
2. Open Arduino IDE.
3. Select the board from **Tools → Board**.
4. Select the correct COM port from **Tools → Port**.

### 3. Clone the Repository

```bash
git clone [https://github.com/M7md-salah/Arduino-PaulMchworter.git](https://github.com/M7md-salah/Arduino-PaulMchworter.git)
cd Arduino-PaulMchworter
```

### 4. Open an Example
Open a `.ino` file using Arduino IDE or VS Code.

### 5. Check the Wiring
Compare the circuit with the tutorial or comments before powering it.

### 6. Upload
Click **Upload** in Arduino IDE or use PlatformIO's upload command.

### 7. Observe the Result
Open the **Serial Monitor** or inspect the physical output.

---

## 🧰 Using Arduino IDE

### Open a sketch
```text
File > Open
```
Select the `.ino` file inside an example folder.

### Select the board
```text
Tools > Board
```
Select the same board that is used in the tutorial.

### Select the port
```text
Tools > Port
```
The correct port generally:
- Contains `/dev/ttyACM` or `/dev/ttyUSB` on Linux
- Contains `COM` on Windows
- Contains `/dev/cu.usbmodem` on macOS

### Verify the code
Click **Verify** or press:
```text
Ctrl + R
```

### Upload the code
Click **Upload** or press:
```text
Ctrl + U
```

### Open Serial Monitor
```text
Tools > Serial Monitor
```
Set the baud rate to the value in the sketch, usually:

```cpp
Serial.begin(9600);
```

or:

```cpp
Serial.begin(115200);
```

---

## 🔧 Using PlatformIO

For VS Code users, PlatformIO provides a structured development workflow.

### 1. Install PlatformIO
Install the **PlatformIO IDE** extension for Visual Studio Code.

### 2. Create a project
```text
PlatformIO > New Project
```
Select:
- A board
- A framework
- A project location

### 3. Add the source
Place Arduino `.ino` or `.cpp` code in:
```text
src/
```

### 4. Configure dependencies
Add libraries to `platformio.ini`:
```ini
lib_deps =
```

### 5. Build
```bash
pio run
```

### 6. Upload
```bash
pio run --target upload
```

### 7. Open serial output
```bash
pio device monitor
```

---

## ▶️ Running an Example

The general sequence is:

```text
1. Choose an example
2. Read the source comments
3. Connect the required components
4. Check pin definitions
5. Install required libraries
6. Select the Arduino board
7. Select the serial port
8. Verify the sketch
9. Upload the sketch
10. Open Serial Monitor if required
11. Observe or measure the output
```

### Example Arduino Structure

```cpp
void setup() {
    Serial.begin(9600);
}

void loop() {
    Serial.println("Arduino is running");
    delay(1000);
}
```

**Explanation:**
- `setup()` runs once after reset
- `loop()` runs continuously
- `Serial.begin()` initializes serial communication
- `Serial.println()` sends text to the Serial Monitor
- `delay()` pauses execution temporarily

---

## 🔄 Typical Project Workflow

```text
Idea
  ↓
Identify required sensors or actuators
  ↓
Create a circuit diagram
  ↓
Test components separately
  ↓
Write Arduino C++ code
  ↓
Verify the sketch
  ↓
Upload to the board
  ↓
Observe and measure behavior
  ↓
Debug or adjust
  ↓
Combine functions into a complete project
```

---

## 🧠 Understanding Arduino C++

Arduino C++ sketches commonly use:

### Variables
```cpp
int sensorValue = 0;
float voltage = 0.0;
bool buttonPressed = false;
```

### Pin Configuration
```cpp
pinMode(LED_BUILTIN, OUTPUT);
pinMode(2, INPUT_PULLUP);
```

### Digital Output
```cpp
digitalWrite(LED_BUILTIN, HIGH);
digitalWrite(LED_BUILTIN, LOW);
```

### Digital Input
```cpp
int value = digitalRead(2);
```

### Analog Input
```cpp
int value = analogRead(A0);
```

### PWM Output
```cpp
analogWrite(9, 128);
```

### Serial Output
```cpp
Serial.println("Hello Arduino");
```

### Time
```cpp
delay(1000);
```

For smooth and responsive applications, prefer timing with `millis()` instead of long blocking delays:

```cpp
unsigned long previousMillis = 0;

void loop() {
    unsigned long currentMillis = millis();

    if (currentMillis - previousMillis >= 1000) {
        previousMillis = currentMillis;
        Serial.println("One second passed");
    }
}
```

---

## ⚡ Breadboard and Wiring Safety

Before applying power:
- Double-check positive and ground connections
- Check component polarity
- Verify LED current-limiting resistors
- Check that input voltages do not exceed board limits
- Disconnect power before changing wires
- Avoid short circuits
- Separate high-current and logic wiring
- Use a common ground
- Protect motors with suitable driver modules
- Never power a motor directly from an Arduino pin
- Use an external supply for high-current loads

### LED Example
```text
Digital pin → Resistor → LED → GND
```
A resistor prevents excessive LED current.

### Motor Example
```text
Arduino
  ↓ logic signals
Motor Driver
  ↓ power
DC Motor
```
Always verify motor-driver polarity and supply voltage.

---

## 🛠️ Troubleshooting

### Board not detected
Check:
- USB cable quality
- USB data support
- Board selection
- Serial port selection
- USB driver
- Operating system permissions

### Sketch cannot compile
Check:
- Missing libraries
- Incorrect board type
- Unsupported syntax
- Pin or library conflicts
- Files outside the sketch folder
- Case-sensitive filenames

Install missing libraries using:
```text
Sketch > Include Library > Manage Libraries
```

### Sketch uploads but does nothing
Check:
- Wiring
- Power supply
- Ground connection
- Component polarity
- Pin numbers
- Sensor voltage
- Serial baud rate
- The correct selected board

### Serial Monitor shows unreadable text
Set the same baud rate in both the sketch and the Serial Monitor. For example:

```cpp
Serial.begin(115200);
```

and:

```text
115200 baud
```

### Sensor value remains constant
Check:
- Sensor power
- Sensor ground
- Analog or digital pin
- Wiring
- Sensor calibration
- Sensor range
- Library initialization

### Motor does not operate
Check:
- Motor supply voltage
- Common ground
- Motor-driver enable pin
- PWM output
- Wiring sequence
- Stall current
- Logic voltage compatibility
- Reverse polarity

---

## 🗺️ Learning Roadmap

### Beginner
- Blink an LED
- Read a push button
- Use `digitalRead()`
- Use `digitalWrite()`
- Read a potentiometer
- Control an LED with PWM
- Use `Serial.print()`
- Control a buzzer
- Detect and debounce buttons

### Intermediate
- Use sensors
- Calibrate analog readings
- Control servo motors
- Control DC motors
- Build menu interfaces
- Use OLED or LCD displays
- Use `millis()` for timing
- Implement finite-state machines
- Read sensor data through serial

### Advanced
- Create reusable C++ classes
- Communicate using I2C
- Communicate using SPI
- Communicate using UART
- Implement interrupts
- Use a real-time state machine
- Save settings to EEPROM
- Build a complete robot
- Add wireless communication
- Combine sensors and actuators

---

## 📐 Repository Conventions

When extending the repository:
- Use descriptive folder names
- Separate each project
- Comment hardware connections
- Document required libraries
- State the intended Arduino board
- Add schematics or diagrams
- Add component lists
- Avoid hardcoding unexplained numbers
- Use meaningful variable names
- Explain units
- Provide serial baud rates
- Separate configuration from logic
- Add a README for larger projects

Example constants:

```cpp
const int LED_PIN = 13;
const int BUTTON_PIN = 2;
const int BAUD_RATE = 9600;
```

---

## 🤝 Contributing

Contributions are welcome.

Before submitting:
1. Test the code on compatible hardware.
2. State the board and Arduino IDE version.
3. List required libraries.
4. Document pin connections.
5. Add circuit information.
6. Explain expected serial output.
7. Remove hardcoded personal information.
8. Keep examples beginner-friendly.

### Suggested Workflow

```bash
git checkout -b add-sensor-example
git add .
git commit -m "Add ultrasonic sensor example"
git push origin add-sensor-example
```

Then open a pull request.

---

## 🙏 Credits

This repository is based on or organized around lessons from **Paul McWhorter**.

His Arduino tutorial series provides practical explanations of:
- Arduino fundamentals
- C++ programming
- Sensors
- Motors
- Displays
- Embedded electronics
- Robotic applications

Original tutorial credit belongs to the tutorial author and the Arduino platform.

---

## 📜 License

No license file is currently included in this repository. A license should be added before the project is used commercially or redistributed.

Recommended considerations:
- Tutorial-derived code permissions
- Third-party library licenses
- Circuit and schematic permissions
- Original contributor ownership
- Educational and commercial usage

---

<div align="center">

### ⚡ Built for Learning

**Measure. Understand. Connect. Experiment. Improve.**  
Turn electronics and C++ into working systems.

</div>
