# EV Charging Security — Ghost Charge Simulation (OCPP 1.6 & CAN Bus)

A simulation and telemetry visualization project developed as part of a team study on security vulnerabilities in electric vehicle (EV) charging stations communicating over OCPP 1.6 and CAN Bus.

## Project Overview

In a "Ghost Charge" attack, energy metering data reported between the charging unit and the Central System Management System (CSMS) is manipulated so actual delivered energy diverges from billed measurements. This repository contains the scenario documentation (`Anomaly Scenarios/`) and an interactive local simulation (`Simulations/ghost-charge-simulation/`) built to observe normal vs. tampered charging sessions in real time.

## Features

- Local OCPP 1.6 WebSocket CSMS server (`ws://127.0.0.1:9000`) and simulated Charge Point (`CP_001`)
- Virtual meter tracking real power delivery alongside manipulated values when attack mode is toggled
- Real-time browser dashboard (`http://127.0.0.1:8000`) showing live telemetry graphs and event logs over WebSockets
- Controls to start, stop, and toggle attack mode mid-session
- Captured normal and under-attack screenshots, recordings, and the scenario PDF report

## Technologies

- **Python 3** (`asyncio`, `logging`)
- **FastAPI** & **Uvicorn** (Web UI server & WebSocket telemetry feed)
- **ocpp** (OCPP 1.6 protocol routing and message payloads) & **websockets**
- **HTML / JavaScript** (`index.html` real-time visualization client)

## Architecture

- `Simulations/ghost-charge-simulation/app.py`: Runs both the OCPP 1.6 CSMS server (port `9000`), the simulated Charge Point + Virtual Meter, and the FastAPI web/WebSocket server (port `8000`).
- `Simulations/ghost-charge-simulation/index.html`: Browser dashboard subscribing to WebSocket state and log updates.
- `Anomaly Scenarios/Senaryo 1_ _Hayalet Şarj_ ile Enerji Hırsızlığı.pdf`: Scenario analysis, threat mechanics, and mitigation notes.

## Installation

```bash
git clone https://github.com/BSG-8/CanBus-Huseyin-Enes-Erturk.git
cd CanBus-Huseyin-Enes-Erturk/Simulations/ghost-charge-simulation
python -m venv venv
# Windows: venv\Scripts\activate
# Linux/macOS: source venv/bin/activate
pip install fastapi uvicorn websockets ocpp
```

## Usage

```bash
python app.py
```

Open `http://127.0.0.1:8000` in your browser, start the simulation, and toggle attack mode to compare normal and manipulated meter readings.

## Screenshots

| Normal Operation | Under Attack |
| :---: | :---: |
| ![Normal telemetry](Simulations/ghost-charge-simulation/photos/normal_graphic.png) | ![Attack telemetry](Simulations/ghost-charge-simulation/photos/with_attack_graphics.png) |
| ![Normal logs](Simulations/ghost-charge-simulation/photos/normal_logs.png) | ![Attack logs](Simulations/ghost-charge-simulation/photos/with_attack_logs.png) |

## Limitations

- Runs entirely in a local software simulation; it does not connect to physical CAN hardware or real EV charging stations.
- Built for educational and defensive analysis purposes only.