# Overrides Guide

Overrides allow you to manually control restrictor behavior for specific games.

Overrides are useful when:

- A game is not automatically detected
- You want to force 4-way mode
- You want to force 8-way mode
- You are using ROM hacks or custom builds
- You are using PC games or TeknoParrot titles

Overrides take priority over all automatic detection.

---

# What Overrides Do

Normally:

RestrictorTray automatically detects known 4-way games.

But some games:

- Are not included in the automatic database
- Use non-standard names
- Require manual configuration

Overrides allow you to define:

Game → Restrictor Mode

Example:

Pac-Man Museum+ → 4-way

---

# Supported Override Types

Overrides are available for:

- MAME  
- RetroArch  
- PC Games  
- TeknoParrot  

You can select the override type using:

**Override Type dropdown**

(See: [[GUI Reference]])

Each system stores overrides separately.

System-specific setup guides:

- [[MAME Setup]]  
- [[RetroArch Setup]]  
- [[PC Games Setup]]  
- [[TeknoParrot Setup]]

---

# Adding an Override

In the **Overrides** section:

1. Select the desired system:

Override Type → MAME  
Override Type → RetroArch  
Override Type → PC Games  
Override Type → TeknoParrot  

2. Click:

Add

3. Select the game file.

Example selections:

MAME → pacman.zip  
RetroArch → pacman.nes  
PC Games → PAC-MAN256.exe  
TeknoParrot → PacmanChomp.xml  

4. Choose the mode:

4-way  
or  
8-way  

The override is saved automatically.

No manual save is required.

Full GUI instructions:

➡ See **[[GUI Reference]]**

---

# Editing an Override

To modify an existing override:

1. Select the override from the list  
2. Click:

Edit

3. Change the mode:

4-way  
or  
8-way  

Changes are saved automatically.

---

# Deleting an Override

To remove an override:

1. Select the override  
2. Click:

Delete  

The override will be removed immediately.

---

# How Game Names Are Stored

Overrides store:

Two values:

- Original Name  
- Normalized Name  

Example:

Original:

Pac-Man Museum+.exe

Normalized:

pacmanmuseum

Normalization allows RestrictorTray to:

- Match games reliably  
- Ignore punctuation  
- Ignore capitalization  

This improves detection accuracy.

---

# Example Override Scenarios

---

## Force 4-Way for a Missing Game

If a game is not detected automatically:

Add a manual override.

Example:

Game:

Frogger (Hack)

Mode:

4-way

---

## Force 8-Way for a Special Case

Some games behave better in 8-way mode.

Example:

Game:

Custom Pac-Man Variant

Mode:

8-way

---

## Override for PC Games

PC games often use:

.exe files

Example:

PAC-MAN256.exe

Add:

PC Games override → 4-way

See:

➡ [[PC Games Setup]]

---

## Override for TeknoParrot

TeknoParrot uses:

XML profile names

Example:

PacmanChomp.xml

Add:

TeknoParrot override → 4-way

See:

➡ [[TeknoParrot Setup]]

---

# Where Overrides Are Stored

Overrides are saved in:

RestrictorTray.ini

Each system has its own section:

[MAME_Overrides]

[RetroArch_Overrides]

[PCGames_Overrides]

[TeknoParrot_Overrides]

Overrides are saved automatically.

For advanced configuration:

➡ See **[[Advanced Configuration]]**

---

# Override Priority Order

Overrides always take priority.

Detection order:

1. Override match  
2. Automatic database match  
3. System default mode  

This ensures manual settings always win.

For automatic detection details:

➡ See **[[MAME Setup]]**

---

# Common Override Mistakes

---

## Selecting the Wrong File

Always select:

The actual game file.

Not:

Folders  
Shortcuts  

Correct examples:

pacman.zip  
pacman.nes  
PAC-MAN256.exe  
PacmanChomp.xml  

---

## Forgetting the System Type

Make sure:

Override Type matches the game.

Example:

MAME game → MAME override  
RetroArch game → RetroArch override  

---

## Duplicate Overrides

If the same game appears twice:

Delete the duplicate entry.

---

# Troubleshooting Overrides

If an override does not work:

Check:

- Correct system selected  
- Correct file selected  
- Mode set properly  
- Game launches through supported emulator  

Then:

Restart RestrictorTray.

If problems continue:

➡ See **[[Troubleshooting]]**

---

# Performance Notes

Overrides are lightweight.

Even with:

Hundreds of overrides

Performance remains fast.

For performance tuning:

➡ See **[[GUI Reference]]**

---

# Next Steps

Continue to:

➡ **[[RetroArch Setup]]**

To configure console systems.

Or:

➡ **[[PC Games Setup]]**

To configure Windows-based games.

You may also continue to:

- [[TeknoParrot Setup]]  
- [[GUI Reference]]  
- [[Advanced Configuration]]