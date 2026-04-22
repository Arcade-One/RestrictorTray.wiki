# RestrictorTray

RestrictorTray is a background utility that automatically switches joystick restrictor modes between **4-way** and **8-way** based on the game being launched.

It is designed for arcade cabinets and multi-system environments where different games require different joystick restrictor configurations.

RestrictorTray runs silently in the system tray and automatically detects supported game launches.

---

# Supported Hardware

**GRS TOS Switchable 4-to-8-Way Restrictor**

RestrictorTray communicates directly with the TOS428 command-line utility to control restrictor position.

---

# Supported Systems

RestrictorTray currently supports:

### MAME
- Automatic detection of 4-way games using the MAME XML database  
- Per-game override support  
- Automatic fallback to system default when no override exists  

➡ See: [[MAME Setup]]

---

### RetroArch
- Default 8-way operation  
- Optional per-game 4-way overrides  
- ROM-based detection  

➡ See: [[RetroArch Setup]]

---

### PC Games
- Supports standard Windows `.exe` games  
- Useful for arcade-style PC titles requiring 4-way restrictors  

➡ See: [[PC Games Setup]]

---

### TeknoParrot
- Detects games using TeknoParrot profile XML files  
- Supports per-game overrides  

➡ See: [[TeknoParrot Setup]]

---

# How RestrictorTray Works

RestrictorTray monitors running processes in real time.

When a supported game launches:

1. The game is detected  
2. The game type is identified  
3. The correct restrictor mode is determined  
4. The restrictor is switched automatically  

When the game exits:

- The restrictor returns to the configured exit mode.

All switching is handled automatically with no user interaction required.

---

# Key Features

- Automatic 4-way / 8-way restrictor switching  
- Multi-system support  
- MAME XML-based 4-way detection  
- RetroArch content detection  
- PC game executable detection  
- TeknoParrot profile detection  
- Per-game override system  
- Built-in configuration GUI  
- COM port management tools  
- Restrictor testing controls  
- Runs in system tray  
- Lightweight background operation  

---

# First Time Setup

If this is your first time using RestrictorTray:

➡ Continue to:

**[[Installation]]**

This will walk you through:

- Selecting the TOS428 install folder  
- Configuring COM ports  
- Setting up MAME  
- Running your first test  

---

# Basic Workflow

Typical usage looks like this:

1. Launch RestrictorTray  
2. Configure system paths  
3. Run MAME XML rebuild  
4. Launch games normally  
5. Restrictor switches automatically  

No additional setup is required once configured.

➡ See also: [[Quick Start]]

---

# Configuration Overview

RestrictorTray provides:

- Graphical configuration interface  
- Per-system settings  
- Per-game overrides  
- COM port tools  
- MAME database rebuilding  

All configuration is stored in:

**RestrictorTray.ini**

Advanced users may also review:

➡ [[Advanced Configuration]]

---

# Navigation

Use the links below to continue setup:

- [[Installation]]  
- [[Quick Start]]  
- [[GUI Reference]]  
- [[MAME Setup]]  
- [[RetroArch Setup]]  
- [[PC Games Setup]]  
- [[TeknoParrot Setup]]  
- [[Overrides Guide]]  
- [[COM Configuration]]  
- [[Advanced Configuration]]  
- [[Troubleshooting]]  

---

# Intended Use

RestrictorTray is designed for:

- Arcade cabinets  
- Multi-system arcade setups  
- Frontend-based launch environments  
- Users running mixed 4-way and 8-way games  

Typical frontends include:

- RocketLauncher  
- HyperSpin  
- LaunchBox  
- BigBox  
- AttractMode  
- Other launcher systems  

---

# Performance

RestrictorTray runs continuously in the background using lightweight polling.

Typical CPU usage is extremely low and suitable for long-running arcade systems.

---

# Need Help?

If something isn't working:

➡ Go to:

**[[Troubleshooting]]**

Most setup issues can be resolved quickly using that guide.