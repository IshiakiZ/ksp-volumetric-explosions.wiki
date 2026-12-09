# Volumetric Explosions: the long description

The front page is kept short. This is what it said in full until 2026-10-12, when it was cut down: what the mod
does at length, what is good to know, and what was tried on each system. Nothing was lost in the cutting.

A Kerbal Space Program 1 mod that replaces the game's flat explosion sprites with a small simulation of
fire, smoke and dust, drawn as a true volume.

Thousands of particles are carried by a model of the air, gathered into a 3D grid of smoke and heat, lit
by the sun, the sky and the fire, and drawn by a shader that walks a ray through that grid for every pixel:
the way Counter-Strike 2 draws its smoke grenades. There are no pictures of explosions in this mod. It
needs no other mod and changes nothing but the look.

From 0.13.0, where the game draws with Direct3D 11 (Windows), the fire and smoke are worked out instead as moving air
on the graphics card, in windows of cells that stand where something happens or travel with a rocket, and drawn in one
pass: see [The simulated air](The-simulated-air). The particles described here still make everything where the air
does not run (OpenGL, so a Mac or Linux, and a card too slow for it), and beside the air they draw a blast's sparks,
pieces, shock front and burn marks.

![The Kerbal X blown up on its pad as it lights, with the mod (0.14.1)](img/volumetric-explosions.gif)

![The game's own explosion and this mod's](img/explosions-compare.jpg)

*Left: the game's own explosion. Right: the same blast with the mod.*

![One fuel fire from the flash to the smoke, and the mark a crash leaves](img/explosions-sequence.jpg)

## Install

Copy the `VolumetricExplosions` folder from the download into your KSP `GameData` folder and start the game. To remove it,
delete that folder. For KSP 1.12.x; it needs no other mod.

On a Mac the download's library (it is for Windows only) is not there to use, and the particles' heaviest sums are done
the slower way; a copy with the Mac's library in it, downloaded with a browser, runs slower until you allow that library
with one command: see [Installing](Installing).

## What you get

* **Fire and smoke worked out as moving air** (0.13.0). Where the game draws with Direct3D 11, a blast's fireball, its
  cloud, its burning pieces and the fire it leaves, a rocket's smoke and launch cloud, and the smoke of wrecks are a
  fluid worked out on the graphics card: pushed by what burns in it, rising on its own heat, mixed by eddies, carried
  by the wind and lying on the ground. How finely is `simulated_air_quality`; `auto`, as it comes, times the graphics
  card and takes the finest level it can run. See [The simulated air](The-simulated-air).
* **What blew up decides the look.** Fuel and oxidiser give an orange fireball and thick dark smoke; solid
  propellant a white-hot flash and pale smoke; monopropellant a pale yellow fire; a battery a blue-white
  flash; xenon a cold white burst; ore, dust. The size comes from how much there was.
* **So do why and where.** A crash throws fire and dust on ahead; thin air lets a blast spread wide; in a
  vacuum there is no smoke; without oxygen, fuel alone does not burn, and (0.13.0) nothing
  burns on; at night smoke is lit by its own fire.
* **Smoke under time warp** (0.13.0): it rises, drifts and clears at the game's own pace. The simulated air keeps the
  game's clock too, though it has not yet been flown under warp.
* **Smoke that behaves like smoke.** It rises and rolls into a mushroom, drifts on a wind (when there is
  one), lies on the ground as the ground really is and runs downhill when it has cooled, goes round
  buildings and ships, and is pushed about by craft and their exhaust.
* **Shock fronts** that bend the picture as they pass, **pieces** of the destroyed parts, and **burn marks**
  thrown onto whatever surface is there.
* **Shadows and lamps** (0.5.0). Smoke throws its shadow on the ground, buildings and ships under it in
  sunlight, and at night is lit by the lamps round about as well as by its own fire.
* **Wakes and depth** (0.5.0). What flies through smoke leaves a ragged tunnel that churns and fills in behind
  it, a plane's wing tips roll the smoke up and its downwash carries it down; smoke in front always hides smoke
  behind, whichever patch of air each is in; a fireball turns to smoke from the outside in, and burning wreckage
  sends up plumes.
* **Fires that burn on** (0.6.2). What a blast spills burns on the ground for as long as there is fuel for it:
  half a minute for 400 kg, a minute and a half for four tonnes, three minutes at most (it was half a minute at
  most), in a pool under the smoke and, by day, in patches round about it that are seen from the first seconds;
  spills that overlap burn as one pool.
