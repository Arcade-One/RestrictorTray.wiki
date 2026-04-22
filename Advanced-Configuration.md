# Advanced Configuration

This page documents advanced RestrictorTray settings that are not available through the GUI.

Most users will never need to modify these settings.

Only change these values if you understand their purpose.

---

# Before Editing the INI

Always:

1. Close RestrictorTray  
2. Edit RestrictorTray.ini  
3. Save changes  
4. Restart RestrictorTray  

Incorrect settings may prevent RestrictorTray from working properly.

For general configuration options:

➡ See **[[GUI Reference]]**

---

# Logging Settings

These settings control logging behavior.

---

## LogEnabled

Section:

[General]

Default:

true

Description:

Enables logging to:

RestrictorTray.log

Logging records:

- Game launches  
- Mode changes  
- Detected processes  
- Errors  

Recommended:

true

Disable only if:

You do not need logs.

Safe to Change:

Yes

Logging is useful when troubleshooting issues.

➡ See **[[Troubleshooting]]**

---

# TOS428 Advanced Settings

These control how RestrictorTray communicates with the restrictor hardware.

---

## RestrictorTarget

Section:

[TOS428]

Default:

all

Description:

Specifies which restrictor to control.

Typical Values:

all

Most users:

Should never change this value.

Safe to Change:

No (leave default)

---

## UseSilentExe

Section:

[TOS428]

Default:

true

Description:

Controls whether RestrictorTray uses:

tos428cs.exe (silent mode)

instead of:

tos428cl.exe

Silent mode prevents command windows from appearing.

Recommended:

true

Set to false only if:

You are troubleshooting command-line behavior.

Safe to Change:

Yes

---

# MAME Advanced Settings

These settings control how MAME processes are detected.

---

## ProcessNames

Section:

[MAME]

Default:

mame.exe,mame64.exe

Description:

Specifies which MAME executables RestrictorTray monitors.

Modify only if:

Using a custom MAME build.

Example:

arcademame.exe

Safe to Change:

Yes (advanced users)

For standard setup:

➡ See **[[MAME Setup]]**

---

## IgnoreFlags

Section:

[MAME]

Example:

-listxml,-help,-h,-validate,-verifyroms,-verifysets,-showusage

Description:

Specifies MAME command-line flags that should be ignored.

Used during:

XML rebuild detection.

Changing this incorrectly may break XML rebuilding.

Safe to Change:

No (leave default)

---

# RetroArch Advanced Settings

---

## ProcessNames

Section:

[RetroArch]

Default:

retroarch.exe

Description:

Specifies which RetroArch executables are detected.

Modify only if:

Using a renamed or custom RetroArch executable.

Safe to Change:

Yes (advanced users)

See:

➡ **[[RetroArch Setup]]**

---

## Enabled

Section:

[RetroArch]

Default:

true

Description:

Enables or disables RetroArch detection.

Set to false if:

You do not use RetroArch.

Safe to Change:

Yes

---

# PC Games Advanced Settings

---

## Enabled

Section:

[PCGames]

Default:

true

Description:

Enables PC game detection.

Set to false if:

You do not use PC-based games.

Safe to Change:

Yes

See:

➡ **[[PC Games Setup]]**

---

## ProcessNames

Section:

[PCGames]

Default:

(blank)

Description:

Normally not required.

Overrides determine detection behavior.

Do not modify unless necessary.

Safe to Change:

No

---

# TeknoParrot Advanced Settings

---

## Enabled

Section:

[TeknoParrot]

Default:

true

Description:

Enables TeknoParrot detection.

Set to false if:

You do not use TeknoParrot.

Safe to Change:

Yes

See:

➡ **[[TeknoParrot Setup]]**

---

## ProcessNames

Section:

[TeknoParrot]

Default:

TeknoParrotUi.exe

Description:

Specifies which TeknoParrot executable is monitored.

Modify only if:

Using a custom build.

Safe to Change:

No

---

# System Default Modes

Each supported system defines a default restrictor mode.

This mode is used when:

- A game launches  
- No override exists for that game  

Overrides always take priority over default modes.

⚠️ Most users should NOT change DefaultMode settings.

Changing DefaultMode to 4-way may cause incorrect behavior in many games.

Use overrides instead when possible.

See:

➡ **[[Overrides Guide]]**

---

## MAME DefaultMode

Section:

[MAME]

Default:

8

Description:

Sets the default restrictor mode for:

All MAME games.

Exceptions:

Games listed in:

[MAME_FourWay]  
[MAME_Overrides]

Recommended:

8

Safe to Change:

Yes

Example:

DefaultMode=8

---

## RetroArch DefaultMode

Section:

[RetroArch]

Default:

8

Description:

Sets the default restrictor mode for:

All RetroArch games.

Most console games:

Use 8-way controls.

Overrides are typically used only for:

Pac-Man style games.

Recommended:

8

Safe to Change:

Yes

See:

➡ **[[RetroArch Setup]]**

---

## PCGames DefaultMode

Section:

[PCGames]

Default:

8

Description:

Sets the default restrictor mode for:

PC-based games.

Most PC games:

Use 8-way controls.

Recommended:

8

Safe to Change:

Yes

See:

➡ **[[PC Games Setup]]**

---

## TeknoParrot DefaultMode

Section:

[TeknoParrot]

Default:

8

Description:

Sets the default restrictor mode for:

TeknoParrot games.

Overrides should be used for:

Specific 4-way titles.

Recommended:

8

Safe to Change:

Yes

See:

➡ **[[TeknoParrot Setup]]**

---

# Override Sections (Reference Only)

These sections store overrides created through the GUI.

Do not edit manually unless necessary.

See:

➡ **[[Overrides Guide]]**

---

## MAME_Overrides

Stores:

Manual MAME overrides.

Example:

pacman=4|Pac-Man

---

## RetroArch_Overrides

Stores:

RetroArch overrides.

Example:

pacman=4|Pac-Man (USA).nes

---

## PCGames_Overrides

Stores:

PC game overrides.

Example:

pacmanmuseum=4|Pac-ManMuseum+.exe

---

## TeknoParrot_Overrides

Stores:

TeknoParrot profile overrides.

Example:

pacmanchomp=4|PacmanChomp.xml

---

# MAME_FourWay Section

This section contains:

Automatically generated 4-way game list.

Generated by:

Rebuild XML

Do not edit manually.

Rebuild instead.

See:

➡ **[[MAME Setup]]**

---

# When Should You Edit the INI?

You may need to modify advanced settings if:

- Using custom emulator executables  
- Troubleshooting detection  
- Disabling unused systems  
- Debugging behavior  

Most users:

Should never need to modify this file.

If troubleshooting:

➡ See **[[Troubleshooting]]**

---

# Next Steps

Return to:

➡ **[[GUI Reference]]**

Or:

➡ **[[Troubleshooting]]**

You may also continue to:

- [[Overrides Guide]]  
- [[MAME Setup]]  
- [[RetroArch Setup]]  
- [[PC Games Setup]]  
- [[TeknoParrot Setup]]