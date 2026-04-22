# Installation

This guide walks you through installing and configuring RestrictorTray for the first time.

Follow each step carefully to ensure proper restrictor operation.

---

# Requirements

Before installing RestrictorTray, make sure you have:

- Windows 10 or later
- GRS TOS Switchable 4-to-8-Way Restrictor
- Available USB port
- Administrator access to Windows

---

# Step 1 — Install the TOS428 Command Line Utility

RestrictorTray communicates with the restrictor using the official GRS command-line utility.

Download it here:

https://thunderjoystick.com/products/GRS-TOS/tos428cl_setup.zip

After downloading:

1. Extract the ZIP file
2. Run the installer
3. Install to the default location:

C:\Program Files (x86)\tos428cl\

This location is recommended.

---

# Step 2 — Connect the Restrictor

1. Connect the **GRS TOS Switchable 4-to-8-Way Restrictor** to your PC
2. Windows will automatically install drivers
3. Wait until installation completes

---

# Step 3 — Assign COM48 (Recommended)

RestrictorTray recommends assigning the restrictor to:

**COM48**

This helps prevent conflicts with other USB devices.

## To change the COM port:

1. Open RestrictorTray
2. Go to:

**COM Configuration**

3. Click:

**Change Assigned COM Port**

This will open Device Manager.

---

## In Device Manager:

1. Expand:

**Ports (COM & LPT)**

2. Locate:

USB Serial Device (COMx)

3. Right-click → Properties  
4. Go to:

**Port Settings → Advanced**

5. Change:

COM Port Number → COM48

6. Click OK  
7. Close Device Manager

---

# Step 4 — First Launch Setup

When RestrictorTray runs for the first time:

You will see:

First launch detected.  
Please select the folder where you installed the TOS428 command line utility.

Click:

**Browse**

Then select:

C:\Program Files (x86)\tos428cl\

RestrictorTray will automatically configure:

- tos428cl.exe
- tos428cs.exe

No manual editing required.

---

# Step 5 — Verify Communication

After setup:

Open RestrictorTray.

Use:

**Test 4-Way**  
**Test 8-Way**

The restrictor should physically switch positions.

If it does:

✅ Installation successful

---

# Step 6 — Set COM Port in RestrictorTray

Confirm:

COM Port = COM48

Inside:

**COM Configuration**

If COM48 is not selected:

Enter:

COM48

Click:

**Save Settings**

---

# Administrator Permissions

Some frontends run as administrator.

If your frontend runs elevated:

RestrictorTray must also run elevated.

To fix:

Right-click:

RestrictorTray.exe

Select:

Run as administrator

Or:

Set permanent administrator mode in Properties.

---

# Recommended Folder Layout

Example setup:

D:\Arcade\
├── Utilities\
│   └── RestrictorTray\
│       ├── RestrictorTray.exe  
│       ├── RestrictorTray.ini  
│  
├── Emulators\
│   └── MAME\
│  
├── Games\

Keeping utilities separate helps organization.

---

# Next Step

Continue to:

➡ **Quick Start**

This will guide you through:

- Configuring MAME
- Rebuilding the XML database
- Running your first automatic switch