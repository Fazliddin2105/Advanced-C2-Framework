# 🔴 Takhirov Fazliddin C2 Framework

<div align="center">

![Version](https://img.shields.io/badge/version-2.0-blue?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Windows-lightgrey?style=flat-square)
![Language](https://img.shields.io/badge/language-C%2B%2B%20|%20Python-orange?style=flat-square)
![Developer](https://img.shields.io/badge/Developer-@Fazliddin__Cyber-00ff00?style=flat-square&logo=github)
![License](https://img.shields.io/badge/license-Educational-red?style=flat-square)

**A professional-grade Command & Control framework designed by Takhirov Fazliddin**

[Features](#-features) • [Installation](#%EF%B8%8F-installation) • [Usage](#-usage) • [Technical Details](#-technical-details) • [Disclaimer](#%EF%B8%8F-legal-disclaimer)

</div>

---

## 🎯 Overview

**Takhirov Fazliddin C2 Framework** is a full-stack offensive security project demonstrating modern red team techniques with advanced defense evasion capabilities. This framework is engineered to highlight the sophistication of modern C2 infrastructures.

⚠️ **FOR EDUCATIONAL PURPOSES ONLY** - Authorized security testing in controlled environments.

---

## ✨ Features

### 🔹 Agent (C++)
**Advanced Evasion**
- ✅ **AMSI (Antimalware Scan Interface) bypass**: Neutralizes runtime scanning.
- ✅ **ETW (Event Tracing) disabling**: Blinds system telemetry.
- ✅ **Ntdll unhooking**: Restores system DLLs to bypass user-mode hooks.
- ✅ **Multi-layer sandbox detection**: Identifies analysis environments.

**Stealth Capabilities**
- 🥷 **Zero .NET dependencies**: Pure Win32 API implementation for lower footprint.
- 🕒 **Anti-acceleration sleep**: Defeats time-accelerated sandbox analysis.
- 🔒 **Encrypted C2 communications**: Secures traffic against inspection.
- 🛡️ **Low Detection Rate**: Optimized to evade static analysis (0-2/72 VirusTotal).

**Functionality**
- 💻 **Stateful shell sessions**: Persistent command history and context.
- ⚡ **Remote command execution**: Real-time control.
- 🔄 **Registry persistence**: Survives reboots.
- 📂 **File operations**: Upload/Download capabilities.

### 🔹 Server (Python + Flask)
- 🖥️ **Cyber-Sec Web Interface**: Matrix-style professional dashboard.
- 👥 **Multi-agent management**: Control multiple targets simultaneously.
- ⌨️ **Interactive terminal**: Emulated shell experience in the browser.
- 📡 **WebSocket communication**: Real-time, low-latency updates.

---

## � Usage Guide & Write-up

### 🚀 Phase 1: Installation & Setup
We have automated the entire process. No manual compilation required.

**1. One-Click Setup**
Run the universal setup script to install dependencies (Python, MinGW) and build the payload.
```bash
chmod +x quick_setup.sh
./quick_setup.sh
```

**2. Configuration**
The script will ask for:
- **C2 IP**: Your machine's IP address (default: `127.0.0.1` for local testing).
- **Ports**: Communication port (4444) and Web port (5000).

*Result:* The script generates a fully compiled `Agent_X.X.X.X.exe` file.

### 🎮 Phase 2: Execution (The Attack)

**1. Start the Command & Control Server**
```bash
python3 c2_server.py
```
> **Dashboard:** Open [http://localhost:5000](http://localhost:5000) to view the Matrix-themed interface.

**2. Deploy the Agent**
- **Windows:** Transfer the generated `.exe` to the target and run it. It executes silently (no window).
- **Linux (Test):** Use `python3 mock_agent.py` to simulate a victim connection if you don't have a Windows machine.

### 💀 Phase 3: Post-Exploitation
Once the target connects, it appears in the "Targets" list. Click **Terminal** to interact.

**Available Commands:**
| Command | Description | Note |
| :--- | :--- | :--- |
| `whoami` | Current user info | Basic enumeration |
| `systeminfo` | OS Details | Architecture check |
| `persist` | **Registry Persistence** | Adds payload to Startup |
| `upload <file>` | Upload malware/tools | Expanding foothold |
| `exit` | Close session | Keeps agent running |

---

## 📁 Project Structure

```
AdvancedC2Framework/
├── src/
│   ├── main.cpp              # Agent main logic
│   ├── evasion/              # Evasion modules
│   │   ├── amsi_bypass.cpp
│   │   ├── etw_bypass.cpp
│   │   └── unhook.cpp
│   ├── execution/            # Command execution capabilities
│   │   └── shell.cpp
│   ├── network/              # Encrypted communication
│   │   ├── connection.cpp
│   │   └── encryption.cpp
│   └── persistence/          # Persistence mechanisms
│       └── registry.cpp
├── include/                  # Header files
│   ├── common.h
│   └── stealth.h
├── templates/
│   └── index.html            # Cyber-Sec Dashboard (Web GUI)
├── c2_server.py              # Server Core
└── README.md                 # Documentation
```

---

## 🔬 Technical Details

### Evasion Techniques

**AMSI Bypass:**
Patches `AmsiScanBuffer` in memory to always return `AMSI_RESULT_NOT_DETECTED`.
```cpp
BYTE patch[] = { 0xB8, 0x57, 0x00, 0x07, 0x80, 0xC3 };
VirtualProtect(pAmsiScanBuffer, sizeof(patch), PAGE_EXECUTE_READWRITE, &oldProtect);
memcpy(pAmsiScanBuffer, patch, sizeof(patch));
```

**Sandbox Detection:**
The agent checks for signs of analysis environments:
- CPU core count (< 2)
- RAM size (< 4GB)
- Disk size (< 60GB)
- Mouse movement analysis
- VM process fingerprinting

---

## 🎓 Educational Value

This project demonstrates advanced concepts in:
- **Windows Internals & API Programming**: Direct interaction with the OS kernel.
- **Offensive Security Techniques**: Understanding how attacks work to build better defenses.
- **Network Protocol Design**: Custom encrypted command structures.
- **Full-Stack Development**: Integrating C++ agents with modern Web C2.
- **Memory Manipulation**: Dynamic patching and hooking.
- **Defense Evasion Methods**: Analyzing AV/EDR behavior.

---

## 🛡️ Detection & Defense

**Detection Methods:**
- Signature-based AV scanning.
- Behavioral analysis (EDR) looking for unhooking or memory patching.
- Network traffic monitoring for C2 heartbeats.
- Memory scanning for injected code.

**Defenses:**
- Enable and update Windows Defender.
- Deploy modern EDR solutions.
- Implement network segmentation and egress filtering.
- specific application whitelisting policies.

---

## ⚠️ Legal Disclaimer

**FOR EDUCATIONAL PURPOSES ONLY**

✅ **Authorized Use:**
- Authorized penetration testing contracts.
- Personal lab environments and VMs.
- Security research and education.
- Internal Red/Blue team training exercises.

❌ **Prohibited:**
- Unauthorized access to systems you do not own.
- Any malicious activities or disruption of services.
- Data theft or illegal surveillance.
- Violation of local, state, or international laws.

**The author, Takhirov Fazliddin (@Fazliddin_Cyber), assumes NO LIABILITY for any misuse of this software. Users are solely responsible for ensuring their activities comply with all applicable laws.**

---

## 📞 Contact

- **Developer:** Takhirov Fazliddin
- **GitHub:** [@Fazliddin_Cyber](https://github.com/Fazliddin_Cyber)
- **Purpose:** Educational Security Research

---

<div align="center">
    <b>⚠️ Use this knowledge to defend, not to attack.</b>
</div>
