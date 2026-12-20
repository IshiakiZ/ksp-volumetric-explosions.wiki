# The simulated air

From 0.13.0 the mod's fire and smoke are worked out as moving air. Until 0.12.0 every fire, smoke and cloud of dust
was made of particles moved by rules and drawn through a grid. Now, where the game draws with Direct3D 11, they are a
fluid worked out on the graphics card, in windows of cells that stand where something happens or travel with a rocket.
The air is pushed by what burns in it, rises on its own heat, is mixed by eddies and carried by the wind, lies on the
ground and goes round buildings. It is lit by the sun and by its own fires, throws its own shadow, lights the scene
round it, and is drawn in one pass.

The particle engine is still in the mod. It makes all the fire and smoke where the air cannot run, and beside the air
it still draws a blast's sparks, flying pieces, shock front and burn marks. The other pages of this wiki describe the
particle engine unless they say otherwise.

## Where it runs

Fire and smoke worked out as moving air (`simulated_air`) runs on Windows with the game's Direct3D 11. On OpenGL (a Mac,
Linux, or a Windows game started with `-force-glcore`) and on any card that cannot run it, the mod makes its fire and
smoke as particles, as 0.12.0 did; that path is untried since 0.12.0 on OpenGL and Linux has never been run. A game
started with Direct3D 12 or Vulkan gets the particles too (on Vulkan they are drawn as sprites, not as a volume).

The air's programs are in `PluginData/kernels-windows.bundle`. At the main menu the mod hands them to the graphics
driver, so that it can make its final versions of them before the first flight, and times the card at the air's work.

When a flight starts, `KSP.log` says whether the air runs, and why not where it does not. The lines begin
`[VolumetricExplosions]`:

| The log says | What it means |
| --- | --- |
| `the simulated air is running (high, auto: the graphics card takes 3.6 ms over the test step: windows of 64 cells of 2 m; ...)` | It runs, at the level named, chosen as said (the figures here are an example). |
| `the simulated air's programs are made for Direct3D 11 so far, and this game draws with ...: fire and smoke are made as before` | The game draws with something else. Particles, for the rest of the game's session. |
| `kernels-windows.bundle is missing from the mod's PluginData folder: ...` | The mod was not copied whole. Copy its folder again, then restart the game. |
| `this graphics card is too slow for the simulated air (...)` | `auto` found the card too slow for the lowest level. `simulated_air_quality = lowest` runs it all the same, from the next flight. |
| `the simulated air could not start on this graphics card (see the log)`, or `the simulated air could not start: ...` | Something failed; the lines before it say what. Particles, for the rest of the game's session. |

With `simulated_air = false` it does not start, and says nothing.

## The levels

`simulated_air_quality` says how finely the air is worked out. A window is a cube of cells, about the same size in
metres at every level; what changes is how finely it is cut, how big the smoke's picture is, and how many windows a
rocket leaves along its trail.

| Level | Meant for | A window | The smoke's picture, against the screen | Trail windows behind a rocket |
| --- | --- | --- | --- | --- |
| `lowest` | a laptop's built-in graphics | 24 cells of 5 m each way | four tenths across | 1 |
| `low` | a laptop's graphics card | 32 cells of 3.5 m | half | 2 |
| `medium` | | 48 cells of 2.5 m | half | 4 |
| `high` | a fast desktop graphics card | 64 cells of 2 m | whole | 6 |

At every level the windows where something burns or pours out smoke, and the pad's and the rocket's own, are stepped up
to 66 times a second and lit each time. Round the pad's window and the rocket's there are outer windows of coarser
cells, which hold the launch cloud as it spreads and the trail as it is left: two at every level but the lowest, which
has one. They are stepped and lit on every second or fourth frame, oftener on a card faster than its level needs, and
take turns with the windows left along a trail, a few in a frame; a trail's windows are lit every fourth time they are
stepped. While frames run slow the smoke's picture is drawn smaller, down to half its set size, and at its full size again when they run
fast.

