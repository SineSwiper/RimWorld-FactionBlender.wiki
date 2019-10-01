# Finding PawnKindDefs

For troubleshooting and blacklisting, it might be useful to find a PawnKindDef (pawn kind definition) for a pawn kind that is causing you trouble.  To start, you'll want to know the name of the race, animal, or critter, and also the mod it came from.

_NOTE: Some of these methods might give you access to details about the pawn kind that may spoil some of the surprise.  Then again, if you're here, it's probably already worth the risk._

### Method #1: Check the debug log

If one pawn from a Faction Blender faction attacks another pawn from the same faction, the mod will let you know in the debug logs.  So, turn on dev mode in RimWorld, and check the debug log (first dev mode icon).  You might see a message like this:

```
[FactionBlender] Friendly faction attack (MeleeAttack) between SomeGuy and SomeOtherGuy.
The pawn type may need to be blacklisted in the Faction Blender configuration.  (Race:
SOM_SomeRace, defaultFactionType: SOM_Faction)
```

This isn't everything, but at least it gives you the exact string to use in one of the exclusion config options.  Or you can use it to search for more information in one of the other methods below.

### Method #2: Search GitHub

Believe or not, it's usually pretty easy to just find the PawnKindDef straight from the source code repository:

1. Find the Steam page for the mod in question.  Look for whatever link they have to go to their GitHub page for the source code.  If you can't find it, try a Google search for "RimWorld <mod> GitHub".

2. While still on their repository page, search for the race or pawn name you're looking for on the search bar in the upper-left corner.  Be sure to limit the results to "In this repository".

![GitHub search example](https://i.imgur.com/GzPKXvr.png)

3. You'll might get a bunch of results.  Look only for XML files referencing either the ThingDef or PawnKindDef you're looking for.

![GitHub search results example](https://i.imgur.com/42khjko.png)

For example, here's the definition data for a [Mechathrumbo](https://github.com/juanosarg/GeneticRim/blob/e6061a64ab0a96215197f505c94688c8f32e2e16/Defs/ThingDefs_Races/Races_Animal_Mechanoidhybrids.xml#L1244), found by simply looking for "Mechathrumbo" on the source code page.  From there we can find out:

* The defName is "GR_Mechathrumbo", which identifies that specific pawn kind.
* The race is also "GR_Mechathrumbo", which can be used for the "Excluded pawn kinds by race" blacklist
* The combat power is 1000, which is quite high, and isn't going to come stomping ten-at-a-time for a 500-point raid.
* If it had a default faction type, it would be listed under "defaultFactionType", which is used for the other blacklist option.
* The parent class is "AnimalKindBase", which is a vanilla RimWorld class that describes other properties for all animals.  Some mods might create their own parent classes, which would give you even more information.

### Method #3: Search the mods folder

If you already installed the mod, you can just look for the XML file right there.  For Windows users using Steam, you will probably find the mod somewhere in: `C:\Program Files (x86)\Steam\steamapps\workshop\content\294100\<Steam Mod ID>`

The Steam mod ID is the 10-digit ID you see in the URL when you're looking at the main Steam mod page.  For example, [Faction Blender's Steam page](https://steamcommunity.com/sharedfiles/filedetails/?id=1734490820) has the ID of 1734490820.  (But, you're going to be looking for the ID for a different mod.)

From there, you can either poke around in the `Defs` folder or use some sort of "Find in Files" function to search for the race name, similar to the GitHub method above.  Notepad++ has this functionality.  Windows 10 has it, too, but you have to fix some settings in Indexing Options to get it to work.
