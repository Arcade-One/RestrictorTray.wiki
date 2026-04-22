# Advanced Configuration

This page documents advanced RestrictorTray settings that are not fully configurable through the GUI.

Most users will not need to modify these settings.

Only change these values if you understand their purpose.

---

# Important Notes

Before editing the INI file:

1. Close RestrictorTray  
2. Edit RestrictorTray.ini  
3. Save the file  
4. Restart RestrictorTray  

Incorrect settings may prevent proper operation.

---

# General Settings

These settings control global behavior.

---

## PollInterval

Section:

[General]

Default:

250

Description:

Controls how often RestrictorTray checks for new processes.

Value is measured in:

Milliseconds

Recommended:

250

Lower Values:

Faster detection  
Slightly higher CPU usage  

Higher Values:

Slower detection  
Lower CPU usage  

Safe to Change:

Yes

Typical Range:

100–500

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
- Errors  
- System activity  

Recommended:

true

Safe to Change:

Yes

Set to false only if:

You do not need logging.

---

## AppStartupMode

Section:

[General]

Default:

8

Description:

Sets the restrictor mode when:

RestrictorTray starts.

Recommended:

8

Typical Values:

4 = 4-way  
8 = 8-way  

Safe to Change:

Yes

---

## GlobalExitMode

Section:

[General]

Default:

8

Description:

Sets the restrictor mode when:

All tracked games have exited.

Recommended:

8

Safe to Change:

Yes

---

# TOS428 Settings

These settings control communication with the restrictor hardware.

---

## Enabled

Section:

[TOS428]

Default:

true

Description:

Enables hardware communication.

Recommended:

true

Set to false only if:

Running without hardware.

---

## InstallDir

Section:

[TOS428]

Description:

Folder where the TOS428 utilities are installed.

Example:

C:\Program Files (x86)\tos428cl\

This value is normally set automatically.

Safe to Change:

Yes

---

## CLPath

Section:

[TOS428]

Description:

Path to:

tos428cl.exe

Used for:

Command-line restrictor control.

Normally configured automatically.

Safe to Change:

Yes

---

## CSPath

Section:

[TOS428]

Description:

Path to:

tos428cs.exe

Used for:

Silent restrictor control.

Normally configured automatically.

Safe to Change:

Yes

---

## COMPort

Section:

[TOS428]

Example:

COM48

Description:

Specifies which Windows COM port is used by the restrictor.

Recommended:

COM48

Must match:

Windows Device Manager setting.

Safe to Change:

Yes

See:

➡ [COM Configuration](COM-Configuration)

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

Most users should not change this.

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

tos428cs.exe

instead of:

tos428cl.exe

Silent mode prevents:

Command windows appearing.

Recommended:

true

Safe to Change:

Yes

---

# MAME Settings

These settings control MAME detection.

---

## ProcessNames

Section:

[MAME]

Default:

mame.exe,mame64.exe

Description:

Defines which MAME executables are detected.

Modify only if:

Using custom MAME builds.

Example:

arcademame.exe

Safe to Change:

Yes (advanced users)

---

## IgnoreFlags

Section:

[MAME]

Description:

Specifies MAME command-line flags that should be ignored.

Used during:

XML rebuild detection.

Do not modify unless necessary.

Safe to Change:

No

---

## DefaultMode

Section:

[MAME]

Default:

8

Description:

Sets the default restrictor mode for:

All MAME games.

Exceptions:

Games listed in:

[MAME_Overrides]  
[MAME_FourWay]

Recommended:

8

Safe to Change:

Yes

---

## MameExe

Section:

[MAME]

Description:

Path to:

mame.exe or mame64.exe

Used for:

XML database rebuilding.

Normally set automatically when:

Selecting MAME executable in GUI.

Safe to Change:

Yes

---

# RetroArch Settings

---

## Enabled

Section:

[RetroArch]

Default:

true

Description:

Enables RetroArch detection.

Safe to Change:

Yes

---

## ProcessNames

Section:

[RetroArch]

Default:

retroarch.exe

Modify only if:

Using custom RetroArch builds.

Safe to Change:

Yes

---

## DefaultMode

Section:

[RetroArch]

Default:

8

Description:

Sets default restrictor mode for:

RetroArch games.

Recommended:

8

Safe to Change:

Yes

---

# PC Games Settings

---

## Enabled

Section:

[PCGames]

Default:

true

Description:

Enables PC game detection.

Safe to Change:

Yes

---

## ProcessNames

Section:

[PCGames]

Default:

(blank)

Usually not required.

Overrides determine behavior.

Safe to Change:

No

---

## DefaultMode

Section:

[PCGames]

Default:

8

Description:

Default restrictor mode for:

PC games.

Safe to Change:

Yes

---

# TeknoParrot Settings

---

## Enabled

Section:

[TeknoParrot]

Default:

true

Description:

Enables TeknoParrot detection.

Safe to Change:

Yes

---

## ProcessNames

Section:

[TeknoParrot]

Default:

TeknoParrotUi.exe

Do not change unless:

Using custom builds.

Safe to Change:

No

---

## DefaultMode

Section:

[TeknoParrot]

Default:

8

Description:

Default restrictor mode for:

TeknoParrot games.

Safe to Change:

Yes

---

# Override Sections

These sections store user-created overrides.

Normally edited through:

GUI only.

Do not edit manually unless necessary.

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

➡ [MAME Setup](MAME-Setup)

---

# When Should You Edit the INI?

You may need to modify settings if:

- Using custom emulator names  
- Adjusting performance  
- Troubleshooting detection  
- Changing default system behavior  

Most users:

Should not need to modify this file.

---

# Next Steps

Return to:

➡ [GUI Reference](GUI-Reference)

Or:

➡ [Troubleshooting](Troubleshooting)