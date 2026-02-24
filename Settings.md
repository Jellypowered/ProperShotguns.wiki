# Settings

Proper Shotguns includes two configurable options accessible from the Mod Settings menu.

## Divide Secondary Effects by Pellet Count ⭐

**Default:** Enabled

This setting controls how secondary effects (armor penetration, EMP damage, psychic damage, etc.) are distributed across shotgun pellets.

### Enabled (Default) ⭐

Secondary effects are divided by the pellet count, so the total effect matches single-projectile weapons.

**What gets divided:**

- ✅ Armor penetration - Each pellet has reduced armor pen
- ✅ Extra damage (EMP, psychic, etc.) - Amounts divided among pellets
- ✅ Extra damage armor penetration - Secondary damage armor pen also divided

**Examples:**

**6-pellet toxic shotgun:**

- Each pellet applies 1/6th toxic buildup
- Total effect = 1x (same as single shot)

**6-pellet EMP shotgun:**

- 4 EMP damage ÷ 6 = ~0.67 per pellet
- Total effect = 4 EMP damage (same as single shot)

**Best for:** Balanced gameplay where shotguns with special ammo aren't overpowered

### Disabled

Secondary effects are applied at full strength to each pellet, multiplying the total effect by the pellet count.

**Example:**

- 6-pellet EMP shotgun: 4 EMP damage × 6 = 24 EMP total
- 6-pellet toxic shotgun: 6× toxic buildup

**Best for:** Players who prefer significantly more powerful shotguns with special ammo

### Important Note

Fire chance and toxic buildup from certain damage type traits (like `Bullet_TraitIncendiary` and `Bullet_TraitTox`) are built into the DamageDef itself and are harder to patch. These effects may still multiply even with this setting enabled, though the overall balance is improved with armor penetration properly scaled.

## Shotgun Pellet Damage Rounding

Located in: **Options → Mod Settings → Proper Shotguns**

This setting controls how damage is calculated when it's divided among pellets. Since shotgun damage doesn't always divide evenly, you can choose how the fractional damage is handled.

### Random (Default) ⭐

Each pellet's damage is randomly rounded up or down based on the decimal value.

**Example:** If pellet damage calculates to 3.7:

- 70% chance to deal 4 damage
- 30% chance to deal 3 damage

**Best for:** Most realistic and varied combat results

### Standard Rounding

Follows normal mathematical rounding rules.

**Example:**

- 3.5 or higher → rounds up to 4
- 3.4 or lower → rounds down to 3

**Best for:** Predictable, balanced damage output

### Round Down (Floor)

Always rounds pellet damage down to the nearest whole number.

**Example:** 3.7 damage → becomes 3 damage

**Best for:** Slightly weaker shotguns, more conservative calculations

**Warning:** May make shotguns feel underpowered with certain damage values

### Round Up (Ceiling)

Always rounds pellet damage up to the nearest whole number.

**Example:** 3.2 damage → becomes 4 damage

**Best for:** Slightly stronger shotguns

**Warning:** May make shotguns feel overpowered with certain damage values

## Effect on Gameplay

These settings affect:

**Divide Secondary Effects:**

- ✅ Armor penetration distribution
- ✅ Extra damage types (EMP, psychic, etc.)
- ✅ Total effectiveness of special ammo types

**Damage Rounding Mode:**

- ✅ Individual pellet damage values
- ✅ Total potential damage per shot (slightly)
- ✅ Armor penetration per pellet

Both settings do **NOT** affect:

- ❌ Pellet count
- ❌ Accuracy
- ❌ Range
- ❌ Ammo consumption

## Recommendation

For most players:

- **Divide Secondary Effects: Enabled** - Keeps shotguns balanced with special ammo
- **Damage Rounding: Random** - Provides realistic, varied combat results

You can change these settings at any time, even during an active game.
