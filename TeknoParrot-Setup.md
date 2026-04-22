# TeknoParrot Setup

RestrictorTray supports TeknoParrot by detecting launched game profiles.

TeknoParrot games are identified using:

**Profile XML files**

Example:

PacmanChomp.xml

This allows RestrictorTray to determine which game is being launched and apply the correct restrictor mode.

---

# How TeknoParrot Detection Works

When a TeknoParrot game launches:

TeknoParrot starts using a command line that includes:

--profile=GameName.xml

Example:

TeknoParrotUi.exe --profile=PacmanChomp.xml

RestrictorTray reads:

PacmanChomp.xml

Then:

1. The profile name is normalized  
2. Overrides are checked  
3. If a match exists → override mode is applied  
4. If no match exists → system default mode is used  

This method allows reliable detection even when games use:

- .elf files  
- loader applications  
- multiple executables  

The profile XML file uniquely identifies the game.

For override setup:

➡ See **[[Overrides Guide]]**

---

# TeknoParrot Default Behavior

TeknoParrot uses:

DefaultMode = 8-way

Recommended value:

**8-way**

Without overrides:

All TeknoParrot games will run in:

**8-way mode**

Only specific titles benefit from:

**4-way mode**

Default system behavior is configurable in:

**RestrictorTray.ini**

See:

➡ **[[Advanced Configuration]]**

---

# Adding a TeknoParrot Override

To configure a TeknoParrot game:

1. Open:

**Overrides section**

(See: [[GUI Reference]])

2. Set:

Override Type → **TeknoParrot**

3. Click:

Add

4. Select the profile XML file.

Example:

PacmanChomp.xml  
PacmanBattleRoyale.xml  

5. Choose:

4-way  
or  
8-way  

The override will be saved automatically.

No manual save is required.

For full override instructions:

➡ See **[[Overrides Guide]]**

---

# Recommended TeknoParrot Workflow

Most TeknoParrot games should run in:

**8-way mode**

Only add RestrictorTray overrides for games that benefit from:

**4-way movement**

Typical examples:

- Pac-Man Battle Royale  
- Pac-Man Chomp Mania  
- Other grid-based movement games  

Most users only need:

A small number of overrides.

---

# How Profile Names Are Matched

RestrictorTray matches games using:

**Profile XML file names**

Example:

Original file:

PacmanChomp.xml

Normalized name:

pacmanchomp

Normalization removes:

- Spaces  
- Symbols  
- Uppercase letters  

This allows reliable matching across different naming styles.

---

# Why TeknoParrot Uses Profile Detection

TeknoParrot games often use:

- Loader executables  
- ELF-based game files  
- Multiple processes  

Because of this:

Executable detection alone is unreliable.

Profile detection provides:

**Accurate game identification**

This is why selecting:

**Profile XML files**

Is required for TeknoParrot overrides.

---

# Example Override Scenarios

---

## Pac-Man Chomp Mania

Profile:

PacmanChomp.xml

Recommended mode:

**4-way**

Reason:

Movement is grid-based and benefits from 4-way restrictors.

---

## Pac-Man Battle Royale

Profile:

PacmanBattleRoyale.xml

Recommended mode:

**4-way**

Reason:

Classic directional gameplay style.

---

## Most TeknoParrot Games

Most modern arcade titles:

Do NOT require overrides.

These should remain:

**8-way**

Examples:

- Racing games  
- Shooter games  
- Driving simulators  

---

# Where TeknoParrot Overrides Are Stored

TeknoParrot overrides are saved in:

RestrictorTray.ini

Under:

[TeknoParrot_Overrides]

Overrides are saved automatically.

For advanced configuration details:

➡ See **[[Advanced Configuration]]**

---

# Troubleshooting TeknoParrot Detection

If switching does not occur:

Check the following:

---

## Game Does Not Switch Modes

Possible causes:

- Override not created  
- Wrong profile selected  
- Incorrect mode assigned  

Fix:

Delete the override and recreate it using the correct profile XML file.

➡ See **[[Overrides Guide]]**

---

## Profile File Not Found

Possible causes:

Profile location changed.

Fix:

Recreate the override using the correct profile file.

---

## Multiple Profiles Exist

Possible causes:

Game has multiple configuration profiles.

Fix:

Select the profile that is actually launched.

You can verify this by:

Checking the RestrictorTray log output.

The log will show:

The profile name used during launch.

If needed:

➡ See **[[Troubleshooting]]**

---

# Performance Notes

TeknoParrot detection is efficient.

Profile matching is fast.

Even with many overrides:

Performance remains stable.

For performance-related settings:

➡ See **[[GUI Reference]]**

---

# Next Steps

Continue to:

➡ **[[COM Configuration]]**

To configure hardware communication settings.

Or:

➡ **[[Troubleshooting]]**

If detection problems occur.

You may also continue to:

- [[Overrides Guide]]  
- [[GUI Reference]]  
- [[Advanced Configuration]]