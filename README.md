
# Multimodal Sensor Fusion-Based Intelligent Laboratory Energy Optimization and Safety Control System

## Project Overview

This project presents a low-cost intelligent laboratory monitoring and automation system using **Arduino Uno and LabVIEW**.

The system integrates multiple environmental sensors to monitor laboratory conditions in real time and automatically control lighting, HVAC, exhaust ventilation, and safety alarms through a rule-based control strategy.

## Hardware Components

- Arduino Uno
- NTC 10kΩ Thermistor
- Type-K Thermocouple
- Light Dependent Resistor (LDR)
- MQ-Series Gas Sensor
- PIR Motion Sensor
- Actuator LEDs and Buzzer
- Breadboard and signal-conditioning circuitry

## Software & Tools

- **LabVIEW:** Real-time monitoring, signal processing, and control.
- **Arduino IDE:** Sensor interfacing and data acquisition.
- **Formula Node:** Sensor calibration and mathematical conversion.
- **VISA Serial Communication:** Data transfer between Arduino and LabVIEW at 115200 baud.

## System Functionality

The system performs the following operations:

- Real-time temperature monitoring using two temperature sensors.
- Ambient illumination measurement and occupancy detection.
- Gas concentration monitoring for laboratory safety.
- Automatic lighting control based on illumination and occupancy.
- HVAC activation based on temperature thresholds.
- Exhaust fan activation under gas or high-temperature conditions.
- Safety alarm activation under dangerous environmental conditions.

## Sensor Processing & Control

Sensor readings are transmitted from Arduino to LabVIEW, where a centralized Formula Node processes the measurements.

Mathematical models are implemented for:
- NTC thermistor temperature conversion using the B-parameter model.
- LDR resistance and illuminance estimation.
- MQ gas sensor resistance and concentration estimation.
- Type-K thermocouple temperature conversion.

A threshold-based controller evaluates the processed sensor data and generates actuator commands.

## Experimental Results

- Successfully demonstrated real-time monitoring using five environmental sensors.
- Implemented closed-loop operation from sensor acquisition to actuator response.
- Achieved temperature agreement within approximately ±0.6°C between the thermistor and thermocouple during ambient testing.
- Verified lighting, HVAC, exhaust fan, and alarm responses through physical prototype experiments.

## Project Demonstration

The project includes:
- Arduino-based sensor acquisition hardware.
- LabVIEW block diagram and front panel.
- Physical laboratory prototype.
- Real-time sensor monitoring and actuator control.

## Academic Information

- **Institution:** Ghulam Ishaq Khan Institute (GIKI)
- **Faculty:** Engineering Sciences
- **Project Type:** Undergraduate Engineering Project
- **Project Team:** Dua Amir, Ayaan Azam, and Raahim Ali

---

*An engineering implementation combining embedded systems, sensor interfacing, instrumentation, and graphical control for intelligent laboratory automation.*
