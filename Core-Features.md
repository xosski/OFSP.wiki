# ⚙️ Core Features – OFSP

> "Scanners see what is. OFSP sees what *shouldn't be there*."

The Orbital Foundation Systems Platform isn’t just a toolkit — it’s an active participant in the security narrative. Its features are designed for both human clarity and system-level confrontation.

---

## 🔍 1. Quick & Deep Process Scans

OFSP supports **multi-threaded scans** of system processes:

### 🔹 Quick Scan
- Identifies running processes
- Flags suspicious names (e.g., `cmd.exe`, `powershell.exe`, etc.)
- Checks executable paths for suspicious directories (e.g., `/temp/`, `/tmp/`)

### 🔹 Deep Scan
- Adds memory inspection per process
- Detects in-memory shellcode anomalies
- Reports allocation flags and execution permissions

🧠 *Why it matters:*  
Quick scans are fast indicators. Deep scans ask: "Why is this process pretending to be normal?"

---

## 🧠 2. YARA Rule Management

Powered by `YaraRuleManager.py`, OFSP enables:

- Dynamic rule compilation
- Custom rule categories:
  - `memory_rules/`
  - `shellcode_rules/`
  - `malware_rules/`
  - `whitelist_rules/`
- Auto-fetching rules from curated GitHub repositories
- On-the-fly rule verification and error repair

💡 Includes **whitelist-aware scanning**, so trusted files don't trip false positives.

---

## 🧬 3. Memory Analysis & Shellcode Detection

Using ctypes and direct Windows API structures, OFSP can:

- Inspect process memory permissions
- Locate:
  - Stack alignment instructions
  - Syscall stubs
  - Reflective injection loaders
  - Position-independent shellcode
- Decode and analyze suspicious byte patterns

🛡 OFSP doesn’t wait for malware to act. It finds it **where it’s hiding** — inside memory.

---

## 🗂 4. Filesystem Scan (Targeted & Recursive)

Filesystem scans are layered with precision:

- Target specific extensions (`.exe`, `.dll`, `.ps1`, `.docx`, etc.)
- Recursive directory walking with smart exclusions (`System Volume Information`, `Recycler`)
- Real-time scan speed feedback
- Threats are matched using **compiled YARA rules**

🛠 Files that match malicious patterns are sent to quarantine automatically (if enabled).

---

## 📜 5. Logging System

OFSP logs all actions into `scanner.log`:

- Timestamps, scan progress, detection details
- Admin elevation status
- Rule compilation reports

📁 Log Types:
- Detection logs
- Scan status updates
- Memory anomaly flags

📡 Logs double as **evidence artifacts** for forensics or narrative reconstruction.

---

## 🚨 6. Threat Quarantine

When enabled, threats are:
- Moved to the `quarantine/` directory
- Renamed to neutralized extensions
- Logged with hash, source, and detection type

Includes basic quarantine viewer interface for manual inspection or reintegration.

🧊 Threats don’t just vanish. They’re held — documented, dissected, and optionally released.

---

## 🔧 7. GUI-Based Control

OFSP provides two full interfaces:

- `OrbitalStationUI_Complete.py` (PySide6)  
  - Tabbed interface, log window, scan options
  - Admin-aware UI changes
  - Threat table + detail viewer

- `ScannerGui.py` (Tkinter)
  - Lightweight
  - CLI-style logging
  - Good for retro mode or minimal environments

---

## 🧃 8. Admin Elevation Detection

OFSP checks if it's running with system-level privileges.

- If admin rights are missing, certain scans will degrade gracefully
- Warning icons or messages appear to notify the user

🛑 *Some scans (memory/protected process reads) require elevated access.*

---

## 🌀 9. Fault Tolerance & Module Awareness

Modules like `ShellCodeMagic`, `Memory`, or `Weapons_Systems` are **optional** and loaded dynamically.

- If missing, the system continues without crashing
- Graceful degradation is logged
- Stub interfaces handle warnings

🧠 *Drift-compatible design:* OFSP assumes the timeline may not have all parts present — and still operates.

---

## 🧾 10. Ruleless Detection Patterns (Heuristic AI)

Even without rules, OFSP detects:

- Executable names that shouldn't exist in session
- Memory regions marked as `PAGE_EXECUTE_READWRITE`
- Known API call obfuscation signatures (e.g., `VirtualAlloc`, `CreateRemoteThread`)

---

## 🪞 In Summary

| Feature                | Real-world Use |
|------------------------|----------------|
| Quick Scan             | Daily health checks, red team sweeps |
| Deep Memory Scan       | Malware hunting, APT detection |
| YARA Management        | Threat intelligence analysis |
| Shellcode Detector     | Forensics, exploit analysis |
| Quarantine Engine      | Secure triage workflows |
| GUI                    | Operator visibility |
| Logging System         | Evidence generation |
| Admin Check            | Privilege validation |

---

> *“It doesn’t just tell you what’s wrong — it shows you what was almost hidden.”*

**Next:** [→ YARA Rule Management](./YARA-Rules.md)
