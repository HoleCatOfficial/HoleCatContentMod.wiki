# Mod Calls

Talid has a few mod Calls.

### Register a potion for the Radiant Rose and its upgrades
"RegisterPotion", "RegisterPotionFlowerPotion", "PotionFlowerPotion", and "RegisterPotionForPotionFlower" are all accepted aliases.
The call takes 3 parameters: 
A string of the item's name, 
the ID of the item, 
and the amount of health it should heal when used.

`Example Call: CrossMod.Talid.Call("RegisterPotion", "Honeyfin", ItemID.Honeyfin, 120)`

### Check if Talid's Shade Corruption exists
"ShadeEvilBiome", "ShadeInCorruption", "ShadeCorruption", "TenebrisEvilBiome", "TenebrisInCorruption", and "TenebrisCorruption" are all accepted aliases.
The call takes no parameters.

## Downed Boss Calls
All calls for checking if a boss is defeated are just the bosses alias with either "Defeated" or "Downed" suffixed to it, and take no parameters.
`Ex: "WyvernCorpseDowned"`

### Boss Aliases:
- **Constitution:** Constitution, ConstitutionBoss

- **Nightmare Rose:** NightmareRose, NightmareRoseBoss

- **The Great Wyvern's Corpse** WyvernCorpse, WyvernCorpseBoss

- **Cursed Flame Node** CursedFlameNode, CursedFlameNodeMiniBoss

- **Ichor Node** IchorNode, IchorNodeMiniBoss

- **Blessed Node** BlessedNode, BlessedNodeMiniBoss

- **Tenebrous Construct** TenebrousConstruct, TenebrousConstructBoss
