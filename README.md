# IoT-Based Beverage Production Monitoring Using KiwisIoT

## Project Overview

This project demonstrates an IoT-based beverage production monitoring system using the NodeMCU ESP8266 and KiwisIoT platform. The system monitors production-related parameters and transmits sensor data to an online dashboard for remote monitoring.

The NodeMCU ESP8266 collects sensor readings, processes the data, and sends the information to KiwisIoT through Wi-Fi, helping users monitor beverage production conditions remotely.

## Hardware Components

- NodeMCU ESP8266
- Beverage production monitoring sensor(s)
- Jumper wires
- USB Power supply

## Software Requirements

- Arduino IDE
- ESP8266 Board Package
- Required Sensor Libraries
- KiwisIoT Arduino Library
- KiwisIoT Dashboard

## Circuit Connections

Connect the monitoring sensor(s) to the NodeMCU ESP8266 according to the hardware configuration used in the project.

## Working Principle

The connected sensors collect beverage production-related data. The NodeMCU ESP8266 reads and processes the sensor values, then transmits the information to the KiwisIoT platform through Wi-Fi.

The dashboard allows users to remotely monitor production-related parameters, observe changing conditions, and access monitoring information from anywhere with an internet connection.

## KiwisIoT Dashboard

- Monitor beverage production data remotely.
- View sensor readings through dashboard widgets.
- Observe changes in production conditions.
- Access monitoring data through the cloud dashboard.

## Configuration

Update your Wi-Fi credentials and KiwisIoT Topic ID in the Arduino program.

```cpp
const char* ssid = "YOUR_WIFI_NAME";
const char* pass = "YOUR_WIFI_PASSWORD";
const char* topic = "YOUR_TOPIC_ID";
```

## Applications

- Beverage production monitoring
- Beverage manufacturing
- Production environment monitoring
- Food and beverage processing
- Industrial process monitoring
- Smart manufacturing systems

## Project Reference

**Hackster.io Project:**  
[IoT-Based Beverage Production Monitoring Using KiwisIoT](https://www.hackster.io/harispidy07/iot-based-beverage-production-monitoring-using-kiwisiot-515a4a)

**KiwisIoT Platform:**  
https://kiwisiot.in/

**KiwisIoT GitHub Repository:**  
https://github.com/Kiwistron/KiwisIoT-Projects

## Author

**Hariprasath S**

GitHub: https://github.com/harispidy07

---

_Connecting beverage production monitoring with IoT technology._
