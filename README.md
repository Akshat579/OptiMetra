
<div align="center">

# OptiMetra

### Laser-Assisted Digital Distance Measurement Device

Designed & Developed by Akshat Srivastava

An ESP32-powered, custom 3D-printed distance measurement device integrating ultrasonic sensing, dual laser pointing, device localization, and emergency illumination.

</div>

---

<div align="center">

<img src="images/OptiMetra.jpeg" alt="OptiMetra Device" width="75%">

### OptiMetra — The Device

*A custom-designed and 3D-printed multifunctional distance measurement device.*

</div>

---

## Overview

OptiMetra is a compact, multifunctional distance measurement device developed by Akshat Srivastava. The project combines ultrasonic distance sensing, an ESP32 microcontroller, dual laser-assisted visual pointing, and practical utility features within a custom-designed 3D-printed enclosure.

Designed with portability, functionality, and usability in mind, OptiMetra integrates distance measurement with additional features such as an audible Find My Device function, emergency illumination, and manual control.

The device brings together embedded electronics, mechanical design, and practical product engineering into a single handheld system.

## Features

- **Ultrasonic Distance Measurement** — Measures the distance to objects using an ultrasonic sensor.
- **Dual Laser Pointing** — Two laser diodes provide visual pointing assistance toward the target.
- **Find My Device** — Integrated buzzer functionality helps locate the device when misplaced.
- **Emergency Illumination** — An onboard light provides additional utility in low-light conditions.
- **Manual Control** — A physical switch enables convenient device control.
- **ESP32-Based Control** — Microcontroller-based integration of the device's electronic functionalities.
- **Custom 3D-Printed Enclosure** — Purpose-designed housing for compact and organized component integration.
- **Rechargeable Power System** — Lithium-ion battery with TP4056-based charging arrangement.

---

## Hardware Architecture

| Component | Function |
|---|---|
| ESP32 | Main microcontroller |
| Ultrasonic Sensor | Distance measurement |
| 2 × Laser Diodes | Visual pointing assistance |
| Buzzer | Find My Device functionality |
| Physical Switch | Manual control |
| Emergency Light | Auxiliary illumination |
| Lithium-Ion Battery | Portable power source |
| TP4056 Module | Battery charging |
| 3D-Printed Enclosure | Mechanical housing |

---

## Functional Modules

### 1. Ultrasonic Distance Measurement

OptiMetra utilizes an ultrasonic sensor to measure the distance between the device and a target object.

The ESP32 processes the sensor readings and manages the measurement functionality.

### 2. Dual Laser-Assisted Pointing

Two laser diodes are integrated into the device to provide a visible reference for pointing toward the intended measurement target.

The laser diodes assist with visual alignment, while the ultrasonic sensor performs the actual distance measurement.

### 3. Find My Device

An onboard buzzer provides an audible device-location feature, helping the user identify the device when it is misplaced.

### 4. Emergency Illumination

An integrated emergency light adds a practical illumination feature, extending the functionality of the device beyond distance measurement.

### 5. Rechargeable Power System

The device incorporates a lithium-ion battery and TP4056 charging module to support rechargeable portable operation.

### 6. Custom Mechanical Design

The entire device enclosure was designed specifically for OptiMetra and fabricated using 3D printing.

The custom housing integrates the electronics, sensor, laser diodes, controls, buzzer, illumination, and power system into a unified physical design.

---

## 3D Design & Fabrication

OptiMetra features a custom-designed 3D-printed enclosure developed around its electronic components and functional requirements.

The mechanical design was created to accommodate the hardware while maintaining a compact and integrated device form.

The design files and fabrication assets will be available in the repository.

Explore the [`3d-design`](3d-design/) directory for the enclosure and related design files.

---

## Firmware

The firmware is developed for the ESP32 platform and integrates the device's measurement and auxiliary functionalities.

The source code and implementation details will be available in the [`firmware`](firmware/) directory.

---

## Media & Recognition

<div align="center">

### Featured in Amar Ujala

<img src="images/News.jpg" alt="OptiMetra Newspaper Article in Amar Ujala" width="80%">

*OptiMetra featured in Amar Ujala on 6 March 2026.*

</div>

OptiMetra received newspaper coverage in Amar Ujala on 6 March 2026, highlighting the project and its development.

---

## Project Specifications

| Attribute | Details |
|---|---|
| Project Name | OptiMetra |
| Creator | Akshat Srivastava |
| Domain | Embedded Systems & Product Design |
| Microcontroller | ESP32 |
| Measurement Technology | Ultrasonic Sensing |
| Visual Pointing | Dual Laser Diodes |
| Device Localization | Buzzer |
| Additional Functionality | Emergency Illumination |
| Mechanical Fabrication | 3D Printing |
| Power Source | Lithium-Ion Battery |
| Charging Module | TP4056 |
| Media Recognition | Amar Ujala |
| Publication Date | 6 March 2026 |

---

## Future Scope

Potential directions for further development include:

- Enhanced measurement accuracy and calibration.
- Improved measurement display and user interface.
- Battery-level monitoring.
- Improved enclosure ergonomics.
- Additional accessibility and measurement functionalities.
- Further optimization of power consumption.

---

## About the Creator

<div align="center">

### Akshat Srivastava

Embedded Systems | Robotics | Product Innovation

</div>

OptiMetra represents an exploration of practical engineering through embedded electronics, sensor integration, custom mechanical design, and product development.

---

<div align="center">

Designed and developed by Akshat Srivastava.

</div>
