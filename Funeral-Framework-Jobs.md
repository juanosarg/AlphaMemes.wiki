Lets just start this off with I hate these. I still dont fully understand how/when it decides to request a new job. I also find myself cursing toils infinitely because damn near every time I try to just use some from vanilla it doesn't work and causes me so many headaches.

There's a high chance anyone using this knows toils and Jobgivers better then I do, and I dont want to give any bad information so I'm just going to describe what my jobs do, and quirks I've noticed.
# JobGiver General
* You most likely want a ritual tag in your jobgivers and then implement it in the driver. As stage transitions often use these to start.
* It will try to create the job infinitely. Even after arrive tag, and regardless of if you put idle in your dutydef. So have something to make it return null if the job is complete. That arrive tag you set in drive is easiest. This could be something I've done wrong but I've spent an annoying amount of time trying to figure it out. So I just accepted defeat and made sure it returned null.

# JobGiver_DeliverCorpseToCell
This is basic and most useable one. It does basically JobGiver_DeliverPawnToCell but for a corpse.

# JobGiver_DeliverStuffToCell
This gets the stuff selected from the ritual UI and bring it to the ritual target.

# JobGiver_LoadCorpseToThing
This will load corpse into a thing with thingholder. Or at least for sure a drop mod. I haven't tried it with anything else. But likely will soon.

# JobGiver_DeliverThingsToCell
This is to deliver a basically ingredient list from the outcome spawners. I'm going to cede any credit for this to VFE Pirates devs. Because while I did spend a few hours trying effing around with DoBill. Once I had the idea of wait how do they do it. Progress started being made way faster. So I hope they dont mind, because it probably saved me a day of hair pulling!


# JobDriver General
Don't have much here. Toils make me feel really dumb...
* If you think you can skip a step and use an existing driver either directly or using it as a base. You almost definitely cant, I dont know why I still try.
* Add the Toils_General.Do to add the ritual tag from the jobGiver. Only important thing related to rituals.