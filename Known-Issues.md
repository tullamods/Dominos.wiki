### Vehicle Bar not showing up sometimes (Status: I think its fixed now)
This is a new issue with the Mists of Pandaria patch changes (WoW 5.0.x).  I think Dominos should handle 90% of the vehicle/override bar cases at this point, but if you are having issues, please [create a new issue](https://github.com/tullamods/Dominos/issues/new) and include the output of the /dom statedump command.

### Vanish and Shadow Dance use the same bar for paging (Status: Can't Fix)
Unfortunately, this is not possible to resolve as of WoW 5.0.4, Blizzard changed the macro state used for shadow dance to be [form:3].  Vanish also uses the same state, so Dominos is no longer able to differentiate between the two.

### Cast Bar not showing up (Status: Addon Conflict)
So far, this has been isolated to the following two addons: PitBull and XPerl.  In XPerl, you need to check the option labeled "Original Cast Bar" in the Player section of its options menu.  In PitBull, you need to un-check the Cast Bar option in the Hide Blizzard Frames section of its options menu.