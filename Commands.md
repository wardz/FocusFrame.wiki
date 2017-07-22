Warning: If you're a rogue or feral you will lose all your combo points when using these commands. (Due to target switching)

***

# Macros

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

<sup>You may also use pet attack like this: `/fcast petattack`</sup>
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
All slash commands may be accessed in lua scripts like this:

`/fcast` -> `SlashCmdList.FCAST('spell')`

`/focus` -> `SlashCmdList.FOCUS()`

and so on. Fcast also has a shorthand, `fcast('spell')`.