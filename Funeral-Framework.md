# Funeral Framework Basics

Creating a new funeral or ritual requires the following defs.

## PreceptDef
This def contains all of the important info for how it will appear on the add ritual screen.

Notable fields:
* ritualPatternBase - This is the next def in the chain, contains all the instructions for the actual ritual
* alsoAdds - This will add that ritual PreceptDef, useful for no corpse funerals. The ritual it also adds should probably not be visible so it doesnt count against the 6 limit
* conflictingMemes - Does what it says on the tin
* associatedMemes - This affects the UI and the random generation of an ideology. It will always try to add the ritual if it's associated.
* requiredMemes - Mostly self explanatory, however like associated memes random generation will add it every time. _*There's a bug in Rimworld with this one, on a fluid ideology if you add the related meme in reformation it will add this ritual without filling from ritual pattern causing a null ritual. I've reported it, and fixed it within my framework._
* countsTowardsPreceptLimit - This only affects random generation, not a way to make it not count towards the 6 ritual limit.

### FuneralPreceptExtension
This is the funeral framework extension to expand functionality.

* isColonistFuneral - if the obligation is going to trigger on a member of the ideology dying. This needs to be true.
* replaceConflictRituals - If true this will allow both players and the random generation to replace vanilla funeral with this funeral automatically. *Random will always be vanilla funeral
* addNoCorpseFuneral - Set this true if you are adding the generic NoCorpse "AM_FuneralNoCorpse". It makes that added funeral have the same name as this ritual
* corpseRitualRoleID - This is if for some reason you want the Role ID for the corpse to be something other then "AM_RitualRoleCorpse" wouldn't recommend it.
* allowAnimals - if true make sure to include and setup animalObligationTrigger

### RitualObiligationTrigger_Animals
Field : animalObligationTrigger
This class is specific to animal funerals and has its own set of conflicts. 
Automatically excludes Hunted, Slaughtered, and sacrificed animals.
* bondedAnimals - Creates the obligation for bonded animals. This will also add the bonded animals master to target B of the obligation. I've not implemented anything off of this, but can open up options if one is inclined.
* veneratedAnimals - Creates obligation for venerated animals
* namedanimals - Creates obligation for named animals - I'm hesitant to turn this on, as it could create a lot of obligations in a short span.
* allAnimals - Creates obligation for all animals - Wouldn't recommend turning this on, it would create a tonne of obligations should a raid end up in your pen animals.
* animalConflicts - This is a FuneralFramework_SpecialConflicts class, that applies only to the triggering of animal funerals. Full details about that class below.

### FuneralFramework_SpecialConflicts
Field : specialConflicts
This class extends the functionality for adding conflicts to a ritual beyond just conflicting memes. Also used by animals to handle conflicts specific to the animal side.
* conflictingPreceptDefs - Can be any PreceptDef not just rituals. Rituals listed here will be replaced if the extension <replaceConflictRituals> is true.
* conflictingMemes - This is only applicable to the animal implementation of this class as otherwise it's handled by the precept def.
* researchNeeded - This is only applicable to fluid ideos. However for fluid ideos it will prevent adding it without the associated research

Small note, for the sake of UI space. It displays conflicting precepts if any. If not then it will display research needed.

## RitualPatternDef
This bridges the gap between precept and the actual running of the ritual

Notable Fields:
* maxTechLevel - For some reason this isn't part of the PreceptDef, but it allows you to set something tribal only (Neolithic). Also only thing I've noticed that completely hides a ritual from the Add Ritual UI conditionally.
* ritualObligationTriggers - This doesn't affect animals see their trigger in PreceptDef. The base game member died works just fine for most. However you can make your own for additional criteria (That applies only at time of death).
* The rest define the specific defs for that funeral. I recommend creating unique defs for all of them.

## RitualBehaviorDef
This is basically the script for the ritual. There's a lot of specific parts of this. I might do a more detailed breakdown of what I know about all the nitty gritty elsewhere. For now just covering the key info.

### RitualSpectatorFilter
This is a simple class that just defines the rules for who can be a spectator. If you are adding corpses, make sure they are filtered out.
field: spectatorFilter

### RitualRole
This class defines the rules about who can be that role, if they can be substituted etc.
* id - This field is super relevant because its pretty much the only way you can get the pawn assigned once the ritual is running. Using the string
**AlphaMemes.RitualRoleFuneralCorpse**
Use this for funerals, ideally with the ID AM_RitualRoleCorpse. Cant handle maxcount > 1
**Field: roles**
List all the role classes you want to be able to assign. No role for Spectators. Not sure if there's any hard limit on how many. Haven't noticed one.

### RitualStage
This class defines the what, when and how the ritual progresses. One key thing to keep in mind with these, is at runtime they are all set in stone the second the ritual is started. Which is very annoying for positions.
There's a tonne packed into these, I'm not going to cover the related classes here. Just their fields.

**Notable Fields:** *Each class might have their own specific fields, these are the generic ones.
* defaultDuty - Applies to anyone not specifically defined in roleBehaviors. Basically spectating, but can be used to add some extra things.
* endTriggers - This signals the end of that stage. Fairly customizable if necessary, though vanilla triggers cover a lot.
* roleBehaviors - This is to define what the specific roles are to be doing. Doing so through dutyDef primarily, which we'll get to.
   * customPositions - Defines where they should stand, but important to know its set when ritual starts. So if the thing you are using as a position might move, it's not going to be where they were when you started.
   * speakerInteraction - This just affects what the pawn is saying in the chat windows
* postAction/preAction - They are the same. I haven't determined why, but they always trigger at the same time at the end of the stage. They are highly specific so I wont cover details here. They're quite flexible, however make sure that action doesn't destroy anyone involved. It will end the ritual immediately.

