# RetroArch Setup

RestrictorTray supports RetroArch by detecting launched games and applying the correct restrictor mode.

Unlike MAME, RetroArch does not require building an XML database.

RetroArch uses:

- Default restrictor behavior (normally 8-way)
- Optional per-game overrides

---

# How RetroArch Support Works

When a RetroArch game launches:

RestrictorTray reads:

- The ROM file name
- The loaded core (if present)

Example launch:

retroarch.exe "Pac-Man (USA).nes"

RestrictorTray extracts:

Pac-Man (USA).nes

Then:

- The name is normalized
- Overrides are checked
- If no override exists → system default mode is used

Most RetroArch games use:

**8-way mode**

Only a small number of games require:

**4-way mode**

These are typically arcade-style titles.

For override setup:

➡ See **[[Overrides Guide]]**

---

# RetroArch Default Behavior

RetroArch uses:

DefaultMode = 8-way

Recommended value:

**8-way**

This ensures compatibility with most console games.

Without overrides:

All RetroArch games will run in:

**8-way mode**

Default system behavior is configurable in:

**RestrictorTray.ini**

See:

➡ **[[Advanced Configuration]]**

---

# When to Use RetroArch Overrides

Overrides are recommended for:

- Pac-Man ports  
- Donkey Kong ports  
- Frogger ports  
- Other classic arcade conversions  

Many console versions of arcade games still benefit from 4-way restrictors.

Examples:

Pac-Man (NES) → 4-way  
Ms. Pac-Man (SNES) → 4-way  
Frogger (NES) → 4-way  

---

# Adding a RetroArch Override

To create a RetroArch override:

1. Go to:

**Overrides section**

(See: [[GUI Reference]])

2. Set:

Override Type → **RetroArch**

3. Click:

Add

4. Select the ROM file.

Example:

Pac-Man (USA).nes  
Ms. Pac-Man (USA).sfc  

5. Choose:

4-way  
or  
8-way  

The override will be saved automatically.

For full instructions:

➡ See **[[Overrides Guide]]**

---

# How RetroArch Game Names Are Matched

RestrictorTray uses:

**Normalized file names**

This allows matching even when ROM names contain:

- Spaces  
- Parentheses  
- Region labels  
- Version numbers  

Example:

Original file:

Pac-Man (USA).nes

Normalized name:

pacman

This ensures reliable detection.

---

# Recommended RetroArch Workflow

Most RetroArch games should use:

**8-way mode**

This is the default behavior.

Only add RestrictorTray overrides for games that benefit from:

**4-way movement**

Typical examples:

- Pac-Man ports  
- Ms. Pac-Man ports  
- Donkey Kong ports  
- Frogger ports  

Most users only need:

A small number of overrides.

Important:

RestrictorTray overrides are separate from RetroArch overrides.  
RetroArch core overrides and game overrides do not affect restrictor behavior.

---

# RetroArch Core Compatibility

RestrictorTray works with:

Any RetroArch core.

Examples:

- NES  
- SNES  
- Genesis  
- Game Boy  
- Game Boy Advance  

Core selection does not affect restrictor behavior.

Only:

**ROM name matching matters.**

---

# Troubleshooting RetroArch Detection

If switching does not occur:

Check the following:

---

## Game Always Runs in 8-Way

Possible causes:

- No override exists  
- Incorrect override file selected  

Fix:

Create a RetroArch override.

➡ See **[[Overrides Guide]]**

---

## Override Does Not Work

Possible causes:

- Wrong ROM selected  
- Duplicate override  
- Incorrect override type  

Fix:

Delete and recreate the override.

➡ See **[[Overrides Guide]]**

---

## Game Name Not Matching

Possible causes:

- ROM renamed unexpectedly  
- Override created from different file version  

Fix:

Re-add the override using the correct ROM file.

---

If problems persist:

➡ See **[[Troubleshooting]]**

---

# Performance Notes

RetroArch detection is fast.

No database scanning is required.

Overrides are checked instantly.

Performance impact is minimal.

For performance tuning:

➡ See **[[GUI Reference]]**

---

# Next Steps

Continue to:

➡ **[[PC Games Setup]]**

To configure Windows-based games.

Or:

➡ **[[TeknoParrot Setup]]**

To configure arcade-based PC systems.

You may also continue to:

- [[Overrides Guide]]  
- [[GUI Reference]]  
- [[Advanced Configuration]]