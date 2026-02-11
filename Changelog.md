# Changelog

## Recent Updates

### February 2026 - Yayo's Combat Fix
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