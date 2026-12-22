# ⚙️ MOTOR HEALTH MONITOR
### Predicting Motor Failure Before It Happens Using Edge AI

![Project](https://img.shields.io/badge/Project-Hackathon-blue)
![Technology](https://img.shields.io/badge/Technology-Edge%20AI-green)
![Controller](https://img.shields.io/badge/Controller-ESP32-orange)
![Domain](https://img.shields.io/badge/Domain-Predictive%20Maintenance-purple)

## 📌 Project Overview

Motor Health Monitor is an Edge AI-based predictive maintenance system designed to detect abnormal motor behaviour before complete failure occurs.

The system uses sensors to continuously monitor motor vibration, current consumption and temperature. An ESP32 controller processes the sensor readings and uses an anomaly-detection model to identify unusual behaviour.

When an abnormal condition is detected, the system updates a live dashboard and generates an alert.

## 🎯 Problem Statement

**IA02 – Motors Fail Without Warning**

Unexpected motor failures can cause:
- Production downtime.
- Increased maintenance costs.
- Equipment damage.
- Reduced industrial efficiency.

Our solution provides continuous motor monitoring and early warnings to support preventive maintenance.

## 🚀 Objectives

- Monitor motor vibration, current and temperature.
- Collect real-time sensor data.
- Extract important sensor features using ESP32.
- Implement Edge AI-based anomaly detection.
- Display motor health status on a live dashboard.
- Generate alerts when abnormal behaviour is detected.
- Develop a compact and low-cost monitoring prototype.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| ESP32 | Main controller |
| Accelerometer (MPU6050) | Vibration monitoring |
| Current Sensor (ACS712) | Current monitoring |
| Temperature Sensor (DS18B20 / LM35) | Temperature monitoring |
| Edge AI / TinyML | Anomaly detection |
| Arduino IDE | ESP32 programming |
| Wi-Fi | Dashboard communication |
| Live Dashboard | Monitoring and alerts |

*Note: Sensor models are examples from the project report. Update them according to the components used in the final prototype.*

## 🏗️ System
