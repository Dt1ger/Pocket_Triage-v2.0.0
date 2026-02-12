Pocket_Triage (v5.0)

A modern Windows-based triage and incident response utility built with Python and PyQt5.

Pocket_Triage is designed to support blue teams, SOC analysts, and cybersecurity professionals with rapid endpoint triage, Defender portal access, interactive command execution, and AI-assisted workflows — all within a polished SOC-style interface.

🚀 Features
🛡 Quick Endpoint Scan

Executes Microsoft MRT (Malicious Software Removal Tool)

Displays latest scan results from:

C:\Windows\debug\mrt.log
🛰 EDR Portal Access

Opens Microsoft Defender portal instantly:

https://security.microsoft.com
🔗 CyberD Links (Persistent Custom Link)

Stores one user-defined URL

Automatically normalizes links (adds https:// if missing)

Saved locally to:

%APPDATA%\Pocket_Triage\cyberd_link.json

Live button status indicator:

⚠️ NOT SET

✅ SET

✨ AI Assist Dropdown

Direct access to:

Claude
ChatGPT
Gemini
Perplexity

Supports custom icons if added to project directory.

⌨ Interactive Terminal

Run Windows commands directly inside the GUI
Asynchronous execution (QProcess)
Displays stdout + stderr
Shows exit codes
Forensic-style console using Consolas font

🖥 Remote Desktop Launcher
Quick RDP launch:
mstsc /v:<target>

🧪 VirusTotal Integration

Opens:
https://www.virustotal.com/gui/home/upload

📰 Cybersecurity News Quick Access

BleepingComputer
The Hacker News
CISA News

🎨 UI & Design Highlights (v5.0)

SOC Command Center aesthetic (Black + Emerald + Gold)
Impact typography for command presence
Metallic gradient header panel
Subtle header text shadow
Emerald glow on primary action buttons
CyberD MODE badge
Dark Windows title bar (Windows 10+)
Designed to feel like a professional security operations dashboard.
🛠 Built With
Python 3.x

PyQt5

Windows API (ctypes)

QGraphicsDropShadowEffect

QProcess (asynchronous command execution)

📦 Installation
Run From Source
pip install pyqt5
python pocket_triage.py
Build Standalone Executable (Recommended)
pip install pyinstaller
pyinstaller --onefile --windowed --icon=Ptriage_v4.png pocket_triage.py

Executable will be created in:

dist/
📁 Project Structure
Pocket_Triage/
│
├── pocket_triage.py
├── Ptriage_v4.png
├── README.md
└── optional_icons/
    ├── claude.png
    ├── chatgpt.png
    ├── gemini.png
    └── perplexity.png
🔐 Security Considerations

No telemetry

No data exfiltration

All configuration stored locally

Designed for controlled internal use

📌 Roadmap

Defender log parsing

Automated evidence collection module

JSON export for reporting

Threat intelligence API integration

Multi-endpoint triage expansion

👨‍💻 Author

Demar Powell
Cybersecurity | Incident Response | SOC Engineering
<img width="896" height="790" alt="Screenshot 2026-02-12 103345" src="https://github.com/user-attachments/assets/1b7fd633-24e6-435d-907c-333f935484da" />


