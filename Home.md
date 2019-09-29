# About

Are you annoyed that you downloaded all of these different races and animal mods, but they come with some boring homogeneous faction to show them off?  Wouldn't it be more realistic if there were a faction that brought these races together?

Faction Blender fixes this problem by introducing a new faction that takes in refugees and wanderers from all races and walks of life to form a civil coalition!

Hobbits, Dwarves, and Elves from Lord of the Rim?  Check.  Elder Things?  Check.  Asari from RimEffect?  Got them.  Federation soldiers and their creations?  GlitterTech commandos?  Tanks?  Dinosaurs?  Mechanoids?  Genetic Rim monstrosities?  Eldritch horrors?  Some race mod you just created?  Yep, all of them.

Just have vanilla pawns in your game?  Now you have a faction with outlanders, tribals, mechanoids, and thrumbos.

Pirates aren't left out, either.  An amalgam pirate band will come stomping with their own unified gang of pawns to terrorize your town, too.

Requires HugsLib and Humanoid Alien Races 2.0.

Chinese translation by CaptainSnafu. （中文汉化，简繁可用，但都显示简体。）

# Features

* Adds two factions (one civil and one pirate) to your game.  (Must be a new game or use Orion's Faction Discovery mod.  See FAQ entry below.)
* New factions are composed of most pawn kinds used in both vanilla and mods
* Allows you to play the starting vanilla scenarios with a mixed pool of pawn kinds
* A mixed set of races will also appear as refugees, slaves, and wanderers
* Fixes trade caravan pack animals, increasing the variety and how they carry their cargo

# FAQ

### How many factions does this add again?

Two: one civil faction and one pirate faction.  This is on top of whatever other factions are loaded in, including the default pirate faction.

### Another pirate band?  I just want to use yours.

If you want to adjust factions, I highly recommend using KV's excellent [Faction Control mod](https://steamcommunity.com/sharedfiles/filedetails/?id=1509102551).  You can turn on or off the two FB factions, too.  Keep in mind that KV's mod only applies to new games.

### Where are the dinosaurs?  I thought you said there were dinosaurs?

Do you have a dinosaur mod loaded in?  Faction Blender is only going to use whatever pawns you have loaded into your game.  It doesn't create any new pawn or animal types.

### So, which race/animal mods does it support?

It would be easier to list off what it doesn't support, which is in the Known Issues section above.  It dynamically looks for all pawn types and adds them in the two factions.

If you find a race/animal mod that doesn't work, let me know, and I'll either fix it or filter them out.

### Thrumbos?  Mecha-thrumbos?!  Aren't they going to stomp me in the ground now?

Not if the raid size algorithm is still throwing small raids.  Everything has a combat power, so bigger creatures only come in when your colony is appropriately sized.  On that note, Marvin's [Combat Readiness Check](https://steamcommunity.com/sharedfiles/filedetails/?id=1542424263) can adjust raid sizes for you.

And if you're still afraid of certain creatures, you can adjust the sliders in the mod settings.

### Is this mod save-game compatible?

As this is a faction mod, the faction won't auto-appear in existing save games.  However, you can use Orion's [Faction Discovery mod](https://steamcommunity.com/sharedfiles/filedetails/?id=751841890) to add it in.  Keep in mind that Orion's mod will add any missing factions not in your current save game, so if you used KV's [Faction Control mod](https://steamcommunity.com/sharedfiles/filedetails/?id=1509102551) to turn off certain factions, those may return with Orion's mod.

### How do I disable some pawn from appearing?

There are a few options in the Faction Blender config to filter creatures and pawns, based on minimum or maximum combat power.

The last two options also allows you to filter creatures based on their default faction type and race definition name, respectively.  If you poke around in the XML files for the race mod, you can find the "PawnKindDef" (pawn kind definition) for that race and look for its "defaultFactionType" and "defName" (or "race").  The debug window may also warn of badly-behaving pawns and give you these names for you.

Filtering in this way, especially with faction types, usually removes multiple pawn types from the pool, though.  Part of the fun of getting a FB raid is seeing all of the different variety of pawns, so pawn filtering should only be done for getting rid of problem pawns that have bugs or are improperly balanced (ie: doesn't have an appropriate combat power).  Please report any of those type of bugs to the pawn/faction mod owner.

### Actually, I really am getting some pawn stomping me in the ground.  What's wrong with the mod?

A vast majority of these cases has to do with a race mod having a pawn kind with an improperly balanced combat power stat.  If you poke around in the XML files for the race mod, you can find the "PawnKindDef" (pawn kind definition) for that race and see its "combatPower" stat, either on the pawn kind you're looking for or on a parent class.  

The combat power should be appropriately sized for that pawn kind, based on what kind of weapons & armor it gets, and the general difficulty level of the fight.  This stat is the primary factor in the raid size algorithm, so it's critical that it's not too low.  Big OP creatures are okay to have in the game for raids, but the combat power needs to match their difficulty.

Here's a few properly balanced examples of pawns and their combat power:

* Low tier tribals: 35-48
* Pirate gunners: 65
* Alpha Animal's Blackspider: 175
* Grizzly Bears: 200
* Centipedes: 400
* Thrumbos: 500
* MegaFauna's Purussaurus: 750
* Genetic Rim's Mechathrumbo: 1000
* A RimWorld of Magic's Greater Elementals: 1500
* Lord of the Rims' Dragon: 1600
* Genetic Rim's Archotech Centipede: 10,000 (removed in FB by default, per the combat power slider)

If you find that one of the pawns is improperly balanced, please report the bug to the pawn/faction mod owner.  In the meantime, you can usually hack a better value in the XML file, or disable the pawn from FB entirely (see that question above).

### I don't like Humanoid Alien Races 2.0.  Can you take off the requirement?

Without HAR2.0, Faction Blender can't support mixed race support for vanilla starting scenarios, refugees, slaves, and wanderers.  I've tried making it optional, but C# makes it extremely difficult to do so.

Also, HAR2.0 is required by just about every race mod Steam has to offer, so I don't understand how you could even get away with not using it.

### I found a bug.  How can I submit a fix?

You're reading this FAQ on the GitHub Faction Blender project page.  The source code and issue trackers are also available here.  Just submit a PR or bug report.

# Blacklisted Pawn Kinds

These races are filtered out by default in the Faction Blender options.  These can be changed or added in the configuration options.

### Vampires

A vampire's favorite past-time is digging holes in the dirt, attacking their friends while in Rötschreck, or turning to ash in the sunlight, so they're not very useful in a raid (or anywhere else).  Also, the standard vampire pawns bugged out because of how custom some of the RoMV code is, so I took them out.

Random vampire hybrids will still appear if the Vampire mode is set to Standard, but they have the same problem with daytime raids.

### Star Vampires

Star Vampires aren't well-suited to cooperative combat.  They will attack any human-like on sight, which would include their own faction.

### Xenomorphs

Xenomorphs have a similar cooperation problem.  Some types sort-of behave, but then they start attacking other kinds of Xenomorphs of the same faction.

### Insect Queens from Better Infestations mod

The Queens don't like attack the base or follow the raid leader at all.  They just wander around, gather resources, hunt nearby creatures, and pretend to ignore their own faction.  This isn't very becoming of a trained Faction Blender animal.