# MAME Setup

This guide explains how RestrictorTray integrates with MAME and how automatic 4-way detection works.

RestrictorTray uses the MAME XML database to identify which games require 4-way restrictor mode.

---

# Selecting the MAME Executable

RestrictorTray requires access to your MAME executable.

In the **MAME** section:

Click:

Browse

Then select:

mame.exe  
or  
mame64.exe

After selecting the executable:

- The path is saved automatically  
- The executable is used to build the 4-way game database  

You only need to select the MAME executable once.

If you have not completed initial setup:

➡ See **[[Quick Start]]**

---

# Building the MAME 4-Way Database

RestrictorTray uses the MAME XML output to build a list of known 4-way games.

To build the database:

Click:

Rebuild XML

RestrictorTray will:

1. Run MAME with the `-listxml` command  
2. Scan all supported games  
3. Identify games that use 4-way joysticks  
4. Save the results internally  

During this process:

A **Please Wait** message will appear.

Typical rebuild time:

30–90 seconds

This depends on:

- CPU speed  
- MAME version  
- Number of supported games  

If rebuilding fails:

➡ See **[[Troubleshooting]]**

---

# What the XML Database Contains

The database stores:

- All known 4-way MAME games  
- Game names (ROM names)  
- Required restrictor mode  

Most MAME games use:

**8-way mode**

Only specific games use:

**4-way mode**

Examples of common 4-way games:

- Pac-Man  
- Ms. Pac-Man  
- Donkey Kong  
- Frogger  
- Dig Dug  

These games require strict directional movement and benefit from 4-way restrictors.

---

# When to Rebuild the XML Database

You should rebuild the XML database:

- After updating MAME  
- After switching to a different MAME version  
- If 4-way detection stops working  
- After replacing your MAME executable  

You do NOT need to rebuild XML:

- After normal gameplay  
- After restarting RestrictorTray  
- After adding overrides  

---

# How Automatic Detection Works

When a MAME game launches:

RestrictorTray reads the ROM name from the command line.

Example:

mame64.exe pacman

RestrictorTray then:

1. Looks up the ROM name  
2. Checks if it exists in the 4-way database  
3. Sets the restrictor accordingly  

If the ROM is:

Found in the database → **4-way**  
Not found → Uses the **MAME Default Mode** (normally 8-way)

Overrides always take priority over automatic detection.

For override configuration:

➡ See **[[Overrides Guide]]**

---

# MAME Default Mode

MAME uses its own default restrictor mode when a game is not listed as a 4-way title.

Typical value:

**8-way**

Recommended value:

**8-way**

This ensures compatibility with most arcade games.

Overrides can change behavior for specific titles.

This value is configurable in:

**RestrictorTray.ini**

See:

➡ **[[Advanced Configuration]]**

---

# Understanding MAME ROM Names

RestrictorTray identifies games using:

**ROM names**

Not game titles.

Example:

Pac-Man (USA)

ROM name:

pacman

This distinction is important when working with overrides.

For override instructions:

➡ See **[[Overrides Guide]]**

---

# Using Overrides with MAME

Overrides allow you to manually force restrictor behavior.

Common uses:

- ROM hacks  
- Custom builds  
- Homebrew games  
- Special configurations  

Overrides take priority over:

- Automatic detection  
- Default mode  

See:

➡ **[[Overrides Guide]]**

---

# Where the MAME Database Is Stored

RestrictorTray stores the 4-way database internally.

It is saved automatically after:

Rebuild XML

You do not need to manage this file manually.

---

# Troubleshooting MAME Detection

If automatic switching does not work:

Check the following:

---

## XML Rebuild Fails

Possible causes:

- Incorrect MAME path  
- Missing MAME executable  
- MAME version mismatch  

Fix:

Re-select the MAME executable and rebuild XML.

➡ See **[[Troubleshooting]]**

---

## 4-Way Game Not Switching

Possible causes:

- XML database outdated  
- ROM name mismatch  
- Override conflict  

Fix:

Rebuild XML.

Or:

➡ See **[[Overrides Guide]]**

---

## Wrong Mode After Game Exit

Possible causes:

- Exit mode setting incorrect  

Fix:

Verify:

**Global Exit Mode = 8-way**

This setting is found in:

**General section**

See:

➡ **[[GUI Reference]]**

---

# Performance Notes

The MAME database is loaded once at startup.

After loading:

Game detection is extremely fast.

RestrictorTray performance impact is minimal.

For performance tuning:

➡ See **[[GUI Reference]]**

---

# Next Steps

Continue to:

➡ **[[Overrides Guide]]**

To configure custom behavior for individual games.

Or:

➡ **[[RetroArch Setup]]**

To configure support for additional systems.

You may also continue to:

- [[PC Games Setup]]  
- [[TeknoParrot Setup]]  
- [[GUI Reference]]