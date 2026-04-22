# Quick Start

This guide walks you through configuring RestrictorTray for the first time and verifying that automatic restrictor switching is working.

This assumes you have already completed the:

➡ **[[Installation]]**

---

# Step 1 — Launch RestrictorTray

Run:

RestrictorTray.exe

The main configuration window will appear.

If prompted to select the TOS428 installation folder, complete that step before continuing.

(See: [[Installation]])

---

# Step 2 — Select Your MAME Executable

In the **MAME Configuration** section:

Click:

Browse

Then select:

mame.exe  
or  
mame64.exe

After selecting the executable:

The path will be saved automatically.

For additional configuration options, see:

➡ **[[MAME Setup]]**

---

# Step 3 — Build the MAME Game Database

Click:

Rebuild XML

RestrictorTray will now scan MAME and build a list of known 4-way games.

You will see a **Please Wait** message while this process runs.

This step may take **30–90 seconds** depending on your system.

When complete:

The XML database will be saved automatically.

For troubleshooting XML build issues:

➡ See **[[Troubleshooting]]**

---

# Step 4 — Verify Restrictor Operation

Before launching a game, test communication with the restrictor.

Click:

Test 4-Way

The restrictor should switch to **4-way mode**.

Then click:

Test 8-Way

The restrictor should switch to **8-way mode**.

If both tests work:

✅ RestrictorTray is working correctly

If the restrictor does not move:

➡ See **[[Troubleshooting]]**

---

# Step 5 — Launch a 4-Way Game

Start a known 4-way MAME game such as:

- Pac-Man  
- Donkey Kong  
- Frogger  
- Ms. Pac-Man  

When the game launches:

The restrictor should automatically switch to:

**4-way**

---

# Step 6 — Exit the Game

Close the game.

After the game exits:

The restrictor should return to:

**8-way**

(This is the configured **Global Exit Mode**.)

(See: [[GUI Reference]])

---

# Optional — Run RestrictorTray Automatically

Once configuration is complete, you may want RestrictorTray to run quietly in the background and start automatically when Windows boots.

## Enable Start Minimized

In the **General** section:

Enable:

Start minimized to tray

This allows RestrictorTray to start hidden instead of showing the main window.

Then click:

Hide to Tray

This minimizes the program to the system tray without closing it.

From this point forward:

RestrictorTray will run silently in the background and automatically switch restrictor modes during gameplay.

---

## Start RestrictorTray Automatically with Windows

To ensure RestrictorTray runs every time the computer starts, add it to the Windows Startup folder.

1. Press:

Win + R

2. Type:

shell:startup

3. Press:

Enter

The Windows Startup folder will open.

4. Create a shortcut to:

RestrictorTray.exe

inside this folder.

Now:

RestrictorTray will automatically start each time Windows boots.

When combined with:

Start minimized to tray

the program will launch silently in the background.

---

## Opening RestrictorTray Later

If RestrictorTray is running in the system tray:

Double-click the RestrictorTray icon

to reopen the configuration window.

---

# You're Done!

RestrictorTray is now fully configured.

From this point forward:

- Launch games normally  
- Restrictor switching happens automatically  
- No further setup is required  

---

# Optional — Add Game Overrides (For Supported Systems)

Overrides allow you to manually force specific games to use:

- 4-way  
- 8-way  

Overrides are commonly used for:

- Custom ROMs  
- PC arcade-style games  
- RetroArch titles  
- TeknoParrot games  

See:

➡ **[[Overrides Guide]]**

---