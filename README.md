<h1 align="center">📡 Arduino-Based Ultrasonic RADAR System</h1>

<p align="center">
  <a href="#-overview">Overview</a> •
  <a href="#-features">Features</a> •
  <a href="#-hardware-components">Hardware Components</a> •
  <a href="#-hardware-architecture">Hardware Architecture</a> •
  <a href="#-circuit-connections">Circuit Connections</a> •
  <a href="#-working-principle">Working Principle</a> •
  <a href="#-radar-output">RADAR Output</a> •
  <a href="#-applications">Applications</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/CONTROLLER-Arduino%20UNO-00979D?style=flat&logo=arduino&logoColor=white" alt="Arduino UNO" />
  <img src="https://img.shields.io/badge/SENSOR-HC--SR04-007EC6?style=flat" alt="HC-SR04" />
  <img src="https://img.shields.io/badge/MOTOR-SG90%20Servo-E05D44?style=flat" alt="SG90 Servo" />
  <img src="https://img.shields.io/badge/VISUALIZATION-Processing-3182CE?style=flat" alt="Processing IDE" />
  <img src="https://img.shields.io/badge/COMMUNICATION-Serial-4C9F70?style=flat" alt="Serial Communication" />
</p>

<p align="center">
  A low-cost Arduino-based RADAR system that uses an HC-SR04 ultrasonic sensor mounted on an SG90 servo motor to detect nearby objects. The system scans its surroundings across a specified angular range and visualizes object positions and distances in real time through a graphical interface developed using Processing IDE.
</p>

---

## 🔍 Overview

This project demonstrates a basic RADAR-like object detection system using an Arduino UNO, an HC-SR04 ultrasonic sensor, and an SG90 servo motor.

The ultrasonic sensor measures the distance of nearby objects while the servo motor rotates the sensor to scan different directions. Arduino processes the sensor readings and transmits angle and distance data to a computer through serial communication.

The Processing IDE receives this data and displays it through a graphical RADAR interface.

<p align="center">
  <img src="Images/Complete-Project-Infographic.png" width="95%" alt="Arduino Ultrasonic RADAR Project Overview" />
</p>

## ✨ Features

- Real-time object detection using ultrasonic sensing.
- Distance measurement using the HC-SR04 sensor.
- Automatic scanning using an SG90 servo motor.
- Angular scanning from 15° to 165°.
- Graphical RADAR visualization using Processing IDE.
- Serial communication between Arduino and computer.
- Continuous scanning and object monitoring.
- Low-cost and simple hardware implementation.

## 🔧 Hardware Components

| Sr. No. | Component | Quantity |
|:---:|---|:---:|
| 1 | Arduino UNO | 1 |
| 2 | HC-SR04 Ultrasonic Sensor | 1 |
| 3 | SG90 Servo Motor | 1 |
| 4 | Jumper Wires | As Required |
| 5 | USB Cable | 1 |
| 6 | Laptop / Computer | 1 |

### Hardware Setup

<p align="center">
  <img src="Images/components-1.png" width="65%" alt="Arduino Ultrasonic RADAR Hardware Setup" />
</p>

## ⚙️ Hardware Architecture

The HC-SR04 ultrasonic sensor is mounted on the SG90 servo motor using a control horn. The servo motor rotates the sensor, allowing it to scan different directions and detect nearby objects.

The Arduino UNO acts as the main controller, handling servo positioning, ultrasonic distance measurement, and serial data transmission.

The measured data is transferred to a computer, where Processing IDE generates the graphical RADAR representation.

### System Architecture

```text
       HC-SR04 Ultrasonic Sensor
                  |
                  |
             Arduino UNO
                  |
          +-------+-------+
          |               |
      Servo Motor     Serial Data
          |               |
          |               |
     Sensor Rotation   Computer
                          |
                     Processing IDE
                          |
                          |
                   RADAR Visualization
```

## 🔌 Circuit Connections

### 1. Servo Motor to Arduino UNO

| Servo Wire | Arduino UNO Pin |
|---|---|
| Red | 5V |
| Brown | GND |
| Orange | Digital Pin 12 |

### 2. HC-SR04 Ultrasonic Sensor to Arduino UNO

| HC-SR04 Pin | Arduino UNO Pin |
|---|---|
| VCC | 5V |
| GND | GND |
| TRIG | Digital Pin 10 |
| ECHO | Digital Pin 11 |

### Tinkercad Circuit Simulation

The circuit arrangement can also be represented using Tinkercad to understand the hardware connections and system configuration.

<p align="center">
  <img src="Images/tinkercad-circuit.png" width="85%" alt="Arduino RADAR Tinkercad Circuit" />
</p>

## 💻 Software Requirements

The following software tools are used in this project:

| Software | Purpose |
|---|---|
| Arduino IDE | Writing and uploading Arduino code |
| Processing IDE | Developing the graphical RADAR interface |
| Tinkercad | Circuit representation and simulation |

### Arduino IDE

