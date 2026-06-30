# Rayuga Smart Factory IoT Platform

An enterprise industrial monitoring web application built for **Rayuga Technologies Pvt. Ltd.**,
simulating a network of industrial IoT sensors deployed across factories in India.

## Overview

Rayuga manufactures industrial IoT sensors. This application provides a live monitoring
dashboard for the resulting sensor telemetry: device health, environmental and electrical
readings, alerting, and fleet-wide analytics.

## Tech Stack

- **Backend:** Python (Flask), REST APIs
- **Frontend:** HTML, CSS, Bootstrap 5, vanilla JavaScript, Chart.js
- **Database:** SQLite
- **Data simulation:** `generate_sensor_data.py`

## Folder Structure

```
rayuga/
├── app.py                     # Flask application & REST API routes
├── generate_sensor_data.py    # Simulated IoT data generator (10,000+ records)
├── requirements.txt
├── rayuga.db                  # SQLite database (generated)
├── sensor_data/                # Sample JSON telemetry documents
│   └── Sensor_<SensorID>_<Timestamp>.json
├── templates/
│   ├── base.html               # Shared layout & navigation
│   ├── index.html              # Home dashboard
│   ├── sensors.html            # Sensor fleet listing
│   ├── device_details.html     # Single device detail view
│   ├── alerts.html             # Active alerts page
│   ├── analytics.html          # Charts & trends
│   └── admin.html              # Admin console
└── static/
    ├── css/style.css           # Industrial control-room design system
    └── js/app.js                # Shared front-end helpers
```

## Getting Started

1. Install dependencies:
   ```
   pip install -r requirements.txt
   ```

2. Generate the simulated sensor dataset (run once, or re-run to refresh data):
   ```
   python generate_sensor_data.py 10000
   ```
   This populates `rayuga.db` and writes a sample of telemetry JSON documents to `sensor_data/`.

3. Start the web application:
   ```
   python app.py
   ```

4. Open the dashboard in your browser:
   ```
   http://127.0.0.1:5000
   ```

## JSON Telemetry Schema

Every simulated sensor transmission produces a JSON document with the following fields:

```json
{
  "Timestamp": "2026-06-30T14:22:05",
  "SensorID": "RYG-00042",
  "FactoryID": "FAC-012",
  "FactoryName": "Rayuga Heavy Industries - Pune",
  "City": "Pune",
  "State": "Maharashtra",
  "Latitude": 18.5204,
  "Longitude": 73.8567,
  "SensorType": "Temperature Sensor",
  "Temperature": 42.6,
  "Humidity": 55.1,
  "Pressure": 2.3,
  "Vibration": 1.1,
  "Voltage": 228.4,
  "Current": 7.6,
  "BatteryLevel": 87.0,
  "SignalStrength": 92.0,
  "DeviceStatus": "Online",
  "AlertStatus": "Normal"
}
```

## Pages

| Page | Description |
|---|---|
| Dashboard | Network-wide KPIs, live status chart, recent alerts |
| Sensors | Searchable, filterable list of all registered sensors |
| Device Details | Full reading detail and transmission history for one sensor |
| Alerts | All sensors currently in Warning, Critical, or Low Battery state |
| Analytics | Temperature trend, device health, alert breakdown, factory load, status distribution |
| Admin | Operational counters: devices, alerts, data volume, coverage |

## Notes

- The dataset is simulated and regenerated locally via `generate_sensor_data.py`; no external
  services or cloud accounts are required to run the application.
- Alert thresholds (temperature, pressure, vibration, voltage, battery level) are evaluated
  per reading to classify each sensor as Normal, Warning, Critical, or Low Battery.
