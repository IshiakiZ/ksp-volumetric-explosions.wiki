# What it costs

## With the simulated air (0.13.0)

The release build, on the PC the air was made on (Windows 11, Direct3D 11, an NVIDIA RTX 4080 SUPER, 1280 x 720), flown
unfilmed on 2026-12-06 with each level set for the flight (`auto` takes `high` on this card). Frames a second: average /
middle / the slowest one per cent, with the test's still pictures left out. The last column is the same flight with
`simulated_air = false`: the particles, as 0.12.0 drew everything.

| What | `lowest` | `low` | `medium` | `high` | particles |
| --- | --- | --- | --- | --- | --- |
| A Kerbal X's launch, its first 100 s | 128 / 159 / 61 | 109 / 116 / 49 | 74 / 80 / 24 | 39 to 45 / 39 to 47 / 13 to 16 | 115 / 132 / 27 |
| A Kerbal X blown up on its pad, the 40 s after | 105 / 149 / 31 | 96 / 114 / 29 | 80 / 89 / 22 | 45 / 47 / 12 | 74 / 82 / 24 |
| A 1.5 kiloton nuclear ground burst 3 km off, its first two minutes | 189 / 213 / 101 | 171 / 189 / 96 | 157 / 175 / 78 | 130 / 135 / 73 | 174 / 192 / 85 |
| Three of BD Armory's missiles fired, 22 s | 132 / 154 / 46 | 134 / 159 / 55 | 125 / 149 / 56 | 122 / 132 / 48 | 111 / 110 / 38 |

