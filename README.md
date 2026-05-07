# AVAS
## Real-Time Detection of USB Rubber Ducky Attacks 
## via Behavioral Keystroke Analysis

A lightweight, real-time security tool that detects and 
blocks USB HID-based keystroke injection attacks using 
behavioral analysis — without relying on antivirus software.

---
## 📄 Published Research Paper

This project is backed by a peer-reviewed publication:

**"Real-Time Detection of USB Rubber Ducky Attacks Using 
Behavioral Keystroke Analysis"**

Published in: International Journal of Recent Advances 
in Engineering and Technology (IJRAET)

🔗 [Read the Paper](https://journals.mriindia.com/index.php/ijraet/article/view/1658)

## The Problem

The USB Rubber Ducky disguises itself as a standard flash 
drive but functions as a keyboard, injecting malicious 
commands at superhuman speeds. These attacks are:

- **File-less** — nothing is written to disk initially
- **AV-bypassing** — OS inherently trusts HID devices
- **Instant** — entire attack executes in seconds
- **Invisible** — looks like a normal USB to the system

Traditional antivirus and endpoint security solutions 
cannot detect these attacks because the device is 
recognized as a legitimate keyboard.

---

## How AVAS Works

AVAS monitors keystroke timing patterns in real-time 
using behavioral analysis:

- Humans type at **200–400ms** average between keystrokes
- Rubber Ducky attacks type at **< 30ms** between keystrokes
- AVAS tracks a rolling average of the last 25 keystrokes
- When machine-speed input is detected → protection triggers

Upon detection the system:
- Generates real-time alerts
- Maintains detailed attack logs
- Optionally disables suspicious input

---

## Protection Policies

| Policy | Behaviour |
|--------|-----------|
| **Paranoid** | Locks keyboard until correct password entered |
| **Normal** | Temporarily blocks all keyboard input |
| **Sneaky** | Silently drops keys to break the attack |
| **LogOnly** | Logs the attack without blocking |

---

## Tech Stack
Python · keyboard · pywin32 · tkinter

---

## How to Run

1. Install dependencies: pip install -r requirements.txt
2. Configure your policy in `AVAS.conf`:
policy = "normal"     # paranoid / normal / sneaky / logonly
threshold = 30        # ms — lower means faster detection
password = "yourpass" # used in paranoid mode only
3. Run the tool:
---

## Detection Logic

- Maintains rolling array of last `n` keystroke intervals
- Calculates real-time average typing speed
- If average falls below threshold → attack flagged
- Blacklist support for specific windows/applications
- All parameters fully configurable via `AVAS.conf`

---

## Why This Matters

> "HID-based attacks exploit the inherent trust of 
> operating systems in keyboard devices, making them 
> invisible to traditional endpoint security solutions."

This tool provides a lightweight, cost-effective layer 
of defense specifically targeting HID-based cyberattacks 
— a gap not covered by standard antivirus software.

---
---

## Status
- ✅ Core behavioral detection engine complete
- ✅ All 4 protection policies implemented  
- ✅ Real-time keystroke timing analysis
- ✅ Attack logging system
- ✅ Configurable via AVAS.conf
- 🚧 GUI improvements in progress
- 🚧 USB device auto-disable feature in progress