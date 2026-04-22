# COM Configuration

The **COM Configuration** section controls communication between RestrictorTray and the restrictor hardware.

Correct COM configuration is required for the restrictor to function properly.

RestrictorTray recommends assigning the restrictor to:

**COM48**

This helps prevent conflicts with other USB devices.

For first-time setup instructions:

➡ See **[[Installation]]**

---

# Understanding COM Ports

The GRS TOS Switchable 4-to-8-Way Restrictor appears in Windows as a:

**USB Serial Device**

Windows assigns a COM number automatically when the device is connected.

Example:

USB Serial Device (COM5)

RestrictorTray must use the correct COM port to communicate with the restrictor.

---

# COM Port Field

The **COM Port** field specifies which COM port RestrictorTray uses.

Recommended value:

**COM48**

Example:

COM48

If this value does not match the device's assigned COM port:

The restrictor will not respond.

This field is located in:

**COM Configuration section**

(See: [[GUI Reference]])

---

# Check Assigned COM Port

Button:

**Check Assigned COM Port**

This button displays the COM port currently assigned by Windows.

Use this to:

- Identify which COM port Windows assigned  
- Confirm the device is detected  
- Prepare to change the COM port if needed  

Example result:

Current assigned COM port: COM5

Make note of this value before opening Device Manager.

---

# Change Assigned COM Port

Button:

**Change Assigned COM Port**

This button opens:

**Device Manager**

Use this to manually change the assigned COM port to:

**COM48**

Full step-by-step instructions are provided below.

---

# How to Assign COM48 in Device Manager

After clicking:

**Change Assigned COM Port**

Follow these steps:

1. Expand:

**Ports (COM & LPT)**

2. Locate:

The device matching the COM port you noted earlier.

Example:

USB Serial Device (COM5)

3. Right-click the correct device → Properties

4. Open:

**Port Settings tab**

5. Click:

**Advanced**

6. Change:

COM Port Number → **COM48**

7. Click OK

8. Close Device Manager

Return to RestrictorTray.

Confirm:

**COM Port = COM48**

Click:

**Save Settings**

---

# Why COM48 Is Recommended

Using COM48 helps avoid conflicts with:

- Light guns  
- Serial adapters  
- Arduino-based devices  
- Other USB serial devices  

Many arcade systems contain multiple COM devices.

Using a high COM number reduces collision risk.

---

# When to Change the COM Port

You may need to reassign the COM port if:

- The restrictor stops responding  
- A new USB device changes COM assignments  
- Windows assigns a different COM number  
- The restrictor is moved to a different USB port  

After changing USB ports:

Always verify the assigned COM port.

---

# Verifying Communication

After setting the COM port:

Use:

**Test 4-Way**  
**Test 8-Way**

The restrictor should move when each button is pressed.

If the restrictor moves correctly:

✅ Communication is working.

These test buttons are located in:

**Restrictor Test section**

(See: [[GUI Reference]])

---

# Common COM Problems

---

## Restrictor Does Not Move

Possible causes:

- Incorrect COM port  
- Device not connected  
- COM conflict  
- Driver problem  

Fix:

Use:

**Check Assigned COM Port**

Then confirm:

**COM Port field in RestrictorTray matches Windows.**

If needed:

➡ See **[[Troubleshooting]]**

---

## COM48 Not Available

Possible causes:

COM48 already assigned to another device.

Fix:

Choose another unused COM number.

Example:

COM47  
COM46  

Then update:

**COM Port field in RestrictorTray**

(See: [[GUI Reference]])

---

## Device Not Visible in Device Manager

Possible causes:

Device not connected properly.

Fix:

Disconnect and reconnect the USB cable.

Wait for Windows to detect the device.

If problems persist:

➡ See **[[Troubleshooting]]**

---

## COM Port Changes Automatically

Possible causes:

Device connected to a different USB port.

Fix:

Reconnect to the original USB port.

Or:

Reassign the COM port again.

---

# Recommended Best Practices

For reliable operation:

- Always use the same USB port  
- Assign COM48 once  
- Avoid changing USB ports  
- Verify COM settings after hardware changes  

Following these practices helps prevent communication problems.

---

# Next Steps

Continue to:

➡ **[[Troubleshooting]]**

If the restrictor is not responding.

Or:

➡ **[[GUI Reference]]**

For detailed explanations of all GUI controls.

You may also continue to:

- [[Installation]]  
- [[Quick Start]]  
- [[Advanced Configuration]]