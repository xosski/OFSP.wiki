# 🧪 Installation – OFSP

> “You don’t install OFSP. You **awaken** it.”

This guide walks you through setting up the **Orbital Foundation Systems Platform** — from environment preparation to running your first scan.

---

## 📦 Prerequisites

Before installation, ensure the following:

### 🖥 Supported OS
- ✅ Windows 10/11 (recommended)
- 🧪 Linux (experimental support)
- ⛔ macOS (incompatible with Windows-specific memory inspection)

### 🐍 Python
- Version: **Python 3.9+**
- Recommended: Install via [python.org](https://www.python.org/downloads/)

---

## 🔧 Dependencies

Install required Python packages:

```bash
pip install PySide6 psutil yara-python requests
Optional (for full module support):
pip install pefile capstone
You may need admin rights depending on system configuration.
📁 Project Structure
After download or cloning:
OFSP/
├── OrbitalStationUI_Complete.py      # Main GUI
├── ScannerGui.py                     # Lightweight GUI
├── Weapons_Systems.py                # Malware detection logic
├── YaraRuleManager.py                # Rule management
├── shared_constants.py               # ctypes & system definitions
├── quarantine/                       # Detected threats stored here
├── yara_rules/                       # Organized rule directories
└── scanner.log                       # Logs generated here
Optional modules:

Memory.py

ShellCodeMagic.py

🚀 Launching OFSP
🖼 Launch the Full GUI
python OrbitalStationUI_Complete.py
Requires PySide6

Full tabbed interface

Best for in-depth analysis and monitoring

🌀 Launch the Lightweight Interface
python ScannerGui.py
Uses Tkinter

Great for quick scans, minimal environments, or terminal sessions.
🔐 Running as Administrator (Windows)
Some features require system-level access to inspect protected memory regions.

To run OFSP as Admin:
Open Command Prompt as Administrator

Navigate to your OFSP directory:
cd path\to\OFSP
Launch:
python OrbitalStationUI_Complete.py
🌐 First-Time Setup: YARA Rules
On first run, OFSP will:

Create yara_rules/ folder structure

Attempt to pull rules from trusted GitHub repos

Compile .yar and .yara files into active rulesets

You can manually place your own rules in:
yara_rules/custom_rules/
🛡 Quarantine Folder
All threats are moved into:
/quarantine/
This folder will grow with each detection event. You may inspect or remove these files manually.

Warning: Do not execute files from this folder unless in a safe environment.

🔁 Troubleshooting
YARA Not Found
Ensure yara-python is installed

Reinstall: pip install yara-python

GUI Doesn't Launch
Check Python version (python --version)

Reinstall PySide6

Try lightweight GUI: ScannerGui.py

Missing Modules
OFSP will still run without:

Memory.py

ShellCodeMagic.py

You’ll receive warnings in the log but the system will degrade gracefully.