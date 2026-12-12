# Scentinel-AI: Your Nose, Backed Up

A web dashboard that monitors air quality through a smell sensor and warns people when something needs attention. It shows live temperature and humidity, tracks smell history, and alerts you on screen, by sound, by voice, and by email.

Built by **Team Phyro** for **SIH 2026** (Smart India Hackathon).

> Scentinel-AI is a second nose, not a replacement for one. The hardware is not yet a certified fire, gas, or medical device, so keep your usual detectors in place.

## Features

- **Live dashboard:** current air status, temperature, and humidity
- **Trend chart:** the last 60 readings
- **Smell breakdown:** which smells were detected most often
- **Alerts:** on-screen banner, beep, and spoken warning
- **Contacts:** notify trusted people by email when a hazard is detected
- **Weekly report:** a summary of the week's readings
- **History:** view, clear, or export readings as CSV
- **Demo mode:** try the full dashboard without hardware

## Getting Started

1. Download or clone this repo.
2. Open `index.html` in a modern browser such as Chrome or Edge.
3. Click **Settings** and then **Try demo** to see the dashboard with sample data.

To use a real sensor, connect the hardware from the **Connection** section in Settings.

## Sync Across Devices (Optional)

By default, contacts and data are saved only in the current browser. To sync across devices, connect a Firebase project from the **Connection** section.

## Email Alerts (Optional)

Contacts with an email address receive a real email when a hazard is detected, if EmailJS is set up:

1. Create a free account at https://www.emailjs.com.
2. Add an email service and an email template.
3. Copy your Service ID, Template ID, and Public Key into the EmailJS settings section of `index.html`.

Without this setup, alerts are logged on screen but not sent. Phone numbers are stored for reference only, because SMS needs a backend service that is not included.

## Technologies

- HTML, CSS, and JavaScript
- Chart.js for graphs
- EmailJS for email alerts
- Firebase (optional) for syncing data
- Google Fonts (Manrope, JetBrains Mono)

## Project Files

## Author

**Shubanitha Chakkaravarthi**: Electronics and Communication Engineering student, Team Phyro
[GitHub](https://github.com/ShubanithaChakkaravarthi) · [LinkedIn](https://linkedin.com/in/shubanitha-chakkaravarthi-46540b338)
