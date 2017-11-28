_This addon is only tested on Elysium/Light's Hope servers. Other servers might not have implemented all the combat log events required for this addon to function properly._

***

When using this addon there are some limitations or caveats you should know about due to the way _WoW 1.12.1_ api works:

- **There's no way to distinguish between NPCs with the exact same name. So most of this addon's functionality won't work properly on mobs.**
- Some unit values for enemies like mana & health are estimates only.
<details>
 <summary>Click for more detailed info</summary>

- Certain values like mana are only updated when you or **someone else in your party** targets the focus target, or when you're pressing`/fcast`. (Values are updated in "real time" if the focus is a party member.)
- Health is updated same way as mana, but will also update when the focus target's nameplate is visible.
- Cast & buff tracking are read from combat log & have a max range of 40 yards.
- Healing spells are not tracked if the focus is a party member. Not sure if this is a vanilla thing or Elysium bug.
- Only English client is supported.
</details>
