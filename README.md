# RUGVED Industrial IoT Platform

A self-hosted Industrial IoT platform built using ESP32, n8n, Tailscale, and AI-powered monitoring.

## Overview

RUGVED is a complete edge-to-cloudless monitoring and control system designed for water management and industrial automation applications.

The platform combines:

* ESP32-based edge controller
* Real-time sensor monitoring
* Motor control and protection
* n8n automation workflows
* Historical data logging
* AI-assisted dashboard
* Secure remote access through Tailscale

## Features

### Motor Control

* Remote motor ON/OFF control
* Interlock output support
* Dry-run protection
* Automatic shutdown on no-flow condition

### Sensor Monitoring

* Water flow measurement
* Tank level estimation
* Pressure monitoring
* MQ5 gas/air quality monitoring
* ADS1115 fault detection

### Dashboard

* Mobile-friendly interface
* Real-time sensor updates
* Historical graph visualization
* Motor runtime timeline
* AI-powered assistant

### Reliability

* OTA firmware updates
* Remote debugging
* Sensor fault tolerance
* Edge-side protection logic

### Security

* Self-hosted architecture
* Tailscale remote access
* No port forwarding required
* No dependency on cloud dashboards

## System Architecture

```text
                Internet
                    │
               Tailscale
                    │
        ┌───────────┴───────────┐
        │                       │
      Dashboard           AI Assistant
        │
       n8n
        │
      HTTP API
        │
      ESP32 Edge Controller
        │
 ┌──────┼─────────┬─────────┐
 │      │         │         │
Flow  Pressure   MQ5     Motor
Sensor Sensor   Sensor   Relay
```

## Hardware

* ESP32
* ADS1115 ADC
* Water Flow Sensor
* Pressure Sensor
* MQ5 Gas Sensor
* Relay / Contactor Interface

## Software Stack

* Arduino Framework
* ESP32
* n8n
* Tailscale
* Chart.js
* ElegantOTA
* RemoteDebug

## Repository Structure

```text
firmware/
 └── esp32/

workflows/
 └── n8n/

docs/

images/
```

## Screenshots

Add screenshots here:

* Dashboard
* Mobile UI
* Graphs
* n8n Workflow
* Hardware Setup

## Future Roadmap

* MQTT support
* Multi-device deployment
* Predictive maintenance
* Energy consumption analytics
* Local LLM diagnostics
* Industrial protocol integration

## License

MIT License
