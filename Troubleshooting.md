# Troubleshooting

This page helps diagnose and resolve common RestrictorTray issues.

If something is not working as expected, start here.

Most problems are caused by:

- Incorrect COM configuration  
- Missing overrides  
- MAME XML not built  
- Incorrect file selection  

---

# Restrictor Does Not Move

If pressing:

Test 4-Way  
Test 8-Way  

does not move the restrictor:

Check the following.

---

## Check COM Port Configuration

Go to:

**COM Configuration**

Click:

**Check Assigned COM Port**

Confirm:

COM Port field in RestrictorTray matches Windows.

If not:

Assign **COM48** in Device Manager.

See:

➡ **[[COM Configuration]]**

---

## Verify TOS428 Installation Folder

Go to:

**General section**

(See: [[GUI Reference]])

Confirm:

**TOS428 Installation Folder** points to:

tos428cl.exe  
tos428cs.exe  

Typical location:

C:\Program Files (x86)\tos428cl\

If incorrect:

Click:

Browse

Select the correct folder.

See:

➡ **[[Installation]]**

---

## Verify Device Connection

Check:

- USB cable connected  
- Device powered  
- Windows detected the device  

You should see:

USB Serial Device (COMx)

in Device Manager.

---

# MAME Games Do Not Switch to 4-Way

If known 4-way games do not switch correctly:

Check the following.

---

## XML Database Not Built

Go to:

**MAME section**

Click:

**Rebuild XML**

Wait for the rebuild to complete.

This step is required after:

- First setup  
- Updating MAME  
- Changing MAME versions  

See:

➡ **[[MAME Setup]]**

---

## Incorrect MAME Executable Selected

Verify:

Correct mame.exe or mame64.exe selected.

If unsure:

Click:

Browse

Select the correct executable again.

Then:

Rebuild XML.

See:

➡ **[[MAME Setup]]**

---

## ROM Not Recognized

Possible causes:

- Using non-standard ROM  
- Using renamed ROM  
- ROM not included in MAME database  

Fix:

Add a manual override.

See:

➡ **[[Overrides Guide]]**

---

# RetroArch Games Do Not Switch

RetroArch uses overrides.

If switching does not occur:

Check:

---

## Override Not Created

Most RetroArch games default to:

**8-way**

Create an override for:

4-way games.

See:

➡ **[[RetroArch Setup]]**

---

## Incorrect ROM Selected

Verify:

Correct ROM file used when creating the override.

If unsure:

Delete and recreate the override.

See:

➡ **[[Overrides Guide]]**

---

# PC Games Do Not Switch

If PC games do not trigger switching:

Check the following.

---

## Wrong Executable Selected

Some games contain multiple executables.

Always select:

The main game executable.

Not:

Launchers  
Tools  
Updaters  

If unsure:

Launch the game and check:

**RestrictorTray.log**

This will show:

The actual executable used.

See:

➡ **[[PC Games Setup]]**

---

## Shortcut Used Instead of Executable

Always select:

.exe file

Not:

.lnk shortcut

Shortcuts will not work.

See:

➡ **[[PC Games Setup]]**

---

# TeknoParrot Games Do Not Switch

TeknoParrot uses profile detection.

If switching does not occur:

Check:

---

## Incorrect Profile Selected

Always select:

Profile XML file.

Example:

PacmanChomp.xml

Not:

Executable file.

See:

➡ **[[TeknoParrot Setup]]**

---

## Profile Name Does Not Match

Verify:

Correct profile file used.

If unsure:

Launch the game and check:

**RestrictorTray.log**

This will show:

The profile name detected.

See:

➡ **[[TeknoParrot Setup]]**

---

# Restrictor Stays in 4-Way Mode

If the restrictor does not return to 8-way after closing a game:

Check:

---

## Global Exit Mode Incorrect

Go to:

**General section**

(See: [[GUI Reference]])

Verify:

**Global Exit Mode = 8-way**

Recommended value:

**8-way**

---

## Game Still Running in Background

Some games leave processes running.

Check:

**Task Manager**

Confirm:

Game process has fully exited.

---

# XML Rebuild Takes Too Long

Typical rebuild time:

**30–90 seconds**

Longer times may indicate:

- Slow storage device  
- Very large MAME installation  

This is normal during first setup.

See:

➡ **[[MAME Setup]]**

---

# COM48 Not Available

If COM48 cannot be selected:

Possible cause:

Another device is using COM48.

Fix:

Choose:

Another unused COM number.

Example:

COM47  
COM46  

Then:

Update **COM Port field** in RestrictorTray.

See:

➡ **[[COM Configuration]]**

---

# Device Not Detected in Windows

If no COM device appears:

Possible causes:

- USB cable disconnected  
- Driver issue  
- Hardware problem  

Fix:

Reconnect the device.

Wait for Windows detection.

Then:

Check Device Manager again.

See:

➡ **[[COM Configuration]]**

---

# Restrictor Works Manually But Not Automatically

If:

Test buttons work  
but automatic switching does not

Check:

---

## Poll Interval Too High

Go to:

**General section**

Verify:

Poll Interval = **250**

Recommended value:

**250**

Large values may delay detection.

See:

➡ **[[GUI Reference]]**

---

## Overrides Missing

Verify:

Override exists for the game.

If missing:

Create one.

See:

➡ **[[Overrides Guide]]**

---

# Log File Shows Errors

RestrictorTray creates a log file:

RestrictorTray.log

This file contains:

- Launch detection  
- Mode switching  
- Errors  

Check the log if:

Unexpected behavior occurs.

The log helps identify:

- Wrong executable  
- Wrong profile  
- Detection failures  

See:

➡ **[[Advanced Configuration]]**

---

# Still Having Problems?

If the issue persists:

Try the following:

1. Restart RestrictorTray  
2. Reconnect the restrictor  
3. Rebuild the MAME XML  
4. Verify COM configuration  

Most issues are resolved using these steps.

If problems continue:

➡ See **[[Advanced Configuration]]**

---

# Next Steps

Return to:

➡ **[[Quick Start]]**

To verify configuration.

Or:

➡ **[[GUI Reference]]**

For detailed explanations of all settings.

You may also continue to:

- [[MAME Setup]]  
- [[Overrides Guide]]  
- [[COM Configuration]]