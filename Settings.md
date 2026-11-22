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
| `quality` | `1.0` | number of particles, and how finely the smoke is stepped through: 0.2 (light) to 3 (heavy) |
| `max_particles` *Advanced* | `30000` | most particles alive in the scene at once |
| `size` | `1.0` | how big explosions are, 0.3 to 3 |
| `smoke` | `1.0` | how long smoke hangs in the air, 0 (none) to 4 |
| `breeze` | `as it comes` | when there is a wind for smoke to drift on: `still` (never, whatever the weather), `as it comes` (still nine times in ten, mostly a light air otherwise, a strong wind about one time in five hundred; or the weather mod's wind where there is one), `always some` (never still, the rest as above) |
| `wind` | `1.0` | how strong that wind is, made up or the weather's: 0 (always still air) to 4 |
| `detail` *Advanced* | `0.6` | how deeply the billows are cut into the edge of the smoke, 0 (smooth) to 1 |
| `thick` | `1.6` | how thick the smoke is, 0.3 (thin) to 4 |
| `volume` *Advanced* | `true` | `false` draws soft sprites even where the volume would work |
| `half` *Advanced* | `true` | draw the volume with half as many pixels each way and enlarge it; `false` draws it at the screen's full size |
| `sharp_when_fast` *Advanced* | `true` | (0.12.0) with `half` on, smoke and fire that stay where they are (a blast's, a fire's, a trail left behind) are still drawn at the screen's full size for as long as the game holds `sharp_fps` frames a second with smoke in sight; under that they go to half size, and full size is tried again after a while (eight seconds at first, twice as long after each try that failed, up to two minutes; and where half size turns out to be no help, the frames no shorter for it, as when it is the processor that is behind, it is whole again at once). `false`: at half size but where the smoke covers little of the screen |
| `sharp_fps` *Advanced* | `50` | (0.12.0) the frame rate to hold for that, 25 to 120 |
| `thin` *Advanced* | `2.0` | smoke too thin to see is not drawn: how many 255ths of what is behind it a line of sight's smoke may hide, at the very most, before any of it is drawn. 0 (all of it is drawn) to 8 |
| `light` | `true` | explosions light the ground and the wreck around them |
| `debris` | `true` | pieces of the destroyed parts |
| `embers` | `true` | (0.10.0) a fire on the ground sends up embers, glowing bits carried up in its heat that dim and go out. See [Real fire](Real-fire#embers-0100) |
| `shockwave` | `true` | the shock front of a blast, in air |
| `bend` *Advanced* | `1.0` | how strongly a shock front bends the picture and jolts the camera, 0 to 2 |
| `shake` | `true` | `false`: a shock front reaching the camera leaves the camera alone |
| `sound_travels` | `true` | the bang is heard when its sound gets to the camera (a second for every 340 metres at sea level on Kerbin), as the shock front does. `false`: on the instant, as the game has it |
| `scorch` | `true` | burn marks |
| `shadows` | `true` | smoke throws its shadow on what is under it, in sunlight (0.5.0; OpenGL only, as the volume is) |
| `shaded` *Advanced* | `true` | (0.8.0) what stands in the sun (the craft, the tower, buildings, the ground) throws its shadow into the smoke nearest the camera |
| `push` *Advanced* | `true` | ships and engine exhaust push smoke about |
| `blasts_push` | `false` | (0.9.0) a blast pushes craft, and breaks what it knocks harder than it can take: a tank's blast can split the rocket beside it. It changes the game, so it is off as it comes. See [Shock fronts, debris and burn marks](Shock-fronts-debris-and-burn-marks#a-blast-that-pushes-090-off-as-installed) |
| `blasts_raze` | `true` | (0.12.0) a blast strong enough where a building of the space centre stands brings it down as its front arrives: where its peak overpressure reaches a third of an atmosphere (some 450 m from a kiloton, 1.2 km from 20 kt, 50 m from two tonnes of propellant going up on the pad). The game's own collapse and repair. Not where the difficulty keeps facilities indestructible |
| `behind_his_clouds` *Advanced* | `true` | (0.12.0) beside Blackrack's volumetric clouds (EVE): smoke that lies behind his clouds is dimmed by as much as they hide, read from the pictures his renderer shares; until then smoke was drawn over his clouds whole, however far behind them. `false`: as before. Tried on Direct3D |
| `far_haze` *Advanced* | `true` | (0.12.0) smoke far off is seen through the air between: a share of it hidden and the air's own pale light in its place, more the further (all but a third at 30 km of sea-level air, nothing within 300 m). `false`: far smoke as dark and sharp as near |
| `predict` *Advanced* | `true` | (0.5.0) the way each thing moving through smoke is about to go is looked ahead along for half a second, and the smoke in its way split into smaller puffs before it gets there, so that it pushes aside finer smoke |
| `wakes` *Advanced* | `true` | (0.5.0) what goes through smoke leaves a tunnel in it, drawn at the pixel, sharp at first and filling in again (OpenGL only, as the volume is) |
| `vortices` *Advanced* | `true` | (0.5.0) the air behind what goes through smoke is left turning and carries the smoke round: eddies turning one way and the other behind blunt things, two sinking tubes behind wings |
| `collide` *Advanced* | `true` | smoke does not pass through the ground, buildings or ships |
| `bdarmory` | `true` | (0.10.0) with BD Armory: its shells, rockets, missiles and bombs go off as ours, each sized by the explosive in it; its sound and its damage stay its own. `false` leaves its own explosions. See [What decides how an explosion looks](What-decides-how-an-explosion-looks#bd-armorys-explosions-0100) |
| `bdarmory_most` *Advanced* | `40` | (0.10.0) the most of BD Armory's explosions in a second laid as ours: past it, its own show until the second is up. 0 to 400 |
| `threads` *Advanced* | `0` | worker threads to use, for moving the particles and (without the library) for making the grid; 0 picks by itself |
| `fire_bright` *Advanced* | `0.45` | (0.10.0) how bright a fire's folded flame is, 0.1 to 1.5. Filmed at 1.2: more and brighter yellow flame at the fire's foot |
| `fire_tall` *Advanced* | `1.5` | (0.10.0) how high a fire on the ground burns, against the height its width gives its flames, 0.5 to 3 |
| `fire_tongues` *Advanced* | `1` | (0.10.0) the size of a fire's tongues of flame against the fire's, 0.5 to 2 |
| `fire_light` *Advanced* | `8` | (0.10.0) how strongly a fire's light falls on the smoke round it, 0 to 24 |
| `trail_lingers` *Advanced* | `20` | (0.10.0) an engine's trail stays in the air so many times as long as its own smoke lasts, thinning as it spreads, 1 to 60 |
| `sea_billows` *Advanced* | `0.5` | (0.10.0) how deeply the billows of the water a blast at the sea throws up are cut, and how strongly they shade one another, against smoke's (1), 0 to 1 |
| `native` *Advanced* | `true` | make the grids with the mod's library where there is one; `false` always uses the slower C# (the picture is the same) |
| `log` *Advanced* | `false` | write how each explosion was read (what, why, where) to `KSP.log` |

Changes in the file take effect at the next flight; on the page most take effect at once (by the code that reads them:
switching the mod itself off or on, and the volume or the library switched on, wait for the next flight).

![A 51-tonne rocket blown up part by part](img/explosions-rocket.jpg)
