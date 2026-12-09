# With BD Armory

With [BD Armory](https://github.com/BrettRyland/BDArmory) installed (1.13, BD Armory Continued), its fire and smoke are drawn
as true volumes in this mod's air, since 0.10.0: its explosions, a burning part's fire and the smoke climbing off it, a holed
tank's spray, a missile's flame and the trail it leaves hanging, a salvo's trails, a gun's smoke, the puff and sparks where a
shot strikes, a flare's white trail, a smoke screen's cloud, chaff glittering in the sun and a nuke as a nuclear explosion;
and, with [Natural Ocean](https://github.com/IshiakiZ/ksp-natural-ocean/wiki), its rounds' splashes into the sea, a torpedo's track on it and the
white water over a bubble screen or a sonar decoy. A key flips between those and BD Armory's own.

Nothing of BD Armory is in this mod: it finds BD Armory's effects as the game runs (by name), and changes nothing of BD
Armory's. Without BD Armory this part of the mod does nothing. (It was made from 2026-11-04 as a mod of its own, Volumetric
Armory, and never released as one.)

Since 0.13.0, where the simulated air runs ([The simulated air](The-simulated-air)), most of BD Armory's fire and smoke
is worked out in it: see [With the simulated air](#with-the-simulated-air-0130) below.

## What is drawn, and what is left

This table is as the particle engine draws them, where the simulated air does not run.

| BD Armory's | Drawn as | Left as BD Armory's own |
| --- | --- | --- |
| Explosions | This mod's own explosions, each sized by its explosive | EMP flashes |
| A nuke | A nuclear explosion: the flash, the fireball, the shock front, the mushroom's cap and stem and a skirt of dust | Its EMP, its sound and its damage, which are BD Armory's |
| A burning part, a fire on the ground, a missile's flames in a tank | Fire in the air there, its smoke rising off it | Its flame, where the air has no place for one more |
| A holed tank's spray | A mist out of the hole | In vacuum |
| A missile's flame and trail | A solid motor's flame and its thick white trail, which hangs where it went | Its flame, where the air has no place for one more |
| A torpedo's wake | With Natural Ocean: its track, a line of white water on the sea over it, coming up some seconds behind it as its bubbles do, and fading | Its specks of foam under the water; without Natural Ocean, no track |
| An unguided rocket's trail | Its trail, while its motor burns | Its little flame |
| A gun's smoke | Smoke out of the muzzle as it fires | The flash |
| A hit | A few puffs of smoke into the smoke already there, and its sparks as this mod's own: bright streaks thrown off the face it struck, going on with what it struck, falling, bouncing off the ground and dimming | The flash; its smoke where there is no smoke near |
| An EMP | On a craft it shut down, sparks spat from its parts here and there while it crackles | The EMP's blue flash, and the lightning about the craft |
| A flare | Its white trail | Its glow and light |
| A smoke screen | A thick cloud some 16 m round that hangs half a minute | |
| Chaff | A pale puff that blooms some metres across, thins within a few seconds and falls slowly, its fibres glittering in the sun as they tumble, for twelve seconds | Out of the air |
| A bubble screen | With Natural Ocean: white water boiling up on the sea over it as its air comes up, spreading some twenty metres across while it lets air out, later and fainter the deeper it is | Without Natural Ocean, or out of the water: its grey puff |
| A sonar decoy | With Natural Ocean: a faint line of bubbles on the sea over it while it runs within a few metres of the surface | Its specks of foam and its light under the water |
| A bullet's, shell's or rocket's splash into the sea | With Natural Ocean: its spray, as big as each round's blow: a slender spout for a gun's round, the whole blow (crater, crown, jet and sound) for a big shell. Over its explosions under the water, this mod's own | Without Natural Ocean, or where it draws no sea: the game's own splash, the same for every round |

Wherever the air cannot take something (no room, no air, under water), BD Armory's own is drawn for it. Only how they
look is changed: BD Armory's fires still burn, its smoke screens still blind its sensors, and its settings are left as
they are.

## With the simulated air (0.13.0)

Where the simulated air runs, BD Armory's smoke is worked out in its windows where one holds the place, and elsewhere
laid along the way as smooth-edged ropes and puffs of smoke, lit from a table of light:

| BD Armory's | In the simulated air | Still the particle engine's |
| --- | --- | --- |
| Explosions | Each as this mod's own blast, as any other | A small shell's burst (under 1.5 kg of explosive) |
| A nuke | Its fireball, its cloud, its stem and its skirt of dust, in a chain of windows that follow its top | Its flash: its light, its blast wave's ring and the cloud of condensation the front leaves for a moment. A second nuke within ten minutes of the first; one where the air is thinner than 0.02 atmospheres, in space or under water |
| A burning part | Where a window holds it, flame and soot, as a wreck's fire; on a craft standing still, its soot as a column of ropes rising by a plume's laws (where the column cannot be laid, a small window on the ground under it, where it burns as a wreck's fire does); on a craft that moves, its soot trailed as a rope | Its flame, where no window holds it |
| A holed tank's spray | Where it goes through the air fast enough to break into a mist (from 20 m/s), a white trail that fades as the droplets dry | |
| A missile's or a rocket's motor | Its launch cloud, in a small window on the ground under it, and its trail, as a solid motor's smoke | Its flame |
| A gun's smoke | Out of the muzzle, as much as its rounds' propellant makes | |
| A hit | Its puff of smoke | Its sparks, this mod's own |
| A flare | Its white trail | Its glow and light |
| A smoke screen | Its cloud: one soft cloud, not yet a wall to the ground | |
| Chaff | | Its pale puff of glittering fibres, this mod's own |

Slower than 20 m/s through the air a holed tank's spray is a stream that falls: BD Armory's own. The small windows (a
missile's launch cloud, a smoke screen, a burning part's fire where its column cannot be laid) are made only within 3 km
of the camera, three at most at once, and at `medium` and `high` only: at `low` and `lowest` a missile has no launch cloud
and a smoke screen is the particle engine's. The trails laid outside the windows need the two light tables,
`PluginData/tube_light.bin` (white smoke's) and `tube_light_soot.bin` (a burning part's soot); without them the particle
engine draws those trails. The tables are read as a flight loads, only where BD Armory is installed. With
`volume = false` a nuke is left as BD Armory draws it, even with the air. Alt-B flips between all of these and BD
Armory's own, as before.

## Settings

In `GameData/VolumetricExplosions/PluginData/settings.cfg`, and on the mod's page in Keystone's window where
[Keystone](https://github.com/IshiakiZ/ksp-keystone/wiki) is installed, under **With BD Armory**:

| Setting | In the file | As installed | |
| --- | --- | --- | --- |
| BD Armory's fire and smoke as volumes | `armory` | on | Off: all of them as BD Armory draws them (its explosions as `bdarmory` says) |
| Ours (off: BD Armory's own) | `armory_ours` | on | Off: BD Armory's own everywhere, its explosions too, at once. What the key flips |
| The key | `armory_key` | `B` | With the game's modifier key held (Alt; Option on a Mac), in flight: flips the line above and says on the screen which is drawn. A key's name as Unity has it (`B`, `F9`, `Keypad5`), or `None`. In the file only |
| BD Armory's explosions as these | `bdarmory` | on | Its shells, rockets, missiles and bombs go off as this mod's |
| Most of BD Armory's a second | `bdarmory_most` | 40 | Past it, BD Armory's own show |
| Fires, Leaks, Missiles, Rockets, Guns, Hits and EMPs, Countermeasures, Nuclear explosions, Splashes and wakes | `armory_fires`, `armory_leaks`, `armory_missiles`, `armory_rockets`, `armory_guns`, `armory_hits`, `armory_countermeasures`, `armory_nukes`, `armory_splashes` | on | Each kind by itself (*Advanced* on the page) |
| Hidden particles not worked out | `armory_cut` | on | BD Armory's particles hidden for ours are not worked out either (cheaper). Off: only not drawn (*Advanced*) |

## Tried

Windows 11 on Direct3D 11, with BD Armory 1.13.1.0: made, tried and filmed; its first parts on OpenGL there too.
0.13.0's simulated air with BD Armory 1.13.1.0, on Direct3D 11 at `high` only, on development builds: burning parts and
their soot, leaks, missiles and their launch clouds, flares, smoke screens, guns, hits and nukes. Not tried below `high`.
