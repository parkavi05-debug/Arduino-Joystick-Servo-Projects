
# 🛠 Components Used

- Arduino UNO
- Joystick Module
- SG90 Servo Motor
- OLED Display (SSD1306 I2C)
- Breadboard
- Jumper Wires
- USB Cable
- Buzzer (Optional)

---

# 📂 Projects Included

## 1. Joystick Visualizer

### Objective
Display the joystick X-axis, Y-axis, and button state on the OLED while showing joystick movement graphically.

### Features
- Live X-axis monitoring
- Live Y-axis monitoring
- Button (SW) status
- Moving dot visualization
- Coordinate display

<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/e7cd3e6e-e670-449d-a9ca-d3062105adba" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/8df7aa7d-31ad-4d52-a104-cd74fdc0b24d" />

## 2. Servo Angle Controller

### Objective
Control the SG90 servo motor using the joystick X-axis.

### Features
- Servo angle control
- Live joystick value
- OLED angle display
- Smooth servo movement

<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/2fb691e0-a81f-4c51-88d4-081b200cb991" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/b9a3ae83-6e5f-4b7c-9ecf-e0fb0067c3e0" />

## 3. Preset Position Controller

### Objective
Move the servo to predefined angles using the joystick button.

### Features
- Preset positions
- Button-controlled switching
- OLED preset display
- Optional buzzer indication

### Images
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/d0b852b7-0a56-4f3d-8ef5-18c15b11b746" />

<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/30857131-7f6b-447d-bfe0-1a64e989f98c" />

<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/a1c1f557-9b2e-4df0-a0bc-42c97ce4ffe8" />

## 4. Joystick Controlled Pan Mount

### Objective
Create a smooth pan controller using the joystick and servo.

### Features
- Smooth servo movement
- Direction indication
- OLED angle display
- Camera/robot pan simulation
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/1452b6c4-5f34-407e-a88a-734f17244ba5" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/c0fe0307-13c8-476b-8962-2b0ed3b15c3d" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/2d7778e8-4fee-48f3-8519-9f1abc732741" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/7d15dafe-c336-4942-b92a-f3489eb13108" />

## 5. Joystick Navigation Menu

### Objective
Navigate an OLED menu using joystick movement.

### Features
- Interactive menu
- Cursor navigation
- Menu selection
- OLED interface

<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/96f08589-f96b-407d-bf2f-3e8f73035eb1" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/e0698272-e62c-41d9-a747-afce8bfe74f0" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/37776b74-4a78-4ef3-b752-354af2fb1d37" />

## 6. Digital Steering Wheel

### Objective
Simulate a steering wheel using joystick movement.

### Features
- Steering angle calculation
- Servo steering
- Left/Right indication
- OLED steering dashboard

### Images
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/1628930b-872c-4b51-9aad-928ac2c1925b" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/cfb8e678-9fb4-4af3-b6fb-7824a4ce46b1" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/6d4accdb-9cbd-460a-ada6-39d11379313e" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/c8bb0b19-2353-4420-96cc-33a32dc9bf63" />

## 7. Smart Servo Dashboard

### Objective
Create a smart dashboard displaying joystick and servo information.

### Features
- Live joystick monitoring
- Servo angle display
- Direction indication
- Interactive OLED dashboard

## 8. Mini Robotic Arm Controller

### Objective
Simulate robotic arm movement using joystick control.

### Features
- Smooth servo control
- OLED angle display
- Robotic arm simulation


## 9. Joystick Controlled Racing Wheel

### Objective
Create a racing-style steering controller.

### Features
- Steering indicator
- Speed indicator
- Servo steering
- OLED racing dashboard


## 10. Motion-Based Gaming Controller

### Objective
Use joystick movement as a simple gaming controller.

### Features
- Up, Down, Left, Right controls
- Fire button
- OLED action display
- Gaming controller simulation

# 🔌 Circuit Connections

| Component | Arduino UNO Pin |
|-----------|-----------------|
| Joystick VRx | A0 |
| Joystick VRy | A1 |
| Joystick SW | D2 |
| Servo Signal | D9 |
| OLED SDA | A4 |
| OLED SCL | A5 |
| OLED VCC | 5V |
| OLED GND | GND |
| Servo VCC | 5V |
| Servo GND | GND |

---

# ⚙ Working Principle

The joystick contains two potentiometers that provide analog X-axis and Y-axis values ranging from **0 to 1023**. The Arduino continuously reads these values and maps them to servo motor angles between **0° and 180°** using PWM. The OLED display provides real-time visual feedback by showing joystick coordinates, servo angle, menu options, direction indicators, and graphical dashboards depending on the selected project.

---

# 📚 Concepts Covered

- Analog Input
- ADC (Analog to Digital Conversion)
- PWM (Pulse Width Modulation)
- Servo Motor Control
- OLED Display Interface
- Human-Machine Interaction
- Menu Navigation
- Robotic Control
- Embedded Systems Programming

---

# 📁 Repository Structure

```
Day12-Joystick-Servo-Projects/
│
├── Source Code (.ino)
├── Circuit Diagrams
├── OLED Output Images
├── Working Demonstration Video
└── README.md
```

---

# 🚀 Future Improvements

- Dual Servo Robotic Arm
- Bluetooth Control
- ESP32 Compatibility
- Wi-Fi Dashboard
- Mobile App Integration
- Gesture Recognition
- OLED Animations
- IoT Monitoring
- Data Logging

---

# 👨‍💻 Author

**Parkavi**

Arduino | Embedded Systems | IoT | Robotics
