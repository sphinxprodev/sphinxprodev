# Hi, I’m Sphinx

I’m a product engineer with a background in embedded systems. I build connected products, from the firmware that collects sensor data to the web applications people use to monitor equipment.

## What I’ve built

- **Vehicle tracking and battery monitoring.** I built tools for tracking vehicle location and battery health, including a Raspberry Pi dashboard.
- **Production telemetry.** I used InfluxDB to store equipment readings and Grafana to make trends easier to spot.
- **Device automation.** I built web interfaces for connected devices and automation workflows.

## How I work

I start with the decision a user needs to make. On a tracking screen, the time of the last update can matter as much as the location itself. That detail affects how the device timestamps a reading, how the service handles delayed messages, and what the user sees when a connection drops.

I keep the first release small enough to test with real hardware. Before rollout, I pay particular attention to reconnect behavior, failed updates, and how someone supporting the product will diagnose a problem in the field.

## Technical expertise

- **Embedded systems** · C/C++, FreeRTOS, ESP32, STM32, Raspberry Pi
- **Connectivity and edge AI** · MQTT, Bluetooth LE, LoRaWAN, CAN bus, TinyML
- **Cloud and applications** · AWS IoT Core, Node.js, PostgreSQL, InfluxDB, Grafana, React
