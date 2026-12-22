# IoT Discovery

> A local scanner for Bluetooth, Wi-Fi and network devices that explains which ones are open to attack.

From the portfolio of Obada Altarazi. Page: https://obadatarazi.github.io/projects/iot-discovery

- Year: 2026
- Role of Obada Altarazi: Author
- Platform: macOS

## The need

Homes and workplaces fill up with connected devices, and few people know which of them accept commands from anyone in range. IoT Discovery lists them and says in plain language what is exposed.

## What was built

- **Discovery:** Bluetooth, nearby Wi-Fi networks and hosts on the joined network, with optional 433, 868 and 915 MHz sensors.
- **Findings:** Security issues ranked by severity, matched against the CISA catalogue of known exploited vulnerabilities.
- **Watching:** Alerts when a new device joins the network, and a warning when a tracker tag stays near you.
- **Dashboard and reports:** A live map of what is around, with PDF, CSV and JSON reports.

It only looks: it never pairs with a device, writes to it or joins a Wi-Fi network, and results stay on the computer.

## Built with

Python, FastAPI, React, TypeScript, Swift.
