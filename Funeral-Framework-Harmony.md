Quick outline of the Harmony patches and why they exist.

## Dialog_BeginRitual_CalculatePawnPortraitIcons
Transpiler to remove the sleeping icon that gets added to dead pawns in the UI

## Dialog_BeginRitual_DoWindowContents_Patch
Postfix to the ritual UI to add the option to select the stuff to use. Stores it in the behavior.

## FuneralFramework_Ideo_AddPrecept
Bool Prefix to handle the games desire to add all funerals at once. Returns false if the game is trying to add a ritual with conflicts, and the ritual wont replace that ritual based on the extension.

## FuneralFramework_IdeoFoundation_RandomizePrecepts
Postfix to handle random with weight selection of what funeral is used. This method is used for both player, and random factions. As well as every time you press the randomize button.

## FuneralFramework_IdeoUIUtility_CanAddPrecept_Patch
Postfix to change result based on my new conflict criteria. To prevent the adding of conflicting rituals.

## FuneralFramework_LordJobRitual_NotifyAddedToLord_Patch
Postfix to remove corpse from the LordJob_Ritual ritualStagePositions as it will save as a null key if not removed. Kept this harmony patch despite creating own lordjob class because the fields used in NotifyAddedToLord are all private, and if I'm using reflection either way it was just easier to leave this.

## FuneralFramework_Pawn_HealthTracker_NotifyPlayerOfKilled_AnimalObligationTrigger
Postfix to Implement a way to create an obligation for animals.

## RitualPatternDef_Fill_Patch
Postfix to handle the initialization of RitualObligationTargetWorker_FuneralThingExtended

## RitualRoleAssignments_ExposeData_Patch
Postfix to handle issues caused by putting a corpse in the Assignments which doesnt save reference to destroyed things. So corpse doesn't get saved. I save corpe to the behavior then readd it postload to required places.

## FuneralFramework_RitualRoleAssignments_FillPawns_Patch
Postfix to make the auto assignments of pawns to choose the best options based on my comps. Through RitualOutcomeComp_FuneralFramework:BestPawnForRole

## FuneralFramework_RitualRoleAssignments_Setup_Patch
Void Prefix to shove the dead pawns with obligations into the pawn list