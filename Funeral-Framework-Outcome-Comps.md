The Outcome comps are usually going to be specific to what you want to do. However these are the ones I've made in case you want to use.

# RitualOutcomeComp_FuneralFramework
This is just my own abstract based on RitualOutcomeComp_Quality. Its just to serve as an easy base for any extra methods I'd like to add. While it's abstract I'll explain what I know about the main methods I've found need to overwrite.

## Methods
### MakeData 
This is a way to have exposable data for the comp. The data is stored in your RitualOutcomeEffectWorker. Passed back to the comp in the various methods. I had used one briefly for spawner data. But ultimately found it easier to use the behavior. Example of implementation would be Vanilla RitualOutcomeComp_ParticipantCount

### Tick
If you need to do something with this comp each tick of the LordJob. Haven't found a need yet, as many places that tick. Once again Vanilla RitualOutcomeComp_ParticipantCount is a good usecase

### Applies
This is called when determining the outcome. So if you have a criteria like was the role filled or something else this is where you'd ensure it was done.

### Count
This is the float value to compare against the curve of your comp. 

### GetExpectedOutcomeDesc
This is the blurb of text that appears in the ritual dialog window showing the expected quality. There's not much space to work with so keep the label short.

### BestPawnForRole
This is to return the pawn and roleId for assignment purposes. So that the UI will automatically have the best pawn for that role. One thing to check for on these, if you have RitualOutcomeComp_RolePresentNotSubstituted. You'll probably want to give priority to that. See Comp_Crafter for example of implementation.

Also just remember we have a dead pawn inside the pawns passed so watch out for that.

I believe there might have been a way to do this with a custom RitualRole but this seemed easier.

# RitualOutcomeComp_Crafter
This is to have a comp based on the defined skill in def.

## Fields
* string roleId - This is the RitualRoleID from your behavior. It will use this ID for the skill
* SkillDef Skill - This is the skill you want it to use.
* string Label - from base class but set it in your def as its used in the description

## Methods
Not fully covering the methods as they are covered in framework comp. Just noting anything relevant.
### GetExpectedOutcomeDesc
The label it returns is {LABEL} with {SKILL}. So for Cremate it's Artist with Artistic

# RitualOutcomeComp_PsykerLevel
Essentially exact same as Crafter. But the count is psylink level. As well as different description.

# RitualOutcomeComp_PsychicSensitivity
Uses the sensitivity for count. I made it just for the anima funeral where corpse is target. Wasn't implemented for anything else, but I have quickly added some stuff for living pawns but not tested.

Also fun fact. Corpses are blind so their psychic sensitivity is always 1.5. Which you cant really get rid of without also throwing away all other offsets.





