When using this addon there are some limitations or caveats you should know about due to the way WoW 1.12.1 api works:

- **There's no way to distinguish between NPCs with the exact same name. So most of this addon's functionality won't work properly on mobs.**
- Power for a non-party member focus is only updated when you or someone else in your party targets the focus target. (Also every time you use /fcast)
- Health is updated same way as power, but will also update when the focus target's nameplate is visible.
- Casts & buffs for focus are only tracked if the focus is within 40 yards range of your character. <sup>(There are other addons that may change the combat log range)</sup>
- For some reason all **healing** spell casts are not tracked if the focus is inside your party. Not sure if this is a vanilla thing or Elysium bug.

This addon is only tested on Elysium servers. Other servers might not have implemented all the combat log events required for this addon to function properly.