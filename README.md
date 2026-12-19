# Hi, I’m Sphinx

I build connected products. My work includes vehicle tracking, a Raspberry Pi dashboard for monitoring battery health, and telemetry pipelines for equipment in production.

A battery dashboard is a good example of how I think about platform design. If it shows **82%**, is that a current reading or the last one before the device went offline? I’d make the age of the reading visible by default and let the team running the equipment decide when to raise an alert.

## Industrial IoT platform strategy

In my independent [FlowFuse proposal](https://github.com/sphinxprodev/flowfuse-platform-proposal), I explore how manufacturers can reuse a Node-RED application across plants. I’d start by making the checks that caught mistakes at one site available to the next.

Take two machines with swapped IDs. The downtime report still adds up, but maintenance goes to the wrong machine. I scoped a read-only check to catch that error before deployment. I’d expand the pilot only if engineers cut their median review time in half, caught every test swap, and used the check again without help.

[Strategy (PDF)](https://github.com/sphinxprodev/flowfuse-platform-proposal/blob/main/FlowFuse-Platform-Strategy.pdf) · [Engineering issue](https://github.com/sphinxprodev/flowfuse-platform-proposal/issues/1) · [How I approached the problem](https://github.com/sphinxprodev/flowfuse-platform-proposal/blob/main/FlowFuse-Approach.md)

## Engineering background

- **Industrial data and automation** · Node-RED, MQTT, AWS IoT Core, InfluxDB, PostgreSQL, Grafana
- **Firmware and connectivity** · C/C++, FreeRTOS, ESP32, STM32, CAN bus, RS485, LoRaWAN
- **Edge AI** · Python, TinyML, sensor fusion, on-device inference
