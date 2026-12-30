# Self-balanced-Car

This project is a self-balancing car built with **ESP32** and **MPU6050**. The repository is organized into two main sections: **Software Environment** and **Hardware** for easy setup and reproduction.

---

## 💻 1. Software Environment

### Development Tools
* **IDE:** Visual Studio Code (VS Code)[span_1](start_span)[span_1](end_span)
* **Framework:** PlatformIO IDE (Arduino Framework)[span_2](start_span)[span_2](end_span)
* **Target Board:** `esp32doit-devkit-v1`[span_3](start_span)[span_3](end_span)

### Dependencies
* `Wire.h` (I2C communication, built-in)[span_4](start_span)[span_4](end_span)
* `MPU6050_light` (angle calculation and offset calibration)[span_5](start_span)[span_5](end_span)

### Setup & Flashing Instructions
1. **Clone the repository**
   ```bash
   git clone [https://github.com/chujunwangwork-lab/Self-balanced-Car.git](https://github.com/chujunwangwork-lab/Self-balanced-Car.git)
   ```[span_6](start_span)[span_6](end_span)
2. **Open the project**
   Open the cloned folder in VS Code and make sure the **PlatformIO IDE** extension is installed.[span_7](start_span)[span_7](end_span)
3. **Build & Upload**
   * Click the **✓ (Build)** button in the bottom status bar to compile the code (PlatformIO will automatically install dependencies defined in `platformio.ini`).
   * Connect the ESP32 via USB and click **→ (Upload)** to flash the firmware.
4. **Serial Monitor**
   * Open the Serial Monitor with a baud rate of **`115200`**.[span_8](start_span)[span_8](end_span)
   * Keep the car still on startup until you see `Calculating offsets, do not move MPU6050...` followed by `Done!`. Real-time X / Y / Z angles will then be printed.[span_9](start_span)[span_9](end_span)

---

## 🔧 2. Hardware

### Bill of Materials (BOM)
| Component | Specification / Model | Qty | Notes |
| :--- | :--- | :---: | :--- |
| Microcontroller | ESP32 DevKit V1 (30-pin) | 1 | Main controller[span_10](start_span)[span_10](end_span) |
| IMU Sensor | MPU6050 (GY-521) | 1 | Tilt angle & gyroscope[span_11](start_span)[span_11](end_span) |
| Motor Driver | *(e.g., L298N / TB6612FNG)* | 1 | DC motor control |
| Motors & Wheels | *(e.g., Geared DC motors with encoders)* | 2 | |
| Power Supply | *(e.g., 2S / 3S LiPo Battery)* | 1 | |

### Wiring
#### MPU6050 ↔ ESP32 (Default I2C Pins)[span_12](start_span)[span_12](end_span)
| MPU6050 | ESP32 | Description |
| :--- | :--- | :--- |
| VCC | 3.3V | Power |
| GND | GND | Ground |
| SDA | GPIO 21 | I2C Data[span_13](start_span)[span_13](end_span) |
| SCL | GPIO 22 | I2C Clock |

*(You can add motor driver and encoder wiring tables here later, and place schematics in `hardware/schematic/`)*

### Schematics & 3D Models
* Circuit Schematics: `hardware/schematic/`
* 3D Printed Parts: `hardware/3d_models/`

---

## 📁 Project Structure

```text
Self-balanced-Car/
├── include/               # Header files (.h)
├── lib/                   # Custom libraries
├── src/
│   └── main.cpp           # Main firmware (MPU6050 reading)
├── test/                  # Unit tests
├── hardware/              # Hardware files
│   ├── schematic/         # Wiring diagrams & schematics
│   ├── 3d_models/         # Chassis 3D models (STL / STEP)
│   └── images/            # Photos & demo links
├── .gitignore             # Git ignore rules
├── platformio.ini         # PlatformIO configuration
└── README.md              # Project documentation
