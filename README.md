# Self-balanced Car

This project is a self-balancing car built with **ESP32** and **MPU6050**. The repository is organized into clear sections covering the software environment, hardware specifications, project structure, and control algorithm for easy setup and reproduction.

---

## 💻 1. Software Environment

### Development Tools
* **IDE:** Visual Studio Code (VS Code)
* **Framework:** PlatformIO IDE (Arduino Framework)
* **Target Board:** `esp32doit-devkit-v1`

### Dependencies
* `Wire.h` (I2C communication, built-in)
* `MPU6050_light` (angle calculation and offset calibration)

### Setup & Flashing Instructions
1. **Clone the repository**
   
       git clone [https://github.com/chujunwangwork-lab/Self-balanced-Car.git](https://github.com/chujunwangwork-lab/Self-balanced-Car.git)

2. **Open the project**
   Open the cloned folder in VS Code and ensure the **PlatformIO IDE** extension is installed.
3. **Build & Upload**
   * Click the **✓ (Build)** button in the bottom status bar to compile the code (PlatformIO will automatically install dependencies defined in `platformio.ini`).
   * Connect the ESP32 via USB and click **→ (Upload)** to flash the firmware.
4. **Serial Monitor**
   * Open the Serial Monitor with a baud rate of **`115200`**.
   * Keep the car still on startup until you see `Calculating offsets, do not move MPU6050...` followed by `Done!`. Real-time X / Y / Z angles will then be printed.

---

## 🔧 2. Hardware

### Bill of Materials (BOM)
| Component | Specification / Model | Qty | Notes |
| :--- | :--- | :---: | :--- |
| Microcontroller | ESP32 DevKit V1 (30-pin) | 1 | Main controller |
| IMU Sensor | MPU6050 (GY-521) | 1 | Tilt angle & gyroscope |
| Motor Driver | *(e.g., L298N / TB6612FNG)* | 1 | DC motor control |
| Motors & Wheels | *(e.g., Geared DC motors with encoders)* | 2 | |
| Power Supply | *(e.g., 2S / 3S LiPo Battery)* | 1 | |

### Wiring
#### MPU6050 ↔ ESP32 (Default I2C Pins)
| MPU6050 | ESP32 | Description |
| :--- | :--- | :--- |
| VCC | 3.3V | Power |
| GND | GND | Ground |
| SDA | GPIO 21 | I2C Data |
| SCL | GPIO 22 | I2C Clock |

*(Add motor driver and encoder wiring tables here as you assemble the hardware)*

### Schematics & 3D Models
* Circuit Schematics: `hardware/schematic/`
* 3D Printed Parts: `hardware/3d_models/`

---

## 📁 3. Project Structure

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

---

## ⚙️ 4. Control Algorithm & Tuning *(To be updated)*
* **Sensor Fusion:** *(e.g., Complementary filter / Kalman filter via `MPU6050_light`)*
* **PID Parameters:**
  * `Kp`: *(TBD)*
  * `Ki`: *(TBD)*
  * `Kd`: *(TBD)*
* **Demo:** *(Link to test video or GIF here)*

---

## 📌 5. Roadmap (TODO)
- [x] Set up ESP32 + PlatformIO development environment
- [x] Implement MPU6050 I2C connection and angle reading
- [ ] Add motor driver and PWM control
- [ ] Implement PID self-balancing algorithm
- [ ] Tune PID parameters and add test demo


