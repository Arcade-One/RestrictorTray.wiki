# Installation

This guide walks you through installing and configuring RestrictorTray for the first time.

Follow each step carefully to ensure proper restrictor operation.

---

# Requirements

Before installing RestrictorTray, make sure you have:

- Windows 10 or later  
- GRS TOS Switchable 4-to-8-Way Restrictor  
- TOS428 Command Line Utility  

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

# Step 3 — First Launch Setup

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

# Step 4 — Confirm COM Port in RestrictorTray

Open RestrictorTray.

Go to:

**COM Configuration**

(See: [[COM Configuration]])

Click:

**Check Assigned COM Port**

This will display the COM port currently assigned by Windows.

Make note of this COM number — you will use it to identify the correct device in Device Manager.

---

# Step 5 — Assign COM48 in Device Manager (Recommended)

RestrictorTray recommends assigning the restrictor to:

**COM48**

This helps prevent conflicts with other USB devices.

Click:

**Change Assigned COM Port**

This will open Device Manager.

---

## In Device Manager:

1. Expand:

**Ports (COM & LPT)**

2. Locate the device matching the COM port you noted in Step 4  
   (Example: USB Serial Device (COM5))

3. Right-click the correct device → Properties  

4. Go to:

**Port Settings → Advanced**

5. Change:

COM Port Number → COM48

6. Click OK  

7. Close Device Manager  

---

# Step 6 — Set COM Port in RestrictorTray

Return to RestrictorTray.

Confirm:

COM Port = COM48

Inside:

**COM Configuration**

(See: [[COM Configuration]])

If COM48 is not selected:

Enter:

COM48

Click:

**Save Settings**

---

# Step 7 — Verify Communication

After setup:

Open RestrictorTray.

Use:

**Test 4-Way**  
**Test 8-Way**

The restrictor should physically switch positions.

If it does:

✅ Installation successful

If it does not:

➡ See: [[Troubleshooting]]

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

# Next Step

Continue to:

➡ **[[Quick Start]]**

This will guide you through:

- Configuring MAME  
- Rebuilding the XML database  
- Running your first automatic switch  

After Quick Start, you may continue to:

- [[GUI Reference]]  
- [[MAME Setup]]  
- [[RetroArch Setup]]  
- [[PC Games Setup]]  
- [[TeknoParrot Setup]]