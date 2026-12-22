# AuraWave

> A native Mac app that controls Bluetooth LED strips and moves them with music and the screen.

From the portfolio of Obada Altarazi. Page: https://obadatarazi.github.io/projects/aurawave

- Year: 2026
- Role of Obada Altarazi: Author
- Platforms: macOS, Windows, Linux and web

## The need

Each cheap light strip comes with its own phone app, and none of them does much on a computer.

## What was built

- **One command set:** A driver for each controller family turns the same commands into that device’s own messages.
- **Mac app:** Music sync, light shows, notifications and lights that follow the colours on the screen.
- **Accounts:** A Laravel API with emailed sign-in codes that are hashed, expire and are rate-limited.
- **Safe updates:** The Mac app checks each download’s fingerprint and signature before installing it.

Drivers translate at the last moment, so every feature works on every supported family.

## Built with

Swift, SwiftUI, CoreBluetooth, C#, Laravel, React.

## Links

- [Visit cupcoding.com/aurawave](https://cupcoding.com/aurawave/)
