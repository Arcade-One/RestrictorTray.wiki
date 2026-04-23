# TeknoParrot Setup

RestrictorTray supports TeknoParrot by detecting launched game profiles.

TeknoParrot games are identified using:

**Profile XML files**

Example:

PacmanChomp.xml

This allows RestrictorTray to determine which game is being launched and apply the correct restrictor mode.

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