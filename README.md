# Breath of Fire II (SNES) – Patcher

A small Windows program that adds quality of life improvements and fixes to **Breath of Fire II** (USA, Super Nintendo).
Tick the ones you want and it creates a patched copy of your ROM.

| The patcher | Breath of Fire II |
|---|---|
| ![The patcher window](screenshots/02_patcher.png) | ![Title](screenshots/01_title.png) |

## New in v1.2

- **DivideBL Opens Fusion Menu** (improved): now you see the scene in the fusion room, and then you return to where you were.
- **Fishing - Reel In Tired Fish** (new): it replaces Fish Caught at 0 HP. A fish at 0 HP no longer jumps to your hand: you reel it in with the rod.

To update, run the program on the **original** ROM, not on a game that is already patched.

## New in v1.1

- **Save and Change in Options** (fixed): if you saved inside a TownShip tenant house and loaded that save, you could not leave the house. Now you can, even with a save that was already stuck: create your ROM again with v1.1 and load the save from the game's own menu, not a save state.
- **Cooking - MoonDrop Fix** (new): MoonDrops can be cooked at last. See [how to get them](#how-to-get-moondrops).

## Patches in v1.2

| Patch | What it does |
|---|---|
| **Cooking - MoonDrop Fix** | The game has a MoonDrop recipe, but a small mistake made it impossible to cook. Now you can make MoonDrops: see [how to get them](#how-to-get-moondrops). |
| **DivideBL Opens Fusion Menu** | A DivideBL no longer just undoes a fusion: it opens the whole fusion menu, wherever you are, and shows the scene in the fusion room. Then you return to where you were. |
| **Fishing - Reel In Tired Fish** | In the original game a fish keeps fighting at 0 HP. Now it stops fighting and floats: press A to reel it in. |
| **Full EXP for Everyone** | Each party member gets the full EXP from a battle instead of a split share. |
| **Hold B to Run** | Hold B while walking to move faster. |
| **Hunting - Animals Don't Flee** | Animals no longer escape when they reach the edge of the screen. |
| **Hunting - Freeze Fix** | Hunting a lot leaves leftover data behind, and the game could freeze later when a random battle started. This fixes it. |
| **L Turns Off Encounters** | Press L to turn random battles off: you hear the game's OK sound, and the enemy at the top of the menu falls asleep. Press L again to turn them back on: you hear the error sound, and the menu shows the encounter rate of the area again. |
| **Save and Change in Options** | Save and change party members whenever you want from the Options menu, just like at a dragon statue. No more walking back to get the character whose skill or magic you need. |
| **Sculptor Finishes Fast** | The sculptor normally needs 10 minutes of play time to finish the statue. Now it is ready as soon as you leave town and come back. |
| **Sort Bank Storage** | Pick Sort at the bank and the items you keep there are put in order for you. |
| **TownShip - Recruit Everyone** | You can recruit every TownShip tenant in a normal game instead of having to choose between them. Together with Shopkeepers in Normal Rooms, you can have them all. |
| **TownShip - Shopkeepers in Normal Rooms** | The weapon shop, item shop, fish shop and bank tenants were sent to a special room of their own. Now they live in the same rooms as everyone else, and their shops still work. |

You can use any mix of them, or all 13 together.

### How to get MoonDrops

1. Tick **Cooking - MoonDrop Fix** when you create your ROM.
2. You need the cook in TownShip: when you choose the carpenter who builds the town, pick the one whose wife cooks.
3. Bring one of these mixes to the cook. Each one makes a MoonDrop:

| Ingredients | Where to get them |
|---|---|
| **2 Cond.Up + 2 Urchin** (the easy one) | Cond.Up: Hanz's shop, once you invite Hanz to TownShip, 1000Z each. Urchin: item shops in HomeTown, SimaFort, Tunlan and FarmTown, 10Z each. |
| **2 Dinker + 2 Urchin** (the cheapest) | Dinker: have the cook make it with 2 Urchin, 1 Frizbee and 1 HelpBL. Frizbee: item shop in Guntz, 100Z. HelpBL: most item shops, 50Z. |
| **3 SprRib + 1 Dinker** | SprRib: hunting. Dinker: as above, or with 2 Cond.Up. |

Save before you cook: a dish can always go wrong and turn into Charcoal.

There are 401 mixes in all. For how cooking works and the best recipe for every item, read the [Recipe Guide (SNES)](https://gamefaqs.gamespot.com/gba/550865-breath-of-fire-ii/faqs/80519) by Zanix00.

**Hunting tip:** watch out for two animals. The Grizzly charges at you once you hit it, and the Beak chases you as soon as it sees you. If one touches you, a random battle starts, and even if you win it you are sent out to the world map. To keep hunting, beat them on the field first with Katt's staff, Bow's arrows or Bleu's magic. The Beak comes back after a while, even if you beat it. That is how the original game works; the patches don't change it.

**The six tenant houses of a TownShip, with everyone recruited: the armories, the item shop, the bank and the fish shop live with the other tenants. Baretta's armory, in the house with the cats, gets better gear as the game goes on, up to the final items.**

![Six TownShip houses full of tenants, with the armories, the item shop, the bank and the fish shop](screenshots/13_all_tenants.png)

| Save and Change in Options | Change: swap party members |
|---|---|
| ![Options menu with Save and Change](screenshots/03_options.png) | ![Party change screen](screenshots/04_change.png) |
| **DivideBL: the whole fusion menu** | **Recruit Everyone: five tenants in one house** |
| ![Fusion menu opened with a DivideBL](screenshots/05_fusion_menu.png) | ![A TownShip house with five tenants](screenshots/06_tenants.png) |
| **The fish shop owner lives with the others** | **And the shop still works** |
| ![Daiye selling fish inside a house](screenshots/07_shopkeeper.png) | ![Fish shop menu](screenshots/08_shop_menu.png) |
| **DivideBL: the fusion scene** | **A fish at 0 HP, being reeled in** |
| ![The scene in the fusion room](screenshots/11_fusion_scene.png) | ![Reeling in a tired fish](screenshots/12_reel.png) |
| **Encounters on: the enemy is awake** | **Encounters off with L: it sleeps** |
| ![Menu with the awake enemy](screenshots/14a_encounters_on.png) | ![Menu with the sleeping enemy](screenshots/14b_encounters_off.png) |
| **The item shop, inside a house too** | **MoonDrop, cooked at last** |
| ![Item shop tenant](screenshots/09_item_shop.png) | ![Rand obtains a MoonDrop](screenshots/10_moondrop.png) |

## More to come

I'll keep adding more patches in future versions.

## How to use it

1. Download the zip from [Releases](../../releases) and extract it. No game is provided.
2. Open `Bof2Patcher.exe` and choose your ROM. A green line means it is the right one.
3. Tick the patches you want and press **Create patched ROM**. Your original ROM is never changed.

To change your choice later, run the program again on the **original** ROM with the new ticks.

It needs Windows 10 or 11 and nothing to install. The program is not signed, so Windows may show a warning the first time
you open it. The full source code is in the `source` folder. On other systems you can apply the `.ips` files from the
`patches` folder of the zip with any IPS patcher.

| ROM | Size | CRC32 | MD5 | SHA-1 |
|---|---|---|---|---|
| Breath of Fire II (USA).sfc (No-Intro), no header | 3,145,728 | 67CDACC5 | e1ff1ed4ad5dbdbe86774920dfb5e9d4 | 1f7707e606b7e9fa8fb3908bbddfcb5dea93d776 |

A 512-byte copier header is removed automatically.

**Saved games:** emulators match the save to the ROM by file name. To keep yours, copy the .srm file and give it the same
name as the new ROM. Keep a backup of it.

## Adding your own patches

Press **Add a patch...** and choose any `.ips` made from the clean USA ROM, or drag it onto the window. If two ticked
patches change the same part of the game, a red line tells you which ones.

## Known issues

- **Not tested on a real console.** If you try it on one, please open an [issue](../../issues) and say how it went.
- Checked for v1.2 in an emulator, with all 13 patches together: a DivideBL fusion with its scene inside a TownShip house, leaving the house afterwards, and reeling in fish. The reel was also tried in all 33 fishing spots of the world map; two of them had no fish.
- DivideBL: items cannot be used while riding the whale. It was not tried on the great bird or in the flying town, so save before you use it there.
- Checked for v1.1 in an emulator, with all 13 patches together: saving inside a TownShip house, loading and leaving, and cooking a MoonDrop with the TownShip cook.
- Tried in the game for v1.0, with its 12 patches together: Hold B to Run, L Turns Off Encounters, Save and Change in Options, the DivideBL fusion menu, the sculptor, and the TownShip tenants with the weapon, item and fish shops. If another patch misbehaves, please open an [issue](../../issues).
- The patches are for the original USA game. They are not meant for the retranslation or other hacks.

## Credits

Patches by Ivan Ferrel.

The MoonDrop fix comes from the [Recipe Guide (SNES)](https://gamefaqs.gamespot.com/gba/550865-breath-of-fire-ii/faqs/80519) by [Zanix00](https://gamefaqs.gamespot.com/community/Zanix00) on GameFAQs, which quotes an earlier, unsigned text about the game's cooking code. The shop and recipe tips also come from that guide. Thank you!

## Legal

Unofficial, free, non-commercial fan project, not affiliated with Capcom or endorsed by it. Breath of Fire II is (c) Capcom, and its names and characters belong to their owners. The game is not included: you need your own copy. Please don't sell these patches and don't share patched ROMs.
