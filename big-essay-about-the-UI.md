Re: what I said yesterday, I meant these

![UI buttons](https://github.com/DeadMenDontRape/stuff/blob/master/uibuttons.jpg)

I wanted to make some UI changes when I decided to help join in with the devving thing anyway, and when Tet said he found the UI a bit overwhelming it occurred to me that the easiest way to help with that would be to remove some of the more useless buttons and so reduce the amount of stuff the game implies you need to understand

Specifically:

* Fire state (pacifist / return fire / fire at will): Could be simplified to a two state toggle (return / fire at will). I'd like to get rid of entirely this but I can't really think of a good way to do it without impeding functionality.
* Intercept state (stay / maneuver / roam): Remove and fold these functions into the move commands. See below
* Repeat: Kill this for units that aren't factories, Lobbers or Nukes.
* Air unit stuff (land @ and fly / land toggle): Kill. If you want ground units build a different factory.
* Priority toggle: I can see why this would be useful, but I hate three-state toggles. Maybe set it automatically by unit type (high for facs, med for engis and comms and low for ORBs) and kill the button.
* Cloak: Current logic is a bit irritating. See below
* Move/Fight/Patrol: See below
* Area guard: I'm dubious about this one. Defensive units are cool but it doesn't seem to work all that well and if my idea for modified patrol behaviour can be implemented it may be redundant and could be removed.

Anyway as for the Intercept and Move/Fight/Patrol buttons,  I think the intercept state could be made context sensitive and assigned automatically depending on the command used. This would also eliminate irritations caused by units with different movement modes.

Ideally:

If possible, separate out the default right-click move and the shortcut key move command (ie. movement my pressing M or using the UI button) for added functionality.

* Right-click move : maneuver
* Shortcut key move : stay
* Fight : maneuver
* Patrol : roam

Maybe also Attack commands? Not sure which intercept state to use though, you could make a case for all of them (maybe Stay while the command is in effect and then setting it to Roam once the targets have been destroyed).

Regarding Cloak, the current logic is if more cloakable units in the selection are cloaked then the button is set to Uncloak, and vice versa. This is annoying because it's not always clear how many cloaked units you have in any given selection while zoomed out and will frequently lead to decloaking stuff when you didn't mean to.

My quick fix would be to set the logic to if there are any uncloaked units in your selection then the button is set to Cloak (it's way less annoying to cloak when you didn't mean to and lose some energy rather than decloak and lose all your units).

I really have no idea if any of this is possible (although I mostly came up with these ideas using analogous stuff already in Evo... like air units being set to Fly automatically and the Area Guard gadget replacing the engine Guard command). Plus I'm probably biting off way more than I can chew with all this at my 'skill' level. In any case tell me what you think