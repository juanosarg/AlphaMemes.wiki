This is my comp to basically allow a thing to act like a grave without actually having a thingholder.

I still need to make my own mediation comps to complete the goal of grave thats not a grave. But that's a low priority thing.

# Comp_CorpseContainer
## Fields
All are set by InitComp_CorpseContainer and exposed. Pretty self explanatory what they do
* TaggedString pawnName = null;
* TaggedString pawnNickname = null;
* Pawn innerPawn = null; -This is not used anywhere right now. But would be needed for meditation stuff
* string deathDate;
* TaleReference taleRef;

## Methods
The methods are just overrides to label/inspect/description to get the text there.
### InitComp_CorpseContainer
This is called via the outcome to set up the rest. Without the init it will just be a regualar thing.



# CompProperties_CorpseContainer
## Fields 
* string transformLabel - Tagged string for what the label will be
* string inspectString - Tagged string for what inspectString will be
* RulePackDef descriptionMaker - RulePackDef for the TaleRef


