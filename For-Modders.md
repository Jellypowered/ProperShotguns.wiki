# For Modders

This page explains how to make shotguns from your mod (or another mod) compatible with Proper Shotguns.

## Overview

To make a weapon work with Proper Shotguns, you need to:

1. Define the pellet count for the projectile
2. Change the projectile texture to a single pellet
3. Set the weapon's verb class to `Verb_ShootShotgun`

**Important:** You don't need to change the weapon's damage value - Proper Shotguns automatically divides it among pellets.

## Template: Your Own Mod

Use this XML template in your mod's `Patches` folder. Replace `YourShotgunProjectile` and `YourShotgun` with your weapon's defNames:

```xml
<Patch>
    <Operation Class="PatchOperationFindMod">
        <mods>
            <li>[XND] Proper Shotguns</li>
        </mods>
        <match Class="PatchOperationSequence">
            <success>Always</success>
            <operations>
                <!-- Defines how many total pellets are launched for the shotgun's projectile -->
                <!-- You also don't need to change damage amount; the mod will take care of that automatically -->
                <li Class="PatchOperationAddModExtension">
                    <xpath>/Defs/ThingDef[defName="YourShotgunProjectile"]</xpath>
                    <value>
                        <li Class="ProperShotguns.ShotgunExtension">
                            <pelletCount>6</pelletCount>
                        </li>
                    </value>
                </li>

                <!-- Changes the shotgun projectile's texture so that it appears to be a single pellet -->
                <li Class="PatchOperationReplace">
                    <xpath>/Defs/ThingDef[defName="YourShotgunProjectile"]/graphicData/texPath</xpath>
                    <value>
                        <texPath>Things/Projectile/Bullet_Small</texPath>
                    </value>
                </li>

                <!-- Effectively tells the game that the shotgun should fire buckshots according to its projectile's pelletCount -->
                <li Class="PatchOperationReplace">
                    <xpath>/Defs/ThingDef[defName="YourShotgun"]/verbs//li[verbClass="Verb_Shoot" and defaultProjectile="YourShotgunProjectile"]/verbClass</xpath>
                    <value>
                        <verbClass>ProperShotguns.Verb_ShootShotgun</verbClass>
                    </value>
                </li>
            </operations>
        </match>
    </Operation>
</Patch>
```

## Template: Patching Another Mod

Use this template to patch another mod's shotguns. Replace `Super Duper Shotguns`, `SuperDuperShotgunProjectile`, and `TheSuperestShotgun` with the appropriate values:

```xml
<Patch>
    <Operation Class="PatchOperationFindMod">
        <mods>
            <li>[XND] Proper Shotguns</li>
        </mods>
        <match Class="PatchOperationFindMod">
            <mods>
                <li>Super Duper Shotguns</li>
            </mods>
            <match Class="PatchOperationSequence">
                <success>Always</success>
                <operations>
                    <!-- Defines how many total pellets are launched for the shotgun's projectile -->
                    <!-- You also don't need to change damage amount; the mod will take care of that automatically -->
                    <li Class="PatchOperationAddModExtension">
                        <xpath>/Defs/ThingDef[defName="SuperDuperShotgunProjectile"]</xpath>
                        <value>
                            <li Class="ProperShotguns.ShotgunExtension">
                                <pelletCount>6</pelletCount>
                            </li>
                        </value>
                    </li>

                    <!-- Changes the shotgun projectile's texture so that it appears to be a single pellet -->
                    <li Class="PatchOperationReplace">
                        <xpath>/Defs/ThingDef[defName="SuperDuperShotgunProjectile"]/graphicData/texPath</xpath>
                        <value>
                            <texPath>Things/Projectile/Bullet_Small</texPath>
                        </value>
                    </li>

                    <!-- Effectively tells the game that the shotgun should fire buckshots according to its projectile's pelletCount -->
                    <li Class="PatchOperationReplace">
                        <xpath>/Defs/ThingDef[defName="TheSuperestShotgun"]/verbs//li[verbClass="Verb_Shoot" and defaultProjectile="SuperDuperShotgunProjectile"]/verbClass</xpath>
                        <value>
                            <verbClass>ProperShotguns.Verb_ShootShotgun</verbClass>
                        </value>
                    </li>
                </operations>
            </match>
        </match>
    </Operation>
</Patch>
```

