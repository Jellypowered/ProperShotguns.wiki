# Changelog

## Recent Updates

### March 2026 - Turret Support & Yayo's Combat Addon Compatibility

**New Feature: Turret Shotguns Now Work!**

Added full support for turret-mounted shotguns:

- **Automatic pellet firing** - Turrets now correctly fire multiple pellets per shot
- **Proper damage scaling** - Each pellet deals appropriate divided damage
- **Ammo compatibility** - Works with Yayo's Combat and GunControl reload systems
- **No special patches needed** - Just add `ShotgunExtension` to the projectile

**Why this matters:**

- Previously, turrets would fire only ONE pellet with divided damage (making them weak)
- Now turrets fire the full pellet count (e.g., 6 or 8 pellets) at full effectiveness
- Works with any turret mod automatically

**Fixed:** Yayo's Combat Addon (by Syrus) now fully supported

- Added edge-case compatibility for addon's transpiler patches
- Reload gizmos, auto-reload, and eject ammo features all work correctly
- Both standalone and combined with base Yayo's Combat

**Technical Details:**

- Added postfix patch to `Verb_LaunchProjectile.TryCastShot()` for turret support
- Removed `CompProjectileVerbCache` requirement from damage/armor/extra damage patches
- Added specific patches for Yayo's Combat Addon methods

**Thanks to** the community for reporting turret issues!

---

### February 2026 - Secondary Effects & Compatibility Fixes

**New Feature: Divide Secondary Effects by Pellet Count**

Added a new configurable setting (enabled by default) that properly balances secondary effects on shotguns:

- **Armor penetration** - Divided among pellets so total effect matches single-shot weapons
- **Extra damage types** - EMP, psychic, and similar damage properly scaled
- **Secondary armor pen** - Extra damage armor penetration also divided

**Why this matters:**

- 6-pellet toxic shotgun now applies appropriate toxic buildup (1/6th per pellet = 1x total)
- 6-pellet EMP shotgun deals correct EMP damage (4 ÷ 6 per pellet = 4 total)
- Prevents shotguns with special ammo from being overpowered

Users can disable this setting if they prefer the old behavior where shotguns with special ammo multiply their effects.

**Note:** Fire chance and toxic buildup from `damageDefOverride` traits (like `Bullet_TraitIncendiary` and `Bullet_TraitTox`) are harder to patch as they're built into the DamageDef itself. These may still multiply, though overall balance is improved with armor penetration properly scaled.

**Fixed:** Ammo consumption bug while using GunControl

- Applied a similar fix like what was done with Yayo's Combat 3.

**Fixed:** Ammo consumption bug with Yayo's Combat 3

- Shotguns now correctly consume 1 ammo per shot instead of 1 per pellet
- Added automatic compatibility detection for Yayo's Combat
- Patches both vanilla `CompReloadable` and Yayo's `CompApparelReloadable`
- No user intervention required - works automatically if Yayo's Combat is loaded

**Technical Details:**

- Added tracking flag to prevent ammo consumption for additional pellets
- Added Harmony patches for ammo consumption systems
- Supports all Yayo's Combat ammo types and magazine systems

**Thanks to** Pazik for reporting this issue!

---

## Version History

### 1.6 Support

- Updated for RimWorld 1.6
- Removed HugsLib dependency
- All existing features maintained

### 1.5 Support

- Updated for RimWorld 1.5
- Compatibility patches for new weapon mods

### 1.4 Support

- Updated for RimWorld 1.4
- Additional weapon mod compatibility

### 1.3 Support

- Updated for RimWorld 1.3
- Performance improvements

### Original Features (by XeoNovaDan)

- Realistic buckshot mechanics
- Configurable damage rounding modes
- Extensive weapon mod support
- Automatic damage calculation

---

## Known Issues

None currently! If you find any bugs, please report them on:

- [GitHub Issues](https://github.com/Jellypowered/ProperShotguns/issues)
- [Steam Workshop Comments](https://steamcommunity.com/sharedfiles/filedetails/?id=2584374906)

---

## Credits

**Original Author:** XeoNovaDan  
**Continued by:** Jelly  
**Special Thanks:**

- Pazik, Rulet, Cr0ssley for bug reports
- All the modders whose weapon mods have compatibility patches
- The RimWorld modding community
