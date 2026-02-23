### Welcome to the Real-World-Cyber-Defense Wiki
Real-World-Cyber-Defense is a privacy-first, fully local desktop security companion designed for Windows (portable executable) and Linux (source build). It provides real-time threat detection and protection without any telemetry, cloud dependencies, or external data transmission.
All processing occurs on-device. No data leaves your system.
Core Philosophy

Local-only execution
Zero telemetry or tracking
Transparent and auditable code (MIT licensed)
Companion layer — not a replacement for established antivirus solutions
Focus on behavioral signals, signature-based detection, and privacy-respecting network controls

Quick Start (Windows – Portable Edition)

Download the latest release ZIP from the [Releases page](https://github.com/DarkRX01/Real-World-Cyber-Defense/releases).
Extract the archive to a permanent location (e.g. C:\Tools\CyberDefense).
Launch CyberDefense.exe (or Run Cyber Defense.bat for elevated mode).
Accept SmartScreen warning (unsigned binary) → More info → Run anyway.
Add folder exclusion in Windows Defender if blocked.
Tray icon appears → right-click → Open Dashboard.

Wiki Navigation
Installation & Setup

Getting Started (Desktop)
Windows Portable Installation
Windows Installer (NSIS/MSI)
Linux Build & Installation
Silent / Automated Deployment

User Documentation

User Guide – Dashboard, settings, VPN control, quarantine management
Notifications & Tray Interface – How alerts work

Feature Documentation

Architecture Overview
URL & Phishing Protection
File & Download Monitoring
Ransomware Defense
Behavioral Analysis Engine
Process Injection & Rootkit Detection
WireGuard VPN Integration + Kill-Switch
Threat Intelligence Auto-Update
YARA Rules & Custom Signatures

Security & Trust

Threat Model
Security Considerations & Limitations
SmartScreen / AV False Positives
Unsigned Binary Warnings & Mitigation

Troubleshooting

Common Issues & Fixes
Antivirus Conflicts
VPN Connectivity Problems

Development & Contribution

Development Guide
Building from Source
Reproducible Builds & Signing
Roadmap & Future Improvements
Contributing Guidelines

License
MIT License – see LICENSE for full terms.
All contributions are welcome — issues, pull requests, custom YARA rules, documentation improvements, or feature suggestions.
Stay secure.

— DarkRX01