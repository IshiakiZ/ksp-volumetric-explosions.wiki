# Settings

**In Keystone's window** (0.10.0), where Keystone is installed (any other mod of this family brings it): a page of its own,
with every setting below on it and the switch in the list of mods. It is the file's: the page is set from the file as the
game starts and at each flight, and a change on the page is written into the file a second later, each value in its own
line with its note left beside it. With Keystone 0.11.0 the page has a Simple view (the settings most worth knowing) and an
Advanced one (every one; marked *Advanced* below), and the settings go into a shared code with every other mod's. Without
Keystone the file alone is the settings, as before.

`GameData/VolumetricExplosions/PluginData/settings.cfg`:

(Until 0.3.1 the file was beside the library. The game reads any `.cfg` there as one of its own configs,
so every change to a setting made the game's next start a slow one: with ModuleManager installed, every
config is worked out again and every part's drag measured again. The game does not look into
`PluginData`. A file found in the old place is moved, once, with what was set in it.)

| Setting | Default | Meaning |
| --- | --- | --- |
| `enabled` | `true` | `false` brings the stock explosions back |
| `simulated_air` | `true` | (0.13.0) a blast's fireball, cloud and fire and rocket engines' smoke worked out as moving air on the graphics card, where the game draws with Direct3D 11. `false`, or where that cannot run: everything as particles, as before. See [The simulated air](The-simulated-air) |
| `simulated_air_quality` | `auto` | (0.13.0) how finely that air is worked out: `lowest` (24 cells of 5 m, for a laptop's built-in graphics), `low` (32 of 3.5 m, a laptop's graphics card), `medium` (48 of 2.5 m), `high` (64 of 2 m, a fast desktop graphics card), or `auto`, which times the graphics card at the main menu and takes the finest level it is fast enough for, has the memory for and `quality` allows, or none (particles, as before) on a card too slow for any. A level named here is used whatever the card. See [The levels](The-simulated-air#the-levels) |
| `quality` | `1.0` | number of particles, and how finely the smoke is stepped through: 0.2 (light) to 3 (heavy). With the simulated air it also holds `auto` down: under 0.9 to `medium` at most, under 0.55 to `low` |
| `max_particles` *Advanced* | `30000` | most particles alive in the scene at once |
| `size` | `1.0` | how big explosions are, 0.3 to 3. In the simulated air, only the dust of a blow on the ground and of a building coming down: a fireball is as big as its fuel |
| `smoke` | `1.0` | how long smoke hangs in the air, 0 (none) to 4 (the particle engine's: the simulated air keeps its smoke two minutes after nothing feeds it, times Rocket Smoke's `hangs`) |
| `breeze` | `as it comes` | when there is a wind for smoke to drift on: `still` (never, whatever the weather), `as it comes` (still nine times in ten, mostly a light air otherwise, a strong wind about one time in five hundred; or the weather mod's wind where there is one), `always some` (never still, the rest as above) |
| `wind` | `1.0` | how strong that wind is, made up or the weather's: 0 (always still air) to 4 |
| `detail` *Advanced* | `0.6` | how deeply the billows are cut into the edge of the smoke, 0 (smooth) to 1 |
| `thick` | `1.6` | how thick the smoke is, 0.3 (thin) to 4 |
| `volume` *Advanced* | `true` | `false` draws soft sprites even where the volume would work (the particle engine's; the simulated air always draws its own). With BD Armory, `false` also leaves its nukes as BD Armory draws them |
| `half` *Advanced* | `true` | draw the volume with half as many pixels each way and enlarge it; `false` draws it at the screen's full size |
| `sharp_when_fast` *Advanced* | `true` | (0.12.0) with `half` on, smoke and fire that stay where they are (a blast's, a fire's, a trail left behind) are still drawn at the screen's full size for as long as the game holds `sharp_fps` frames a second with smoke in sight; under that they go to half size, and full size is tried again after a while (eight seconds at first, twice as long after each try that failed, up to two minutes; and where half size turns out to be no help, the frames no shorter for it, as when it is the processor that is behind, it is whole again at once). `false`: at half size but where the smoke covers little of the screen |
| `sharp_fps` *Advanced* | `50` | (0.12.0) the frame rate to hold for that, 25 to 120 |
| `thin` *Advanced* | `2.0` | smoke too thin to see is not drawn: how many 255ths of what is behind it a line of sight's smoke may hide, at the very most, before any of it is drawn. 0 (all of it is drawn) to 8 |
| `light` | `true` | explosions light the ground and the wreck around them (the particle engine's lamps; the simulated air lights the scene with its own fires) |
| `debris` | `true` | pieces of the destroyed parts |
| `embers` | `true` | (0.10.0) a fire on the ground sends up embers, glowing bits carried up in its heat that dim and go out. See [Real fire](Real-fire#embers-0100) |
| `shockwave` | `true` | the shock front of a blast, in air |
| `bend` *Advanced* | `1.0` | how strongly a shock front bends the picture and jolts the camera, 0 to 2 |
| `shake` | `true` | `false`: a shock front reaching the camera leaves the camera alone |
| `sound_travels` | `true` | the bang is heard when its sound gets to the camera (a second for every 340 metres at sea level on Kerbin), as the shock front does. `false`: on the instant, as the game has it |
| `scorch` | `true` | burn marks |
| `shadows` | `true` | smoke throws its shadow on what is under it, in sunlight (0.5.0; the particle engine's volume, on OpenGL and on Direct3D; the simulated air always throws its own) |
| `shaded` *Advanced* | `true` | (0.8.0) what stands in the sun (the craft, the tower, buildings, the ground) throws its shadow into the smoke nearest the camera |
| `push` *Advanced* | `true` | ships and engine exhaust push smoke about |
| `blasts_push` | `false` | (0.9.0) a blast pushes craft, and breaks what it knocks harder than it can take: a tank's blast can split the rocket beside it. It changes the game, so it is off as it comes. See [Shock fronts, debris and burn marks](Shock-fronts-debris-and-burn-marks#a-blast-that-pushes-090-off-as-installed) |
| `blasts_raze` | `true` | (0.12.0) a blast strong enough where a building of the space centre stands brings it down as its front arrives: where its peak overpressure reaches a third of an atmosphere (some 450 m from a kiloton, 1.2 km from 20 kt, 50 m from two tonnes of propellant going up on the pad). The game's own collapse and repair. Not where the difficulty keeps facilities indestructible |
| `behind_his_clouds` *Advanced* | `true` | (0.12.0) beside Blackrack's volumetric clouds (EVE): smoke that lies behind his clouds is dimmed by as much as they hide, read from the pictures his renderer shares; until then smoke was drawn over his clouds whole, however far behind them. `false`: as before. Tried on Direct3D |
| `far_haze` *Advanced* | `true` | (0.12.0) smoke far off is seen through the air between: a share of it hidden and the air's own pale light in its place, more the further (all but a third at 30 km of sea-level air, nothing within 300 m). `false`: far smoke as dark and sharp as near |
| `predict` *Advanced* | `true` | (0.5.0) the way each thing moving through smoke is about to go is looked ahead along for half a second, and the smoke in its way split into smaller puffs before it gets there, so that it pushes aside finer smoke |
| `wakes` *Advanced* | `true` | (0.5.0) what goes through smoke leaves a tunnel in it, drawn at the pixel, sharp at first and filling in again (the particle engine's volume, on OpenGL and on Direct3D) |
| `vortices` *Advanced* | `true` | (0.5.0) the air behind what goes through smoke is left turning and carries the smoke round: eddies turning one way and the other behind blunt things, two sinking tubes behind wings |
| `collide` *Advanced* | `true` | smoke does not pass through the ground, buildings or ships (the particle engine's: to the simulated air the ground and buildings are always solid, craft never) |
| `bdarmory` | `true` | (0.10.0) with BD Armory: its shells, rockets, missiles and bombs go off as ours, each sized by the explosive in it; its sound and its damage stay its own. `false` leaves its own explosions. See [What decides how an explosion looks](What-decides-how-an-explosion-looks#bd-armorys-explosions-0100) |
| `bdarmory_most` *Advanced* | `40` | (0.10.0) the most of BD Armory's explosions in a second laid as ours: past it, its own show until the second is up. 0 to 400 |
| `armory` | `true` | (0.10.0) with BD Armory: its fires, leaks, missiles' and rockets' trails, guns' smoke, hits, flares, smoke screens, chaff and nukes drawn as volumes in this mod's air (only how they look). `false` leaves all of them as BD Armory draws them. See [With BD Armory](BD-Armory) |
| `armory_ours` | `true` | `false`: BD Armory's own everywhere, its explosions too, at once (what the key below flips, for setting the two side by side) |
| `armory_key` (in the file only) | `B` | the key that flips `armory_ours` in flight, with the game's modifier key held (Alt; Option on a Mac): a key's name as Unity has it (`B`, `F9`, `Keypad5`), or `None` for no key |
| `armory_fires` *Advanced* | `true` | each kind by itself: a burning part, a fire on the ground |
| `armory_leaks` *Advanced* | `true` | a holed tank's spray |
| `armory_missiles` *Advanced* | `true` | a missile's flame and trail |
| `armory_rockets` *Advanced* | `true` | an unguided rocket's trail |
| `armory_guns` *Advanced* | `true` | the smoke out of a gun's muzzle |
| `armory_hits` *Advanced* | `true` | the puff and sparks where a shot strikes, and the sparks of a craft an EMP shut down |
| `armory_countermeasures` *Advanced* | `true` | a flare's trail, a smoke screen's cloud, chaff; on Natural Ocean's sea a bubble screen's and a sonar decoy's white water |
| `armory_nukes` *Advanced* | `true` | a nuke as this mod's nuclear explosion (its sound, its EMP and its damage stay BD Armory's) |
| `armory_splashes` *Advanced* | `true` | with Natural Ocean: its rounds' splashes into the sea, and a torpedo's track |
| `armory_cut` *Advanced* | `true` | BD Armory's particles hidden for ours are not worked out either while hidden (cheaper); `false`: only not drawn |
| `patches` *Advanced* | `12` | (0.10.0) the most patches of air the particle engine keeps at once, explosions' and engines' trails together: more hold more fires and trails, at some 40 MB of memory each. 6 to 15 |
| `gridsaframe` *Advanced* | `3` | (0.10.0) the most of the particle engine's grids made in one frame, over all of its smoke: what covers the most of the screen first, the rest the next frame. 0: as many as are due; up to 12 |
| `threads` *Advanced* | `0` | worker threads to use, for moving the particles and (without the library) for making the grid; 0 picks by itself |
| `fire_bright` *Advanced* | `0.45` | (0.10.0) how bright a fire's folded flame is, 0.1 to 1.5. Filmed at 1.2: more and brighter yellow flame at the fire's foot |
| `fire_tall` *Advanced* | `1.5` | (0.10.0) how high a fire on the ground burns, against the height its width gives its flames, 0.5 to 3 |
| `fire_tongues` *Advanced* | `1` | (0.10.0) the size of a fire's tongues of flame against the fire's, 0.5 to 2 |
| `fire_light` *Advanced* | `8` | (0.10.0) how strongly a fire's light falls on the smoke round it, 0 to 24 |
| `trail_lingers` *Advanced* | `20` | (0.10.0) an engine's trail stays in the air so many times as long as its own smoke lasts, thinning as it spreads, 1 to 60 |
| `sea_billows` *Advanced* | `0.5` | (0.10.0) how deeply the billows of the water a blast at the sea throws up are cut, and how strongly they shade one another, against smoke's (1), 0 to 1 |
| `native` *Advanced* | `true` | make the grids with the mod's library where there is one; `false` always uses the slower C# (the picture is the same) |
| `log` *Advanced* | `false` | write how each explosion was read (what, why, where) to `KSP.log`; with the simulated air, its own notes too (each window made, merged and first lit, a nuclear cloud's top every five seconds) |

**While the simulated air runs** (0.13.0), the settings above act so:

* **On the air:** `simulated_air` and `simulated_air_quality`; `quality`, which also holds `auto` down; `size`, only for
  the dust of a blow on the ground and of a building coming down; `breeze` and `wind`; and `log`.
* **As before:** `enabled`, `debris`, `shockwave`, `bend`, `shake`, `sound_travels`, `scorch`, `blasts_push`,
  `blasts_raze`, `bdarmory`, `bdarmory_most` and the `armory` settings. The particle engine still draws a blast's
  sparks, pieces, shock front and burn marks beside the air.
* **On the particle engine's fire and smoke only,** so only on what the air leaves to it
  ([what stays with the particles](The-simulated-air#what-stays-with-the-particles)): `max_particles`, `smoke`,
  `detail`, `thick`, `thin`, `volume` (but see BD Armory's nukes above), `half`, `sharp_when_fast`, `sharp_fps`,
  `light`, `embers`, `shadows`, `shaded`, `push`, `predict`, `wakes`, `vortices`, `collide`, `behind_his_clouds`,
  `far_haze`, `patches`, `gridsaframe`, `threads`, `native`, `fire_bright`, `fire_tall`, `fire_tongues`, `fire_light`
  and `trail_lingers`; and `sea_billows`, since a blast at sea is the particles' with either.

Where the air does not run, every setting acts as it did in 0.12.0.

Changes in the file take effect at the next flight; on the page most take effect at once (by the code that reads them:
switching the mod itself off or on, and the volume or the library switched on, wait for the next flight).
`simulated_air` and `simulated_air_quality` wait for the next flight too. Once the air has failed to start, or found the
game drawing with something other than Direct3D 11, it stays off until the game is started again.

![A 51-tonne rocket blown up part by part](img/explosions-rocket.jpg)