The Arduino program controls the servo motor, collects distance measurements from the HC-SR04 ultrasonic sensor, and transmits angle and distance values through serial communication.

**Arduino Code:** `Arduino_Code/Arduino_Radar.ino`

### Processing IDE

Processing IDE receives the serial data transmitted by Arduino and converts it into a graphical RADAR representation.

**Processing Code:** `Processing_Code/Radar_Visualization.pde`

**Processing IDE:** [Download Processing](https://processing.org/download)

### Serial Communication

Arduino transmits the sensor readings in the following format:

```text
Angle,Distance.
```

Example:

```text
90,25.
```

Where:

- **Angle:** Current servo motor position in degrees.
- **Distance:** Measured object distance in centimeters.

**Important:** Configure the correct COM port in the Processing program according to your Arduino connection. Maintain the same baud rate (9600) in both Arduino and Processing programs.

## 🔄 Working Principle

The project operates through the following sequence:

1. Arduino UNO initializes the ultrasonic sensor and servo motor.
2. The SG90 servo motor rotates the HC-SR04 sensor from 15° to 165°.
3. The ultrasonic sensor transmits ultrasonic waves towards nearby objects.
4. When the waves hit an object, they are reflected back to the sensor.
5. The HC-SR04 calculates the echo time, which Arduino uses to determine the distance.
6. Arduino transmits the current angle and measured distance to the computer through serial communication.
7. Processing IDE receives the data and updates the graphical RADAR interface.
8. The scanning line and object indicators are displayed according to the received measurements.
9. The servo motor returns from 165° to 15°, and the scanning process repeats continuously.

### Distance Calculation

The distance is calculated using the ultrasonic wave travel time.

**Formula:**

```text
Distance = (Time × Speed of Sound) / 2
```

Where:

- Time = Echo pulse duration.
- Speed of Sound = 0.034 cm/µs.
- Division by 2 accounts for the forward and return journey of the sound wave.

### Ultrasonic RADAR Principle

The ultrasonic sensor emits sound waves and receives the reflected waves from nearby objects. Arduino calculates the distance using the echo time and associates the measurement with the current servo angle.

<p align="center">
  <img src="Images/radar-principle.png" width="85%" alt="Ultrasonic RADAR Working Principle" />
</p>

## 📡 RADAR Output

The Processing-based graphical interface displays the scanning movement and detected objects in real time.

- **Green scanning line:** Represents the current scanning direction.
- **Red indicators:** Represent detected objects.
- **Distance markings:** Represent the approximate distance of detected objects.
- **Angular markings:** Indicate the scanning position.

### Live RADAR Visualization

<p align="center">
  <img src="Images/radar-output.gif" width="85%" alt="Arduino Ultrasonic RADAR Live Output" />
</p>

## 🛠️ Project Setup

Follow these steps to run the project:

### Step 1: Hardware Setup

- Connect the HC-SR04 ultrasonic sensor to Arduino UNO.
- Connect the SG90 servo motor to Arduino UNO.
- Mount the ultrasonic sensor on the servo motor.

### Step 2: Arduino Programming

- Open Arduino IDE.
- Include the Servo library.
- Upload the Arduino program to the UNO board.
- Select the correct board and COM port.

### Step 3: Processing Setup

- Install Processing IDE.
- Open the Processing program.
- Update the COM port according to your Arduino connection.
- Set the baud rate to 9600.

### Step 4: Run the Project

- Upload the Arduino code.
- Run the Processing program.
- Observe the live RADAR visualization on the computer screen.

**Note:** Close the Arduino Serial Monitor before running Processing, as both applications cannot normally access the same serial port simultaneously.

## 🚀 Applications

- Basic obstacle detection systems.
- Robotics and navigation demonstrations.
- Distance measurement systems.
- Object detection experiments.
- Embedded systems learning and experimentation.
- Ultrasonic sensing applications.

## 🧰 Technologies Used

- Arduino UNO
- HC-SR04 Ultrasonic Sensor
- SG90 Servo Motor
- Arduino Programming (C/C++)
- Processing IDE
- Serial Communication
- Tinkercad

## 📌 Limitations

- The system detects objects only within the ultrasonic sensor's effective range.
- Detection accuracy depends on the object's surface, shape, and orientation.
- The scanning range is limited to the servo motor's configured angular range.
- The system is a basic ultrasonic RADAR-like demonstration and does not use actual radio-wave RADAR technology.

## 🏁 Conclusion

This project demonstrates the integration of an ultrasonic sensor, servo motor, and Arduino UNO to develop a basic RADAR-like object detection system.

By combining embedded programming with Processing-based visualization, the system provides a real-time graphical representation of detected objects and their distances.

It also provides practical experience in sensor interfacing, motor control, serial communication, and graphical data visualization.

---

<p align="center">
  <b>Built using Arduino UNO, HC-SR04 & Processing IDE</b>
  <br>
  Exploring Embedded Systems through Practical Implementation.
</p>