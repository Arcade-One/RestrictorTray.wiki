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

---

### RetroArch
- Default 8-way operation  
- Optional per-game 4-way overrides  
- ROM-based detection  

---

### PC Games
- Supports standard Windows `.exe` games  
- Useful for arcade-style PC titles requiring 4-way restrictors  

---

### TeknoParrot
- Detects games using TeknoParrot profile XML files  
- Supports per-game overrides  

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

# Need Help?

If something isn't working:

➡ Go to:

**[[Troubleshooting]]**

Most setup issues can be resolved quickly using that guide.