* The launch is a heavy one: the test stages the Kerbal X twice 0.6 s apart, so its outer boosters drop while they burn
  and fall back by the pad 14 to 20 s after ignition, and their two or three blasts and their smoke stay in view. With
  no smoke at all (the air switched off) the same launch runs at 152 / 172 / 72. At `high` three flights of it ran at 45,
  41 and 39: the boosters come down differently each time, and the 45 was the one whose boosters made a single blast of
  1.4 t where the other two made two of 3 to 4 t (the 41 was the build that ships, in a game's first flight).
* The longest single frames: the blow-up's blast itself, 200 to 260 ms at every level and with the particles alike (the
  game's explosion and its parts breaking); after it 82 to 151 ms at `high` and 46 to 91 ms below it. A launch at
  `high`, 91 to 148 ms; the burst and the missiles, 18 to 65 ms.
* Graphics memory: a window is the same number of cells at every size, about 15 MB at `lowest`, 32 at `low`, 100 at
  `medium` and 210 at `high`. A launch's first 100 s took up to 0.37 GB more at `lowest`, 0.54 at `low`, 1.7 at
  `medium` and 3.7 at `high` (the particles 0.7 GB); a blow-up, a burst or the missiles 0.05 to 0.8 GB.
* On a slower card: each level flown on the slowest card `auto` gives it to (this card made slower by drawing every
  pass of the air several times over; the game's own picture was not slowed), the same launch's first minute ran at 30
  frames a second at `low` (a card 10 times slower) and 36 at `medium` (4 times slower), the burst at 72 and 86, and
  BD Armory's fire, missiles and smoke screen at `low` at 226, 152 and 265. No real slower card or laptop has run it.
* The same launch's first 25 s with a BD Armory fire lit on its big tank at 2 s, at `high`: 44 / 46 / 14 (a development
  build: 46 / 49 / 14; the two alike until the boosters came down at 20 s, which they did harder in the release's flight).
* Not measured then: any size but 1280 x 720 (since 0.14.2: [on larger screens](#on-larger-screens-0142)), and any other card.

What the development builds measured, on the PC the air was made on (Windows 11, Direct3D 11, an NVIDIA RTX 4080
SUPER, 1280 x 720, `high`, unfilmed), from 2026-12-05 to 2026-12-06. They were taken while the air was still being
changed and are not the release's. Frames a second: average / middle / the slowest one per cent where all three were
noted, with the test's still pictures left out.

| What | Frames a second |
| --- | --- |
| The game alone | about 230 to 310 |
| A Kerbal X's launch, its first 95 to 100 s (four flights) | 32 to 43 / 34 to 45 / 9 to 14 |
| A launch with the release's settings (2026-12-06) | 53 |
| A BD Armory fire on a Kerbal X's big tank as it leaves the pad | 46 / 49 / 14 |
| A Dynawing's climb from the pad to 136 km (215 s) | 112 / 133 / 36 |
| BD Armory's missiles (about 50 flights) | 86 to 157 on average |
| A 1.5 kiloton nuclear ground burst | 147 to 255 on average |
| BD Armory's smoke screens | 239 to 258 on average |
| BD Armory's fires on parts (about 18 flights) | 200 to 300 on average |

The lower levels were flown on the same card made slower by drawing every pass several times over (a Dynawing's
launch, its first 44 s, 2026-12-05): `lowest` on a card 30 times slower 33 / 37 / 8, `low` on one 10 times slower
35 / 40 / 9, `medium` on one 4 times slower 47 / 50 / 14, and `high` on this card 58 / 62 / 18.

What costs the most is the graphics card's work: at `high` a launch steps five to seven windows a frame, and a step
costs about the same whatever the size of a window's cells. A launch's first minute has short stutters, in the frames
where windows are made, merged or let go. The first flight of a game can be slower than the next: in tests the smoke's
picture took a tenth to a sixth longer, for a reason not yet known.

## On larger screens (0.14.2)

The same launch (a Kerbal X's first 100 s, the test's two stagings 0.6 s apart) flown on 2026-12-14 with Volumetric
Explosions 0.14.2 on the same card, at three sizes of the game's window one after another, unfilmed, each level set for
the flight, with the mod switched off (`enabled = false`: the game's own flames and smoke) as the floor. Frames a second:
average / middle / the slowest one per cent, with the test's still pictures left out (the research folder's session
395).

| Window | `high` | `medium` | `low` | mod off |
| --- | --- | --- | --- | --- |
| 1280 x 720 | 34 / 34 / 10 | | | 122 / 135 / 60 |
| 1920 x 1080 | 36 / 37 / 14 | 62 / 64 / 25 | 80 / 76 / 37 | 157 / 182 / 75 |
| 2560 x 1440 | 34 / 35 / 10 | 63 / 65 / 25 | 92 / 92 / 45 | 118 / 133 / 62 |

* The air costs about as much at each size. Most of its cost is in working the air out, cell by cell, and a window has
  the same cells whatever the screen; only its picture is drawn per pixel, and that at half size whenever the game runs
  under 50 frames a second (`sharp_when_fast`): at `high` all through the climb, at `medium` while the boosters' smoke
  stands (50 s), at full size by 100 s.
* The PC was busier that day than for the table above: with the mod off the launch ran at 118 to 157 where 152 before,
  and at `high` at 34 to 36 where 39 to 45. Read each row against its own floor, not against the other table.
* Graphics memory does not grow with the screen beyond the picture's few buffers: the windows are the same cells at every
  size. (The card held 11.9 to 15.6 GB before each flight that day, the game and the other programs open, so the
  flights' own figures are not given here.)

## The particle engine

The rest of this page is the particle engine's, which makes everything where the air does not run, each measure dated.

Measured on an Apple M5 Pro at 1280 x 720 on 2026-10-07, with Scatterer, EVE, TUFX and Waterfall installed
(they alone took the game from about 115 frames a second to about 79), with a 4-tonne fuel fire (8,000 to
12,000 particles) 30 m from the ship and the camera 70 m from the ship, so that the smoke fills half the
view and the camera is in the edge of it. Frame times are means over 2.5 seconds, taken 2.5 seconds after
whatever was changed (see the last point for why):

* **With nothing going on: 12.6 to 13.1 ms a frame** (76 to 79 frames a second).
* **With the fire, as the mod is now** (that evening, two runs): **17.8 ms** from 2 to 7 seconds after
  the blast (56 frames a second), **15.7 to 16.4 ms** from 7 to 17 seconds, **14.0 to 14.6 ms** from 17 to
  27, and **13.4 to 14.3 ms** after that (70 to 75 frames a second, against 79 with nothing going on).
* **With the fire, as the mod was that afternoon** (the grids already made in C, the short cuts in the
  walk through the smoke in): 17.9 to 18.2 ms in its first twenty seconds and 16.1 to 17.1 ms after. Half a
  millisecond of what was saved since is the looking ahead (below); where the rest of the later seconds'
  saving comes from was not tracked down, and the ground as it really lies (see [What the smoke does](What-the-smoke-does)),
  switched against the one flat plane it used to be taken as in the same fire, makes no difference that
  can be measured (0.1 ms either way).
* **With the fire, as the mod was early that afternoon** (the three sets of billows already in, the
  grids made in C#, the walk through the smoke without its three short cuts), switched back and forth in
  the same fires: **21.6 to 22.6 ms** (44 to 46 frames a second).
* Where the difference was. **Making the grids in C#** is 75 to 115 ms of processor time for every grid,
  twenty-five to thirty grids a second, and to keep up it was spread over every core the processor has.
  The work is not on the game's own thread, but spread out like that it slowed the game's own threads by
  4.5 to 5.8 ms a frame: more than all the drawing. (Held to four threads it cost the same; to two, 2 ms
  less; to one, 3.5 ms less, but then each grid took twice as long to arrive.) **In C the same sums take
  11 to 16 ms on one thread**, and cost 1 to 2 ms a frame, some 0.5 ms of that for handing the grids to
  the graphics card. Much of the C# time, it turned out, was not the sums but where the numbers lay in memory
  (twenty-two grids side by side, read a cell at a time from each in turn, kept pushing one another out of
  the processor's nearest memory: the C keeps each cell's twenty-two numbers together).
* **Drawing the smoke** is 3.2 to 3.6 ms a frame in the first seconds of that fire and 2.1 to 2.5 ms later.
  Nearly all of it is the walk along each ray, and nearly all of that is reading the billows: in one such
  frame the rays of the half-size picture took 20 million steps between them, 12 million of them in smoke,
  at eleven looks into textures each for the billows alone. The three short cuts (see [How it is drawn](How-it-is-drawn)) save about 0.5 ms a frame of this. The picture they give is the same; see [What was tested](What-was-tested).
  (The third set of billows to each size, put in the same day to make a cloud change shape evenly, is what
  made it eleven looks and not seven: by a measurement of that morning, taken the quick way, drawing had
  been 1.8 to 2.3 ms a frame.)
* **Passing over smoke too thin to see** (`thin`, that evening) saves less than was hoped: 4 to 5% of the
  steps of the walk with `thin` at 1, 5 to 8% at 2 and 10 to 16% at 8, which in this fire is 0.1 to 0.3 ms
  a frame. Most of the walk's steps turned out to be in smoke thick enough to show. (At 1, against the full
  walk in the same frozen frame: the picture differs by 0.05 to 0.08 of a 255th on average, and 0.1 to
  0.7% of the pixels with smoke in them lose a trace of haze.)
* **Each bit of smoke keeping its billows for its own length of time** (that evening; see [What the smoke does](What-the-smoke-does)) costs nothing that could be measured. The walk reads one small texture more for each step in
  smoke (twelve looks for the billows, not eleven): switched off and on three times in one settled fire, the frame
  time differed by -0.12, -0.06 and +0.14 ms, which is what one such switch differs from the next by. The
  library's part of a grid that this adds to took 4.1 to 4.3 ms for 6,000 particles before and after
  (twenty-nine numbers a cell now, not twenty-two). Moving the particles, on other threads, takes 0.8 to
  0.9 ms for 8,000 to 12,000 of them.
* The game's own thread spends **0.35 to 0.9 ms a frame** on the mod (2,000 to 18,000 particles). It was
  1 to 2 ms: more than half of that was the looking ahead, the thousand or so collision queries a frame by
  which smoke finds what it is about to run into. Setting them up took 0.65 ms; it takes 0.14 ms now that
  each is worked out number by number with the mod's own quick square root (the runtime's own costs a
  tenth of a microsecond a call, as this game runs it) and the list is handed to the game whole instead of
  one at a time. The same queries are made as before.
* Sounding the ground costs the game's own thread about 0.1 ms each time (4,225 queries set going; they
  run on its worker threads, and the lattice is made of what comes back on another thread again, 0.3 to
  1 ms there), and happens when a cloud outgrows or drifts off its lattice and every ten seconds besides.
  Made on the game's own thread, as it was first written, the lattice took 2.5 ms: one frame held up each time.
* The first two seconds of a blast are dearer than the fire after it, and were not gone into.
* **Measuring this is easy to get wrong.** Switched off for less than a second, the making of the grids
  seemed to cost 0.3 ms a frame; given two seconds to settle, 5 ms. What costs is not the work but what the
  system does with the processor's cores while it goes on, which takes a second or two to change. Earlier
  figures in this file and in `TODO.md` that put the grids at "about 5 frames a second" were measured the
  quick way and were too low.
* **Engines' smoke and flames (0.4.0)**, where Rocket Smoke and Engine Flames are installed: a Kerbal X
  (seven engines) left the pad at 39 frames a second with neither, 42 with the flames, 38 with the smoke
  and 39 with both, and climbed at 45, 49, 43 and 46 (one flight each way, the game drawing as fast as
  it could). At the end of the climb there were 8,000 particles in five patches of air; the game's own
  thread spent 1.5 ms a frame on the mod. A flame's patch has a grid made thirty times a second; a trail
  that is no longer being fed, four to sixteen.
* **Patches in depth order (0.5.0)**: no difference that could be measured against the old way (51.7 ms a frame
  against 53.4, a fire's smoke held still, in a development build that ran at 45 to 64 ms a frame whatever was
  drawn). By what it does: two or three changes of picture a frame instead of one per patch (each about 0.15 ms
  on this Mac), one more number written per pixel per patch, and one picture the size of the screen cleared and
  read while a ship's flame is in view. Memory: the shared half-size picture holds as many slots as there are
  patches in view (one, two, four, eight or sixteen; 640 by 360 each at 1280 by 720, 10 bytes a pixel), let go
  five seconds after it is no longer needed.
* **Wakes (0.5.0)**: too little to measure. A ball half a metre in radius sent through the middle of a small blast's
  cloud every two and a third seconds, the three wake settings off and on in turn, five seconds each, three times
  (2026-10-10, the frame limit off): 34.0 ms a frame off against 35.0 on, within what the game's own frame time
  wandered by between rounds of the same setting (33.3 to 35.4); the mod's own work on the game's thread (0.35
  to 0.81 ms), on its other threads (0.36 to 0.55 ms) and for each grid (9.8 to 11.1 ms) the same either way.
  Splitting is held to 150 puffs a frame and to once for each puff (split again while still in the way, the same
  ball took the patch from 4,500 puffs to 27,000 in fifteen seconds), a patch keeps at most eight wakes, and the
  shader looks at them only inside a box round them all.
* **A fire left burning on the ground** (0.6.2 lets it burn three times as long and more): by day nothing that one
  run against another can tell; by night perhaps a frame or two a second. Each a blast beside the pad in a scene
  loaded afresh, seen from 150 m, the frame limit off, a picture taken at each mark (2026-10-10, development build,
  frames a second since the mark before):
  * 400 kg by day, the pool alone. The fire as it was (out after 10 s): 38.0, 40.9, 44.8 and 42.2 at 12, 16, 20
    and 25 s (3,300 particles falling to 2,800). The fire as it is (out after 33 s): 38.1, 40.9, 44.1 and 43.7 (3,700).
  * Four tonnes by day, the pool alone (out after 87 s): 41.0 to 43.5 from 20 to 60 s with it burning (9,350
    particles falling to 6,000, the fire's own some 2,000 of them), 40.3 at 75 s as it died down, 42.5 at 90 s with
    it out; 40.4 before the blast.
  * Four tonnes by night, the pool alone: 35.3 to 39.5 from 20 to 60 s with it burning; the fire as it was, in a
    scene of its own, 38.8 and 38.5 at 30 and 40 s with it out. (By night the pool's light on the ground is a real
    lamp, and Natural Light's exposure follows the fire.)
  * **What the patches round the pool cost: nothing that can be told.** They add 800 to 900 particles to a 4-tonne
    blast's 8,600. Switched back and forth in one sitting (`TestBlaze` 0 and 2, the same blast three times each way,
    alternately, the frame limit off): 45 to 47, 45 to 46 and 43 to 46 frames a second with them over the first
    forty seconds, 45 to 47 and 42 to 45 without (a third run without them read 33 to 41, having idled at 39 before
    its blast where the others idled at 53 to 56). The first comparison, of two runs forty minutes apart, had read 1
    to 5 frames a second against them: the game's own rate moves by more than that from one hour to the next.
  * What bounds it: spills that overlap burn as one pool (a rocket blown up tank by tank in one place used to leave
    up to eight pools on the same spot, each sending up bits as if it were alone, 220 a second at most apiece), a
    patch of air still has no more than eight fires, and patches are left out when six are burning already.
* Without the four visual mods none of this has been measured.
* Lower `quality` if it is too heavy: it thins the particles and shortens the walk through the smoke.

## The library's second use: pictures read back without waiting (2026-10-18)

The library built for the grids (`vfxgrid.c`) now also holds an asynchronous read of pictures from the graphics card for
OpenGL (`asyncread.c`: the copy begun on the render thread into a pixel buffer behind a fence, collected a few frames
later when the fence has passed), which Unity 2019.4 does not have there. Keystone's read-back takes it by name, for
Natural Weather's shadow at the craft and Natural Ocean's white water: measured on the Mac, their main-thread time went
from 7-8 ms a frame each (35 ms at worst) to what it is with the read left out. Nothing of this mod changes; with the
library switched off (`native = false`) or not there, those mods read as before.

## The smoke's shader without its testing switches (2026-10-18)

The smoke's shader carries the code of two switches that only a development build ever sets (its test views and its rounds of
marching). That code costs the card even where it never runs. So the shader is packed once more from the same text with those
two held at nought, and the smoke is drawn with that copy whenever neither is set: the walk 6-17 % cheaper in the rendering
research's lab, the picture the same to the bit (`research/rendering/experiments/smoke-shader-variants.md`). Seen in the game:
a rocket's flames as before. The copy's Direct3D version is built on the PC with the rest.

## The game's own thread spared (2026-10-18)

Measured on the Mac in fresh games (a first explosion and a first lift-off are first-time work that only a fresh game shows)
and on climbs, with the development build's marks through the mod's frame:

* **The first explosion of a flight** stalled the game 179-183 ms: its shaders' programs are now made as they load, and a
  fuel crash is set off out of sight beyond the horizon at the scene's start (with a faint light, so the card builds its lit
  kinds then): the first real one's worst frame is 40-51 ms, like the rest.
* **Patches' grids and textures kept** for the patches to come (a patch is some 15 MB of grids and eleven volume textures)
  and a patch's worth made ahead on a worker while there are patches: three begin in the one frame at a lift-off.
* **Grids handed to the card from its own thread** on OpenGL (the library's `volumesend.c`): Unity's `Apply` of megabytes a
  frame filled its queue to the render thread and the game's thread then waited 10-18 ms; now a memory copy, 0.2 ms a grid.
  The library needs each texture's name on the card, which asking for stalls the game while anything is drawn; so the
  textures of **nine patches** are made and named at the scene's start (six were too few: a climb has up to seven patches,
  and a ninth of its grids went the slow way, 5-17 ms of a frame each; now 8 of 1687).
  Since the evening of 2026-10-18 the render thread sends them through a buffer of the card's own (a pixel unpack buffer,
  made anew each frame), which the card copies from in its own order: sent straight from the library's memory, a texture
  the card was still reading for an earlier frame could hold the render thread up (4.1 ms for one 0.25 MB texture on a
  climb). On four climbs taken in turn: 0.47 ms of the render thread a frame against 0.74, no texture waited, the frames
  alike.
* **A new patch made cheaper:** the library keeps two ended patches' work areas (23 MB each, cleared as they were made:
  0.5-5.5 ms of the game's thread at every new patch, and a climb begins one every three or four seconds), and the kept
  arrays are cleared on a worker as they are put away: in a climb's new patches the library's part 2.7 ms to 1.9 on
  average, the arrays' 0.9 to 0.6.
* Smooth Running, where it is installed, compiles this mod's lift-off code ahead too (a few seconds into the first flight).

## A big fireball laid over two frames (2026-10-24, the PC)

A crash's worst frames on the PC (Direct3D 11) had the explosions mod's part at 11 to 32 ms, most of it a new blast's
first step, and most of that its fireball: some 9,700 bits for a fuel tank's (R 19 m), each laid with its own way, reach,
heat and smoke, 10.2 ms of a 13.7 ms step. Now a fireball of 2,400 bits or more is laid half at its blast and half at the
patch's next step, the frame after, each bit of that half moved on, cooled and aged by the time between, as if it had been
laid with the rest (Site.HalfLaid, Aged): the same blast, 6.7 ms and then 6.2. Filmed both ways with every frame from 85 m
(tools/dev/windows/blastfilm.py, `whole=1` for the old way): no flicker in either, the flash, the bright core two frames
later and the fireball's growth the same frame for frame, the smoke column the same in character. (The development build's
`Site.Whole` switches it back, to set the two against each other.)

## BD Armory's explosions laid as ours (2026-11-03, the PC)

On OpenGL at 1280 x 720 (an NVIDIA RTX 4080 SUPER), BD Armory's explosions set off beside the pad and filmed with every
frame (the filming itself takes some of each frame): a 40 mm shell's burst, a 155 mm shell's, a 500 lb bomb's and forty
small shells in four seconds took about 19 to 22 ms a frame laid as ours, against about 15 ms for the same shots drawn
BD Armory's own way. On Direct3D 11 the 40 mm burst, the bomb and the fight took 17.6 to 18.2 ms a frame laid as ours,
filmed the same way. A small shell's burst is laid with a few dozen bits, no shock front and no rising heat, and opens a
patch of air of its own only where there is one to spare; past `bdarmory_most` a second (40) BD Armory's own show. See
[What was tested](What-was-tested).

The embers a fire on the ground sends up (0.10.0) cost nothing that showed: a 4-tonne fuel blast's fire timed from 120 m,
12.2 ms a frame the median and 18.8 the 99th hundredth with them, 12.1 and 19.5 before they were made.