## Pellet Count Configuration

The `<pelletCount>` value determines how many pellets the shotgun fires. Common values:

- **4-5 pellets:** Smaller gauge shotguns, unique weapons
- **6-8 pellets:** Standard 12 gauge buckshot (most common)
- **10+ pellets:** Large bore shotguns, special ammunition

## Projectile Textures

You can use any small projectile texture. Common choices:

- `Things/Projectile/Bullet_Small` (recommended for most shotguns)
- `Things/Projectile/Bullet_BasicRound`
- Your own custom pellet texture

## Turret Shotguns

**Great news!** As of the latest update, turrets work automatically with Proper Shotguns. You only need to add the `ShotgunExtension` to the projectile - no special verb class needed.

### Template: Turret Compatibility

```xml
<Patch>
    <Operation Class="PatchOperationFindMod">
        <mods>
            <li>[XND] Proper Shotguns</li>
        </mods>
        <match Class="PatchOperationSequence">
            <success>Always</success>
            <operations>
                <!-- Add pellet count to turret projectile -->
                <li Class="PatchOperationAddModExtension">
                    <xpath>/Defs/ThingDef[defName="YourTurretShotgunProjectile"]</xpath>
                    <value>
                        <li Class="ProperShotguns.ShotgunExtension">
                            <pelletCount>8</pelletCount>
                        </li>
                    </value>
                </li>

                <!-- Change projectile texture to single pellet -->
                <li Class="PatchOperationReplace">
                    <xpath>/Defs/ThingDef[defName="YourTurretShotgunProjectile"]/graphicData/texPath</xpath>
                    <value>
                        <texPath>Things/Projectile/Bullet_Small</texPath>
                    </value>
                </li>

                <!-- That's it! No verb changes needed for turrets -->
            </operations>
        </match>
    </Operation>
</Patch>
```

**How it works:**

- Turrets use `Verb_LaunchProjectile` (standard projectile verb)
- Proper Shotguns automatically detects shotgun projectiles and fires multiple pellets
- Works with any turret mod, including modded turrets with reload mechanics
- Compatible with Yayo's Combat and GunControl ammo systems

**Note:** Turrets will fire the correct number of pellets as long as the projectile has `ShotgunExtension`. The turret building itself doesn't need any special patches.

## Advanced: Multiple Projectiles

If a shotgun can fire different projectile types, you'll need to patch each projectile and its corresponding verb:

```xml
<li Class="PatchOperationReplace">
    <xpath>/Defs/ThingDef[defName="YourShotgun"]/verbs//li[defaultProjectile="YourShotgunProjectile1"]/verbClass</xpath>
    <value>
        <verbClass>ProperShotguns.Verb_ShootShotgun</verbClass>
    </value>
</li>
<li Class="PatchOperationReplace">
    <xpath>/Defs/ThingDef[defName="YourShotgun"]/verbs//li[defaultProjectile="YourShotgunProjectile2"]/verbClass</xpath>
    <value>
        <verbClass>ProperShotguns.Verb_ShootShotgun</verbClass>
    </value>
</li>
```

## Testing Your Patch

After creating your patch:

1. Load RimWorld with both mods enabled
2. Check the dev log for any XML errors
3. Spawn the shotgun in-game (dev mode: `~` key → "Try place thing directly")
4. Fire at a target and verify multiple pellets appear
5. Check that damage is properly distributed

## Need Help?

If you need assistance making a compatibility patch:

- Check the `Patches` folder in Proper Shotguns for real examples
- Ask in the Steam Workshop comments
- Open an issue on [GitHub](https://github.com/Jellypowered/ProperShotguns/issues)