`auto`, as installed, times the graphics card over a test step of the air three times at the main menu and goes by the
best time. It takes the finest level the card is fast enough for: the test step in 5.2 ms or less for `high`, 14 ms for
`medium`, 30 ms for `low` and 85 ms for `lowest`. A card slower than that gets no air: the particles make everything. It
also goes no finer than:

* the card's memory allows: under 9,000 MB at most `medium`, under 5,000 MB at most `low`;
* the mod's own `quality` asks: under 0.9 at most `medium`, under 0.55 at most `low`.

A card that could not be timed at the menu is timed as a flight starts, for up to three flights. A level named in the
file is used whatever the card.

## What it makes

Where it runs, and where there is air for it to work in (1 kPa or more: up to about 26 km on Kerbin):

* **A blast's fire and smoke:** the fireball, its cloud, the burning pieces and the fire left on the ground, for every
  blast with 2 kg or more in it that burns. A rocket that falls on its pad burns as one fire under rolling black smoke;
  a pool of fuel burns by its mass and lies on its ground. The particles then lay no fire, smoke or dust of that blast:
  never the two side by side.
* **A craft blown up while moving:** its fireball goes on the way the craft was going, slowing as it takes the air
  with it, and sheds its smoke behind it while the pieces fly on: a craft blown up at 300 m/s throws its cloud some
  150 m along its way in 15 s.
* **Dust:** the dust of a blow on the ground with nothing burning, at `medium` and `high`. A building coming down is a
  piston: its air is driven out along the ground round its foot, and its dust is laid by weight, falling faster the
  heavier it is.
* **Rockets' smoke:** each nozzle's smoke, the launch cloud with the pad's water and steam, and the trail, said nozzle
  by nozzle by Rocket Smoke 0.6.0. A rocket standing on the pad has its windows ready and asleep, and they cost nothing
  until something feeds them.
* **Wrecks:** Fragmentation's wrecks, pools and burning pieces where a window holds them, and this mod's own flying
  pieces for 30 s after a blast the air took.
* **BD Armory's** fire, smoke and nukes: see [With BD Armory](BD-Armory).

It hides the game's own smoke puffs while its smoke is drawn (flames and lights are left alone), the launch pad's smoke
and what an engine raises from the ground while engines are being worked out, and the game's explosion sprites where a
simulated blast is.

Where there is no oxygen (Duna, Eve, Jool) nothing burns but a blast's own propellant: kerosene's burning pieces burn for
a second to three on the oxidiser they carry away, solid propellant burns on, and no fire is left on the ground.

Under the game's physical time warp the air takes longer steps, so that at up to four times, at 60 frames a second, the
smoke keeps the game's time. Under time warp on rails, what burns and how long a window is kept go by the game's clock,
so a fire is out and its smoke gone after as much of the game's time as without the warp. Neither has been flown with
the air yet.

## What stays with the particles

While the air runs, these are still the particle engine's:

* a blast's sparks, flying pieces, shock front and burn marks, and what it does to the sea;
* a small shell's burst (under 1.5 kg of explosive), a battery's flash, a blast where the air is too thin (under 1 kPa)
  or under water;
* Engine Flames' flames: while one is drawn, the air draws no flame core or engine light of its own for that engine;
* a craft's glow coming into the air, Natural Weather's clouds and dust devils, a jet's trail of ice;
* a missile's flame, and BD Armory's burning parts' flames where no window holds them;
* BD Armory's smoke screens at `low` and `lowest`;
* Fragmentation's pool fires where no window holds them, and this mod's flying pieces after their first 30 s;
* a nuclear explosion's flash: its light, its blast wave's ring and the cloud of condensation the front leaves for a
  moment; a second nuke within ten minutes of the first; a nuke where the air is thinner than 0.02 atmospheres, in space
  or under water.

## What nothing is drawn for

While the air runs, these have no fire or smoke at all:

