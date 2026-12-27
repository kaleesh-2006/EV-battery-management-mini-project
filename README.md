# Battery Health Monitoring Software Using Python

A desktop battery dashboard built with Python, Tkinter, psutil, and Matplotlib. It displays live readings reported by the operating system, tracks charge history, and exports captured readings as CSV.

## Features

- Live battery percentage and charging/discharging status
- Battery health from capacity data when the platform exposes it
- Estimated time remaining when provided by the operating system
- Charge progress bar and live usage graph
- Low-battery warning below 20%
- CSV export of readings collected during the current app session
- Clear unavailable state for systems without a supported battery

## Project structure

```text
EV battery management system/
|-- battery_health_monitor/
|   |-- __init__.py
|   |-- battery.py
|   |-- dashboard.py
|   `-- reports.py
|-- main.py
|-- requirements.txt
`-- README.md
```

## Requirements

- Python 3.9 or newer
- A desktop environment with Tk support
- Battery readings exposed by the operating system for live monitoring

Battery percentage, power status, and remaining time come from `psutil`. Battery health is calculated as full-charge capacity divided by design capacity when the OS exposes both values. Linux reads these values from `/sys/class/power_supply`; Windows queries the WMI battery capacity classes. Other platforms or devices that do not expose capacity data show health as unavailable.

## Run in VS Code

Open this project folder in VS Code, then run the following in its terminal:

```bash
pip install -r requirements.txt
python main.py
```

The dashboard refreshes every three seconds. The graph and exported CSV contain readings collected since the application was opened; no sample data is used.

## Notes

- On systems without a battery, the app remains open and explains that battery information is unavailable.
- Remaining time is shown only when the operating system provides a valid estimate.
- Low-battery alerts appear below 20%. A dialog is shown when the battery first enters the low range; the dashboard banner remains visible while it stays low.
- CSV export is saved to the location selected in the dialog.
