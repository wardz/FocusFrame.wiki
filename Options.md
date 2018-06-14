# Option slash commands

**Set frame scale: (0.2 - 2.0)**
```
/foption scale 1.0
```

**Toggle frame dragging:**

<sup>Hold down left mouse button on focus **portrait** to move it.</sup>
```
/foption lock
```

**Toggle fading of frame when focus hasn't been updated/seen for ~10s:**
```
/foption fade
```

**Toggle hiding of frame on loading screens/release spirit:**
```
/foption nohide
```

**Toggle Focus' target frame. (Target of Target):**
```
/foption target
```

**Reset to default:**
```
/foption reset
```


***
# Advanced options

**Set amount of targets to cycle through: [v1.3.1+]**

Currently only used for [/fmcast](https://github.com/wardz/FocusFrame/wiki/Commands#advanced-commands)
```
/foption tarcycles 15
```

**Toggle optimization for aura/cast tracking: [v1.2.0+]**
```
/foption strictaura
```
Enabling this will make the addon only track auras/casts in the combat log while focus is sat, and only store auras/casts if the caster name matches current focus name. In addition, any stored auras will be wiped every time focus is changed. This gives A LOT better performance, but will make aura scan for enemies less accurate since any buffs gained/faded by the enemy while not focused will be ignored. So i.e if you set focus on someone while they're casting a spell, the spell won't be shown on the focus frame unless they recast it after.

<sup>(Buffs are still updated on focus targeted or mouseover, but only debuffs are updated for enemies.)</sup>

I recommend enabling this option if you either switch focus targets infrequently, only use focus for friendly units, or if you start noticing performance problems in big groups.


**Disable nameplate scanning: [v1.2.0+]**
```
/foption noplates
```
If you don't play with nameplates enabled you can use this to get better performance.
Note that nameplates are used to scan for focus health so playing without nameplates is not recommended.
