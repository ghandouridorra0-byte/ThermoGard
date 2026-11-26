# ThermoGuard&#x20;

### IoT-Based Environmental Monitoring and Alarm System

## Project Overview

ThermoGuard ESP32 is an embedded IoT monitoring system designed to monitor environmental conditions, detect movement, and alert users when predefined conditions are met.

The system uses an ESP32 microcontroller to collect sensor data, process measurements, control a buzzer, display information on an OLED screen, and transmit monitoring data to Firebase through Wi-Fi.

## Features

- Real-time temperature and humidity monitoring.
- Motion detection using a PIR sensor.
- Three operating modes selected using a potentiometer.
- Automatic buzzer alarm according to the selected mode.
- Real-time information displayed on an OLED screen.
- Wi-Fi connectivity.
- Firebase Realtime Database integration.
- Remote monitoring through a dashboard.

## Hardware Components

| Component        | Function                                          |
| ---------------- | ------------------------------------------------- |
| ESP32            | Main microcontroller                              |
| DHT11            | Temperature and humidity measurement              |
| HC-SR501 PIR     | Motion detection                                  |
| OLED SSD1306     | Display system information                        |
| Active Buzzer    | Sound alarm                                       |
| Potentiometer    | Operating mode selection                          |
| DC Motor and Fan | Ventilation demonstration described in the report |

## Software and Technologies

- Arduino IDE
- Embedded C/C++
- Firebase Realtime Database
- Wi-Fi
- HTTP / REST API
- I2C Communication

## System Architecture

Sensors → ESP32 → Data Processing → OLED Display and Buzzer → Wi-Fi → Firebase → Dashboard

## Operating Modes

- **Mode 1:** Motion detection using the PIR sensor.
- **Mode 2:** Temperature monitoring and overheating detection.
- **Mode 3:** Combined motion and temperature monitoring.

## Project Documentation

The complete technical report is available in the `docs` folder.

## Implementation Note

The technical report describes a motor-driven ventilation function. The shared ESP32 source code currently implements sensor acquisition, mode selection, buzzer control, OLED display, and Firebase communication. Motor control still requires its driver and wiring implementation to be validated.

## Project Purpose

This project was developed as an academic prototype in the field of IoT and Embedded Systems.

## Authors

Dorra, Rahma and Aya

Third-Year Bachelor's Degree Students
IoT and Embedded Systems
