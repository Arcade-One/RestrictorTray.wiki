# PC Games Setup

RestrictorTray supports Windows-based games by detecting launched executable (.exe) files.

This allows automatic restrictor switching for modern PC games that benefit from 4-way movement.

Examples include:

- PAC-MAN Championship Edition  
- PAC-MAN 256  
- Pac-Man Museum+  
- Other arcade-style PC titles  

PC Games support is override-based.

This means:

PC games use the default mode unless a manual override is created.

---

# Adding a PC Game Override

To configure a PC game:

1. Open:

**Overrides section**

(See: [[GUI Reference]])

2. Set:

Override Type → **PC Games**

3. Click:

Add

4. Select the game executable (.exe)

Example:

PAC-MAN256.exe  
PacManMuseum+.exe  

5. Choose:

4-way  
or  
8-way  

The override will be saved automatically.

No manual save is required.

For full override instructions:

➡ See **[[Overrides Guide]]**

---

# How Executable Names Are Matched

RestrictorTray matches games using:

**Executable file names**

Example:

Original file:

PAC-MAN256.exe

Normalized name:

pacman256

Normalization removes:

- Spaces  
- Hyphens  
- Symbols  
- Uppercase letters  

This allows reliable detection even when filenames vary.

Example:

PAC-MAN256.exe  
Pac Man 256.exe  

Both normalize to:

pacman256

This ensures consistent matching.

---

# Example Override Scenarios

---

## PAC-MAN 256

Game:

PAC-MAN256.exe

Recommended mode:

**4-way**

Reason:

The game uses strict directional movement similar to classic Pac-Man.

---

## Pac-Man Museum+

Game:

PacManMuseum+.exe

Recommended mode:

**4-way**

Reason:

Many included games benefit from 4-way restrictors.

---

## Standard PC Games

Most PC games:

Do NOT require overrides.

Examples:

- Racing games  
- Platformers  
- Shooters  

These should remain:

**8-way**

---

# Common PC Game Mistakes

---

## Selecting a Shortcut Instead of the Game

Always select:

The actual game executable (.exe)

Not:

Desktop shortcuts (.lnk)

Example:

Correct:

PAC-MAN256.exe

Incorrect:

PAC-MAN256 Shortcut.lnk

---

## Selecting the Wrong Executable

Some games contain multiple executables.

Choose:

The main game executable.

Not:

Launcher tools  
Configuration tools  
Update utilities  

---

# Where PC Game Overrides Are Stored

PC game overrides are saved in:

RestrictorTray.ini

Under:

[PCGames_Overrides]

Overrides are saved automatically.

For advanced configuration details:

➡ See **[[Advanced Configuration]]**

---

# Troubleshooting PC Game Detection

If switching does not occur:

Check the following:

---

## Game Does Not Switch Modes

Possible causes:

- Override not created  
- Wrong executable selected  
- Incorrect mode assigned  

Fix:

Delete the override and recreate it using the correct executable.

➡ See **[[Overrides Guide]]**

---

## Multiple Executables Exist

Possible causes:

Game launcher uses a different executable.

Fix:

Run the game once and check:

RestrictorTray log output

This will reveal the actual executable name.

If needed:

➡ See **[[Troubleshooting]]**

---

## Game Always Uses 8-Way

Possible causes:

No override exists.

Fix:

Create a PC Games override.

➡ See **[[Overrides Guide]]**

---