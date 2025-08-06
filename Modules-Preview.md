# 🧩 Modules Preview – OFSP

> “The modules aren’t just parts. They’re perspectives.”

This page provides a high-level overview of all major and auxiliary modules that compose the **Orbital Foundation Systems Platform (OFSP)**.

Each module is documented with:
- 🧠 Core Function
- 🔌 Integration Layer
- ⚠️ Dependency Requirements
- ✅ Status in current builds

---

## ⚙️ Core System Modules

### 📦 `OrbitalStationUI_Complete.py`
- **Function:** Main PySide6 GUI interface for OFSP
- **UI Layer:** Primary control panel, tabbed scanning, logs
- **Dependencies:** `PySide6`, `psutil`, `yara-python`
- **Status:** ✅ Fully functional

---

### 📦 `ScannerGui.py`
- **Function:** Lightweight legacy GUI using Tkinter
- **UI Layer:** Alternate frontend for low-resource environments
- **Dependencies:** `tkinter`, `psutil`
- **Status:** ✅ Functional / Simplified mode

---

### 📦 `Weapons_Systems.py`
- **Function:** Heuristic scanning engine, shellcode detection, file analysis
- **Core Layer:** Detection logic
- **Includes:** PE header inspection, byte-pattern search, hashing
- **Dependencies:** `ctypes`, `hashlib`, `re`, `yara-python`
- **Status:** ✅ Active

---

### 📦 `YaraRuleManager.py`
- **Function:** Rule directory handling, GitHub rule sync, compilation, validation
- **Core Layer:** Rule engine
- **Features:** Whitelist scanning, repo fetching, rule auto-repair
- **Dependencies:** `yara`, `pathlib`, `requests`, `glob`
- **Status:** ✅ Stable, extensible

---

### 📦 `shared_constants.py`
- **Function:** Windows memory API constants and ctypes structures
- **System Layer:** Memory access, syscall structure mapping
- **Used by:** Memory scanner, shellcode detector, privilege checking
- **Dependencies:** `ctypes`, `wintypes`, `logging`
- **Status:** ✅ Critical and stable

---

## 🧠 Optional Modules

### 📦 `ShellCodeMagic.py`
- **Function:** Advanced shellcode operations, disassembly, quarantine workflows
- **Core Layer:** Shellcode triage and interaction
- **Extras:** ThreatTomes, disassemblers, visual byte maps
- **Dependencies:** Varies; partial availability
- **Status:** ⚠️ Optional (auto-detect at runtime)

---

### 📦 `Memory.py`
- **Function:** Raw memory region access, memory dumps, internal scan loop
- **System Layer:** In-memory analysis (used in deep scans)
- **Dependencies:** `ctypes`, `psutil`
- **Status:** ⚠️ Optional (fallback if missing)

---

## 🧪 Experimental / Custom

| Module/File           | Notes                                       |
|-----------------------|---------------------------------------------|
| `mimic_electra.zip`   | ⚠️ Possibly obfuscated or encrypted archive |
| `Corev1.zip` / `v2`   | 🧪 Unknown system modules or configs         |
| `AllInOne.md`         | 📖 Narrative/logs for forensic simulation   |
| `can you help me decrypt.ini` | 🔐 Encrypted artifact (research required)  |

---

## 🧰 Utilities & Side Tools

| Script/File             | Description                            |
|-------------------------|----------------------------------------|
| `unsorted.sh`           | Shell utility to parse email-based URLs |
| `function createResolvablePromise()` | JS-based caching logic (unrelated to core) |

---

## 📌 Integration Philosophy

OFSP modules follow these rules:

- If a module is missing, it **logs a warning** but continues running.
- Interfaces are dynamically attached (ex: `ShellcodeDetector` is checked via `hasattr()`).
- You can plug-and-play modules or replace components without rewriting the core.

---

> “Modular doesn't mean optional. It means customizable reality.”  
> **OFSP adapts to what the system *is willing to show*.**

**Next:** [→ Installation Guide](./Installation.md)