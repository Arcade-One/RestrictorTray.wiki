# GUI Reference

This page explains all settings and controls available in the RestrictorTray graphical interface.

Each section below matches the layout of the RestrictorTray window.

---

# General

The **General** section contains global behavior settings that control how RestrictorTray operates.

---

## Start minimized to tray

When enabled:

RestrictorTray starts hidden in the system tray instead of opening the main window.

Recommended usage:

Enable this after setup so RestrictorTray runs silently during normal operation.

Often used together with:

Run at Windows startup

---

## Run at Windows startup

When enabled:

RestrictorTray will automatically launch when Windows starts.

This option creates a shortcut in the Windows Startup folder.

Recommended usage:

Enable this option after completing configuration so RestrictorTray runs automatically in the background.

Works best when combined with:

Start minimized to tray

This allows RestrictorTray to start silently without opening the main window.

---

## Poll Interval

Controls how often RestrictorTray checks for newly launched games.

Value is measured in:

milliseconds (ms)

Default value:

250

Recommended value:

250

Lower values:

- Detect games slightly faster  
- Use slightly more CPU  

Higher values:

- Reduce CPU usage  
- Slightly delay detection  

Most users should leave this at:

250

Performance impact at the default setting is extremely low.

For more performance-related information:

➡ See **[[Troubleshooting]]**

---

## App Startup Mode

Defines the restrictor position when RestrictorTray starts.

Typical setting:

8-way

Recommended value:

8-way

This ensures your joystick starts in a safe, unrestricted position.

---

## Global Exit Mode

Defines the restrictor position after a game closes.

Typical setting:

8-way

Recommended value:

8-way

This prevents the restrictor from remaining in 4-way mode after exiting a game.

---

## TOS428 Installation Folder

Displays the folder containing:

tos428cl.exe  
tos428cs.exe  

This folder is normally:

C:\Program Files (x86)\tos428cl\

Use the **Browse** button if:

- You moved the TOS utility  
- The path needs correction  

For installation help:

➡ See **[[Installation]]**

---

# MAME

The **MAME** section configures automatic detection of 4-way games.

---

## MAME Executable (Browse)

Allows you to select:

mame.exe  
or  
mame64.exe  

This path is used to:

- Build the MAME game database  
- Identify supported games  

The selected path is saved automatically.

For full setup instructions:

➡ See **[[MAME Setup]]**

---

## Rebuild XML

Builds the internal list of known 4-way MAME games.

This is done using:

MAME -listxml

When clicked:

A **Please Wait** message appears while processing.

Typical rebuild time:

30–90 seconds

You should rebuild the XML:

- After updating MAME  
- After changing MAME versions  
- If detection problems occur  

If rebuild fails:

➡ See **[[Troubleshooting]]**

---

# Overrides

The **Overrides** section allows manual control of restrictor behavior for specific games.

Overrides take priority over automatic detection.

---

## Override Type

Dropdown menu used to select which system the override applies to.

Available types:

- MAME  
- RetroArch  
- PC Games  
- TeknoParrot  

Select the appropriate system before adding an override.

For full override instructions:

➡ See **[[Overrides Guide]]**

---

## Add Override

Opens a file picker that allows you to select a game.

After selecting a file:

- The override is created automatically  
- The game is added to the override list  
- Changes are saved automatically  

Overrides can be used to:

- Force 4-way mode  
- Force 8-way mode  
- Support custom games  
- Support unsupported titles  

Supported system setup:

- [[MAME Setup]]  
- [[RetroArch Setup]]  
- [[PC Games Setup]]  
- [[TeknoParrot Setup]]

---

## Remove Override

Removes the selected override from the list.

Use this if:

- A game was added by mistake  
- A game no longer needs custom behavior  

Changes are saved automatically.

---

# COM Configuration

The **COM Configuration** section controls communication with the restrictor hardware.

---

## COM Port

Specifies the COM port used to communicate with the restrictor.

Recommended value:

COM48

This helps prevent conflicts with other USB devices.

For full configuration steps:

➡ See **[[COM Configuration]]**

---

## Check Assigned COM Port

Displays the COM port currently assigned by Windows.

Use this to:

Identify the correct device before changing its COM number.

This is especially useful when multiple COM devices exist.

---

## Change Assigned COM Port

Opens:

Device Manager

Use this to manually assign:

COM48

This ensures consistent communication with the restrictor.

Detailed instructions:

➡ See **[[COM Configuration]]**

---

# Restrictor Test

The **Restrictor Test** section allows manual testing of restrictor movement.

Use this to verify hardware communication.

---

## Test 4-Way

Switches the restrictor to:

4-way mode

Use this to:

Confirm the restrictor moves correctly.

---

## Test 8-Way

Switches the restrictor to:

8-way mode

Use this to:

Confirm the restrictor returns correctly.

If movement fails:

➡ See **[[Troubleshooting]]**

---

# Status (Bottom Area)

The **Status** section displays real-time information.

It shows:

- Current activity messages  
- XML rebuild progress  
- Device communication results  
- Error messages  

This section is useful when:

- Troubleshooting problems  
- Verifying configuration  
- Monitoring rebuild progress  

For interpreting errors:

➡ See **[[Troubleshooting]]**

---

# Window Controls

These controls affect how the program behaves when minimized or closed.

---

## Hide to Tray

Minimizes the window to the system tray.

RestrictorTray continues running.

Automatic switching remains active.

Use this when:

You want the program to run silently in the background.

---

## Pressing the X Button

Closes the program completely.

RestrictorTray stops running.

Automatic switching stops.

Use this when:

You want to fully exit the application.

---

## System Tray Icon

While running:

RestrictorTray appears as an icon in the system tray.

Double-click the tray icon to:

Reopen the main window.

---