Warning: If you're a rogue or feral you will lose all your combo points when using these commands. (Due to target switching)

***

**Focus current target or by name:**

<sup>Will clear current focus if you have no target.</sup>
```
/focus
/focus playername
```

**Focus current mouseover target:**
```
/mfocus
```

**Cast spell on focus target:**

<sup>fcast will be used on nearest unit found when there are multiple mobs with the same name.</sup>
```
/fcast spellname
```

**Cast spell on focus target if sat, else cast on current target:**
```
/fcast spellname-target
or:
/fitem itemname-target
```

**Use item effect on focus target:**
```
/fitem itemname
```

**Target the focus target:**
```
/tarfocus
```

**Swap focus and target:**
```
/fswap
```

**Assist focus:**
```
/fassist
```

**Clear current focus:**
```
/clearfocus
```

***

If you need more advanced macros, you'll need to create your own script. "/fcast spell" can be accessed in scripts using `SlashCmdList.FCAST("spell")`

Example: This macro will cast Polymorph on focus if SHIFT modifier is held down, or else it'll cast it on current target.
```
/run if IsShiftKeyDown() then SlashCmdList.FCAST("Polymorph") else CastSpellByName("Polymorph") end
```

You can also use the addon CastModifier for retail like cast macro conditionals. But be warned that CastModifier uses a case insensitive target scan, resulting in wrong player sometimes being targeted if focus is not found (i.e out of range)