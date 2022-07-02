# RitualBehaviorWorker_FuneralFramework

I'm going to preface this with this is doing more then it should. Something I realized fairly late is that I could just create my own Lordjob_Ritual Derived class, and save myself many harmony patches and hacks inside this behavior. I'm planning on doing just that but it requires a fair bit of rewrite and this all works fine for now.

Currently this serves 2 purposes, handles the start, and running parts of the ritual. Including handling additional effecters/sound. 2. Acts as an extra exposable home for a few key fields. That can be easily reached by my other workers. This 2nd part is the part that should go into its own Lordjob.

## Methods
Most are just self explanatory but few relevant ones.
### TryExecuteOn
Called after the Dialog_BeingRitual is confirmed
* Overrides the base behavior to better handle the fact we have just shoved a corpse into the assignments.
* Checks the selected corpse against the obligations to make sure we are creating the ritual for the right obligation.
* Saves the selected corpse here, so to be able to access it again easily after a save/load. Because all vanilla expose datas will not save the reference to it as the pawn is considered destroyed.

### CanStartRitualNow
* Checks that the corpse is indeed still around, and can be buried.
* Overrides base to not return false cause of the dead pawn.

### Tick
* This ticks the effecter and sound tied to this behavior. Which is only set by Action triggers.

### Cleanup
* Removes the sounds, effects, and any Things that were used for special effects by another action

## Fields
* Pawn corpse - This is the assigned corpse that will be saved and used later.
* List<Thing> spawnEffectThings - These are things spawned by an action for effects. Stored here to be sure they get cleaned up.
* Sustainer soundPlaying - assigned by action
* Effecter effecter - assigned by action
* Pawn effecterpawn - assigned by action, not used at all.
* ThingDef stuffToUse - Assigned by the selection on ritual UI for what stuff to use when it comes to item spawning.
* int stuffCount - same as above.