* **BD Armory's explosions** (0.10.0). With BD Armory installed, its shells, rockets, missiles and bombs, and the
  ammunition and fuel that go up in a fight, are laid as this mod's, each sized by the high explosive BD Armory gives it:
  a flash over in a moment and dark smoke at once, with no fire left. A small shell's puff hangs where it burst and
  drifts; a bomb on the ground throws jets of earth out of its crater and leaves a broad brown cloud over a low surge of
  dust. Its sound and its damage stay its own. See [BD Armory's explosions](What-decides-how-an-explosion-looks#bd-armorys-explosions-0100).
* **Embers** (0.10.0). A fire on the ground sends up glowing bits carried up in its heat, which drift on the wind, dim
  and go out.
* **Its air takes more than explosions** (since 0.4.0). Another mod can feed it the smoke and the flames of
  rocket engines: see [engines' smoke and flames](Engines-smoke-and-flames).
  By itself the mod does nothing with engines. Since 0.6.0 an engine's flame is as bright as a rocket's is: a
  solid white-hot body for kerosene and solid fuel, a clear veil with shock diamonds for hydrogen, a bright lobe
  at the nozzle in a vacuum. Since 0.6.4 it moves as fire does: its gas slows along the jet as a real one does,
  so its far end trails when the ship turns, and what is in it streams. From 0.13.0, where the simulated air runs,
  Rocket Smoke 0.6.0 says each nozzle by what flows through it and the air makes the smoke; Engine Flames' flames stay
  the particle engine's.

![Each kind by itself: fuel and oxidiser (fireball, then smoke), fuel alone, solid propellant (flash, then smoke), monopropellant, a battery bank, a xenon tank, and fuel alone on Duna](img/explosions-kinds.jpg)

*Each panel is a blast of its own. The battery and the xenon tank are seen from closer: they are small.*

## Settings

In `GameData/VolumetricExplosions/PluginData/settings.cfg`. The ones most worth knowing: `simulated_air = false` for
fire and smoke as particles everywhere and `simulated_air_quality` for how finely the air is worked out (0.13.0),
`quality` (0.2 light to 3 heavy), `size`, `smoke` (how long it hangs), `wind`, `bdarmory = false` to leave BD Armory's explosions its own
(0.10.0), and `enabled = false` to have the stock explosions back. [All of them](Settings).

## Where it works

| System | |
| --- | --- |
| Mac | Made and tested here (KSP 1.12.5, OpenGL) up to 0.9.0. From 0.13.0 the fire and smoke are made as particles here, as 0.12.0 made them: the simulated air has no OpenGL version. Untried since 0.9.0. |
| Linux | The game runs on OpenGL there too, so it should work the same, as particles. **Never run.** |
| Windows | 0.13.0 (2026-11-24 to 2026-12-06, KSP 1.12.5 on its own Direct3D 11, an NVIDIA RTX 4080 SUPER at 1280 x 720): the fire and smoke worked out as moving air; launches, pad fires, crashes, a building coming down, a drop on Duna, BD Armory's kinds and its nukes; the levels' limits set on that card made slower. Not on a laptop or any other card. Before that: tried on Windows 11 (KSP 1.12.5 on its own Direct3D 11): the smoke is drawn as a volume there too, by the same shaders compiled for Direct3D (`PluginData/shaders-windows.bundle`). A rocket crashed by the pad drew its fire and smoke as a volume, the right way up, burn marks on the ground and the shock front's bending; two fires side by side drew their smoke mingled, with no seam; engines' flames and smoke (Engine Flames, Rocket Smoke) drew into it; the mod's library made the grids the same as the C# to the last place, both the one built on Windows (`vfxgrid.dll`, Microsoft's compiler) and the one a Mac makes with Zig; at night the fire lit what stood round it and the pad's floodlights lit the smoke. 165 frames a second without smoke, 141 with a 4-tonne fuel fire in view (an NVIDIA GeForce RTX 4080 SUPER at 1280 x 720). Started with `-force-glcore` (OpenGL) the volume is drawn too. Then the smoke's own shadow on the ground (there with shadows on, gone with them off), and other worlds: the Mun (no smoke: a ball of fire flying apart, the dust ringing out and dropping back, a burn mark), Duna (a wide, thin cloud with red dust; fuel alone only a cold white cloud), Eve (a tight fireball, a column of smoke and a fire burning on), Laythe, and in orbit (a ball of fire that swells and thins away in seconds). All of that with 0.5.0. Then 0.6.3 (2026-10-11, by day, its shaders built for Direct3D again that day): engines' bright flames and their smoke out of the pad's trench (Engine Flames, Rocket Smoke; liquid engines and solid boosters); rockets let fall by the pad: the flash, a ball of fire with flames in brown smoke, the cloud's shadow on the grass, earth thrown up in a ring, a scorched scar, and fires left burning on the ground; each as on OpenGL on the same computer; a launch and a fall again with TUFX taken out (the game then draws straight to the screen), and a launch on the release builds. Not looked at there in 0.6: how long the fires on the ground last, other worlds, night. Then 0.10.0 (2026-11-03, in a copy of the game with BD Armory 1.13.1.0): BD Armory's shells and bombs set off beside the pad, every one laid as this mod's and filmed with every frame, on OpenGL and on Direct3D 11, and the embers off a fire on the ground by day and at night, on OpenGL ([What was tested](What-was-tested)). |

What it costs with the particles: on an Apple M5 Pro at 1280 x 720, a 4-tonne fuel fire filling half the view took the game
from 79 frames a second to 56 in its first seconds and 70 to 75 once it was smoke. With the simulated air (the release
build, an NVIDIA RTX 4080 SUPER at 1280 x 720): a Kerbal X's launch, its first 100 s, at 39 to 45 frames a second at
`high` and 109 to 128 at `low` and `lowest`, where the particles run it at 115; see [What it costs](What-it-costs).

## More

* [The simulated air](The-simulated-air)
* [What decides how an explosion looks](What-decides-how-an-explosion-looks)
* [What the smoke does](What-the-smoke-does)
* [Shock fronts, debris and burn marks](Shock-fronts-debris-and-burn-marks)
* [How it is drawn, and where](How-it-is-drawn)
* [What it costs](What-it-costs) and
  [what was tested](What-was-tested)
* [Limits](Limits)
* [Building it yourself](Building)
