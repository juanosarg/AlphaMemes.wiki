This class deserves its own page, and a disclaimer of whoever decided Stuff and Thing were going to be the main nomenclature are cruel.

Just to clarify Stuff = A ThingDef with a StuffCategory that can be used in making a Thing. Eg Stone Block.

It's still evolving, and after my latest addition *not on main yet. I'm strongly considering rewriting it as it's well past confusing, and into embarrassing.

## Fields
2 Sections here, those defined by the def. And those that are stored for caching purposes
**Def**
* ThingDef thingDefToSpawn - The Def of the Thing you want the ritual to spawn.
* int thingCount - How big the base stack size is for the ThingDef
* float bestOutcomeMulti - Multiplier on the thingCount if it's the best ritual outcome
* float worstOutcomeMulti - Above but if its the worst outcome
* ThingDef stuffToUse - If you want a very specific "Stuff" to be used rather then a category. Eg I want just Regular Cloth.
* List<StuffCategoryDef> stuffCategoryDefs - The Stuff Categories you want to allow to be used for this item. Eg Stony
* int stuffCount - How much of that stuff
* Dictionary<ThingDef, int> thingsRequired - *not on main Essentially an ingredient list for the ritual. But only for things, not for stuff.

**Caching**
List<ThingDef> stuffOptions - A list of the stuff that are in the map, and meet the criteria of this spawner.
ThingDef stuffDefToSpawn - A specific stuff selected from stuffOptions so it only checks this against resource counter. On the many rechecks the obligation filter will make.

## Methods
### Bool CanStartStuff
* Checks against the cached options, to see if the stuff is still an option
* If not or cached is empty, it goes to FindStuffForThing method.
* Returns false if it cant find anything

### AcceptanceReport CanStartThings
* Its like the stuff, but for things.
* Specifically this checks the things in thingsRequired
* Returns an acceptance report with a built string of what and how much is needed if it cant find any.

### FindStuffForThing
* This does the costly loop of the AllCountedAmounts of the Resource counter
* Builds the stuffOptions and sets stuffDefToSpawn

### DestroyThingsUsed
* Called via Outcome to destroy the Things that were used in the ritual now that it's complete
* Does so by checking LordJob_Ritual usedThings and if it matches the def of the Thing/Stuff defined it destroys it.

### Thing GetThingToSpawn
* Finally actually spawning the thing. Almost.
* First it calls method CustomThingDefLogic which does nothing in base class itself but is a hook for derived//harmony if you want some special way to determine what ThingDef to use.
* Then calls the DestroyThingsUsed currently. This is changing next version
* Now it creates the Thing based on above def and stuff selected.
* If it's a building, it will minify it.
* Apply the various stack size options. Then Return the thing as long as stack size didnt make it 0.

### ThingDef CustomThingDefLogic
Outlined above, this does nothing in base class but is open for derived class/harmony to change the thingdef to something based on your own criteria.

### initComps
* I haven't fully fleshed this out, as I only use it for my own Urn Comp right now. But you can use it to setup comps based on specifics of the ritual. Im not sure if there's other comps that would require you to init the comp manually. Art is one I believe, probably quality.
