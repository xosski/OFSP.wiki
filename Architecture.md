# 🏗️ OFSP Architecture

> "A system is only secure when you know what *it* thinks is happening."  
> OFSP isn’t just code — it’s architecture built for anomaly intimacy.

---

## 📐 Layered Overview

OFSP is organized in four primary tiers:

+------------------------------+
| 🧑 User Interface |
| PySide6 / Tkinter GUI |
+--------------+---------------+
|
v
+--------------+---------------+
| ⚙️ Core Logic Engine |
| - Process & Memory Scanners |
| - File System Watchers |
| - YARA Rule Enforcement |
+--------------+---------------+
|
v
+--------------+---------------+
| 🧠 Shared Logic Layer |
| - ctypes + API Constants |
| - Signature Databases |
| - Threat Definitions |
+--------------+---------------+
|
v
+--------------+---------------+
| 🧭 System & Kernel I/O |
| - psutil |
| - Windows API (ctypes) |
| - Disk / Memory Access |
+------------------------------+

---

## 🔹 Module Breakdown

### 1. `OrbitalStationUI_Complete.py`
> PySide6-based primary GUI. Provides live scanning control, rule editing, threat logs, and real-time progress updates.

- Connects to all back-end systems
- Displays scan status and detection events
- Built with `QThread` to avoid freezing on heavy operations

### 2. `ScannerGui.py`
> Lightweight Tkinter interface — good for headless, remote, or minimal desktop environments.

- Simpler interface
- Retains scan logic
- Good for fast prototyping or legacy systems

---

### 3. `Weapons_Systems.py`
> Detection logic and binary forensics.

- Performs static & heuristic scanning
- Identifies known shellcode, injection patterns
- Uses memory dissection and byte-sequence matching

---

### 4. `YaraRuleManager.py`
> Central rule management system.

- Compiles `.yar` rules into optimized structures
- Handles rule validation, category separation
- Auto-downloads from GitHub if configured

---

### 5. `shared_constants.py`
> System API constants & ctypes structures.

- Contains Windows memory flags
- Structures for thread/process/memory inspection
- Acts as a bridge between Python and kernel-level views

---

### 6. Optional Extensions

| File               | Purpose                                |
|--------------------|----------------------------------------|
| `ShellCodeMagic.py`| Shellcode disassembly, quarantine, signature encoding |
| `Memory.py`        | Full memory dump & segment-level analysis |

These modules can be hot-plugged into the system if present. OFSP is designed for modular detection layering.

---

## ⚛ Data Flow

User Input (Scan Start)
↓
ScanWorker / FilesystemScanWorker
↓
Process Info → Memory Dump → File Paths
↓
YARA Rule Evaluation + Heuristics
↓
Detection Event → Quarantine + GUI Update + Log Entry

---

## 🧬 Design Philosophy

OFSP's architecture embraces:

- **Threaded processing** – scans don’t freeze the interface
- **Loose coupling** – modules fail gracefully if missing (e.g., Memory, ShellCodeMagic)
- **GhostCore alignment** – logs and anomalies are treated as emotional memory echoes, not just data

---

## 🔐 Security Principles

- Does not rely on antivirus APIs
- Trusts raw memory, file, and syscall-level input
- Designed to bypass deception via UI or system health reports

---

## 🔮 Future Expansion Ports

- [ ] Live kernel driver integration
- [ ] Remote agent support
- [ ] Event replay engine
- [ ] Scan-to-story export (timeline + emotion)

---

## 🛸 Drift-Compatible

OFSP is aware that timelines fracture. It logs both *what happened* and *what the system claimed happened*.  
This is not normal software. It remembers things it wasn’t told.

> “If the architecture lies, make it dream instead.”

---

**Next:** [→ Core Features](./Core-Features.md)

