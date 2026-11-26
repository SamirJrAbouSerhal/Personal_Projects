# Christmas Tree Water Level Monitor

## Overview

This project is a custom PCB-based smart water level monitoring system designed for monitoring the water reservoir of a Christmas tree. It uses an **ESP32-C3** microcontroller to monitor the water level and communicate measurements to **Home Assistant** over MQTT.

The system combines two sensors to provide water level information and improve monitoring reliability. The goal is to create a compact, automated, and wireless solution that can monitor the Christmas tree's water supply and integrate seamlessly into an existing smart home setup.

## Hardware

The custom PCB is built around the following components:

- **ESP32-C3:** Main microcontroller responsible for sensor readings, processing, and MQTT communication.
- **Capacitive Water Level Sensor:** Measures the water level in the reservoir using capacitive sensing.
- **Time-of-Flight (ToF) Sensor:** Provides an additional distance measurement to monitor the water level inside the tank.
- **Motor Controller (L293)**: Controls a 12V DC pump to water the tree
- **Custom PCB:** Integrates the microcontroller, sensor connections, and supporting circuitry into a single board.

## Software and Communication

The ESP32-C3 handles sensor acquisition and communicates with Home Assistant using the MQTT protocol.

The general data flow is:

1. The ESP32-C3 reads measurements from the capacitive sensor.
2. The ToF sensor measures the distance to the water surface.
3. The ESP32-C3 processes the sensor measurements.
4. Measurements and water level updates are published to an MQTT broker.
5. Home Assistant receives the MQTT messages and exposes the device as a smart water level sensor.

## Home Assistant Integration

MQTT allows the device to integrate with Home Assistant without requiring a dedicated cloud service.

Once configured, the device can provide water level information directly within Home Assistant, allowing users to:

- Monitor the Christmas tree's water reservoir remotely.
- Track changes in water level.
- Create automations and notifications when the water level becomes low.
- Integrate the water level monitor into existing smart home dashboards.

## Project Goals

- Develop a compact custom PCB based on the ESP32-C3.
- Combine capacitive and ToF sensing for water level monitoring.
- Provide wireless sensor updates through MQTT.
- Integrate with Home Assistant as a smart sensor.
- Enable automated low-water notifications to help prevent the Christmas tree from running out of water.