* the cold cloud of fuel and gas a blast throws out without burning;
* a blast in the air with under 2 kg burning (its sparks and front are still drawn);
* Fragmentation's trails where no window holds them, and other craft's exhaust away from the craft being flown;
* the exhaust of a cruise missile while it cruises, of a torpedo, and of xenon engines;
* a building coming down when no large window is free (at most two at once);
* at `low` and `lowest`: a missile's launch cloud, the dust of a blow on the ground, and the dust of a blast with nothing
  burning.

## What it is given

It is given what this mod knows: the wind (Natural Weather's, or the one this mod makes up for each place and half
hour, as `breeze` and `wind` say), how damp the air is (Natural Weather's), the colour of the ground's dust, how sooty
each blast burns, whether the pad pours water and how much (Rocket Smoke's settings), and how long smoke is kept: two
minutes after nothing feeds a window, times Rocket Smoke's `hangs`.

The ground and the buildings on it are solid to it, read as a height field. Craft are not.

## Settings

Two settings are its own: `simulated_air` (`true`; `false` makes everything as particles) and `simulated_air_quality`
(`auto`, `lowest`, `low`, `medium` or `high`). Both are on Keystone's page too, as "Fire and smoke as simulated air" and
"How finely the air is worked out", and both take effect from the next flight.

Of the older settings, `quality` caps `auto` (above), `size` sizes the dust of a blow on the ground and of a building
coming down (a fireball is as big as its fuel), `breeze` and `wind` give the wind, and `log` adds the air's own notes.
Most of the others act on the particle engine only: [Settings](Settings) says which.

## Memory, and the first flight

The air's windows live in the graphics card's memory. By the engine's own count a window at `high` takes about 290 MB
for the first and about 170 MB for each after it, and some 26 MB at `lowest`; a launch at `high` holds up to 23 windows
at its busiest. These are estimates, not measured on a small card. A window is let go two minutes after nothing has fed
it.

The first flight of a game can be slower than the next: in tests the smoke's picture took a tenth to a sixth longer.
Why is not yet known. The air's programs are handed to the graphics driver at the main menu, so that it has time to make
its final versions of them before the first flight; whether that helps in play is not known.

## What it costs

On an NVIDIA RTX 4080 SUPER at 1280 x 720, the release build, in frames a second on average: a Kerbal X's launch, its
first 100 s, 128 at `lowest`, 109 at `low`, 74 at `medium` and 39 to 45 at `high`, where the particles
(`simulated_air = false`) run it at 115; the same rocket blown up on its pad 105, 96, 80 and 45 (the particles 74); a
1.5 kiloton ground burst 189, 171, 157 and 130 (the particles 174). [What it costs](What-it-costs) has the rest: the
middle and slowest frames, BD Armory's missiles, the memory, a slower card, and the development builds' figures.

A launch's first minute has short stutters, in the frames where the air's windows are made, merged or let go: at
`high` some 0.6 a second, the longest 91 to 148 ms in the first 100 s of the launches above, and 35 to 64 ms at the
lower levels. Below 30 frames a second the air falls behind
the game's clock: at 20 frames a second its smoke moves at two thirds of the game's speed.

## Known faults

* A pad fire's flame is narrow for its pool: about 4 m wide on a pool of 29 m.
* A launch's cloud on the runway is a little too dark and grey.
* A nuclear cloud's cap stays dark until about 165 s; a real one turns white sooner.
* BD Armory's smoke screens are one soft cloud, not yet a wall to the ground.
* A dark band on the runway at some missile launches is the particle engine's shadow of the sun, not the air's.

## What was tried

Made and tried on Windows 11, Direct3D 11, an NVIDIA RTX 4080 SUPER at 1280 x 720, on development builds from 2026-11-24
to 2026-12-06: launches, pad fires, crashes, a building coming down, a drop on Duna, BD Armory's kinds and its nukes.
The levels' limits were set on that card made slower by drawing every pass several times over.

Not tried: a laptop or any other card; BD Armory, nuclear, fire or missile flights below `high`; time warp with the air;
a flight longer than about three and a half minutes, or a second launch in one flight. [What was tested](What-was-tested)
has the details.
