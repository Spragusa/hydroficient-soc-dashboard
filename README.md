# Hydroficient SOC Dashboard

This project implements a real-time SOC-style dashboard for monitoring secured MQTT-based IoT traffic in a simulated hotel water system.

## Features

- Live dashboard for IoT sensor data
- TLS/mTLS-secured MQTT communication
- Replay attack detection (timestamp + sequence validation)
- HMAC message authentication
- Attack simulation and visualization
- Real-time alerting for rejected messages

## Components

- `subscriber_dashboard.py` – Subscribes to MQTT and processes messages
- `dashboard_server.py` – WebSocket server for dashboard updates
- `dashboard.html` – Frontend dashboard UI
- `attack_simulator.py` – Generates replay and tampered attacks
- `publisher_defended.py` – Secure sensor publisher
- `mosquitto_mtls.conf` – MQTT broker configuration

## Security Layers

- TLS encryption
- Mutual TLS authentication
- HMAC message integrity
- Replay attack prevention

## Notes

Private key material is intentionally excluded from this repository.

## Screenshots

See `/screenshots` for examples of:
- Live data flow
- Attack detection
- Security alerts

## Preview

![Live Data](screenshots/screenshot-live-data-flow.png)
![Attack Simulation](screenshots/screenshot-attack-simulator.png)
![Rejected Attack](screenshots/screenshot_rejected_attack.png)
![Security Alert](screenshots/screenshot_security_alert.png)
