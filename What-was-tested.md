# What was tested

All on KSP 1.12.5 (Steam, macOS, OpenGL 4.1) on one machine, with Scatterer, EVE, TUFX and Waterfall
installed, by setting explosions off with development commands and recording frames. Everything below
was done on 2026-10-07 with the mod as it is now, and the game's log had no error from any of it:

* Kerbin, on the launch pad by day: 400 kg and 4 tonnes of fuel and oxidiser; solid propellant,
  monopropellant, a battery bank, a xenon tank and fuel alone; a slow crash; a part burning up in the air.
* Kerbin by night; at the sea's surface, and 3 m under it (2.3 km east of the pad).
* Duna (thin air without oxygen), the Mun (no air) and orbit round Duna.
* A 20-part, 22-tonne rocket and a 51-tonne one destroyed part by part through the game's own explosion
  call, which is the path a real crash takes; and two real crashes, a rocket flown into the ground under
  power at 763 m/s and at 480 m/s.
* Explosions beside a rocket in flight: at 230 m/s (1.5 km up), 330 m/s (5 km), 480 m/s (9 km) and
  800 m/s (26 km, where the game moves the world past the ship instead of the ship through the world),
  that last one with a crew aboard and the portraits showing; and the rocket itself destroyed at
  900 m/s, 31 km up.
* The camera drawn in from 110 m to 14 m and out again, and out from 60 m to 1.5 km and back, across
  the distance (400 m) at which the game changes from its near camera to its far one.
* A rocket launched up past a hanging cloud of smoke.
* That evening, with the ground taken as it really lies: 400 kg fires on the long ramp of the launch pad,
  in the middle of it and three metres from its side wall (with the ground taken the old way and the new
  in turn: the old way the smoke stops level with the top of the wall, the new way it comes over the edge
  and lies on the ground below); on a mountainside sloping at 18 degrees, a 400 kg fire, the same in
  still air for forty seconds, and a dry crash at 70 m/s (the low smoke left by it moved some twelve
  metres downhill in fifteen seconds); the pad scenes, the sea, Duna, the Mun, Laythe and the night again;
  the 22-tonne rocket destroyed part by part; a real crash at 769 m/s, which happened to come down on a
  hillside (its cloud lies along the slope); explosions in flight at 1.5 km and at 26 km. The lattice
  agreed with a careful sounding of each of its 4,225 points everywhere it was checked (but for the two
  points on the pad that a thin mast had been taken out of, on purpose), and the library and the C# made
  the same grids on flat ground, on the ramp and on the mountainside (at most 1 part in 65,535 apart, in
  10 to 310 cells of 262,144).

What those turned up, and what was done about it:

* **From further than about 400 m the smoke was speckled, with a ragged outline.** That far off it is
  the game's far camera that draws it, which has none of TUFX's smoothing between frames to hide two
  things: steps through the smoke that grew with distance without limit (6 m long from 1.5 km), each
  pixel starting somewhere else along its first, and an enlargement from half size that, over ground
  seen at a slant, was no enlargement at all but squares two pixels wide. Both mended.
* **From close by, windows clean through the smoke with hard edges.** A ray that began in the thin skirts
  of a cloud used up all its steps there and never reached the body of it. Mended; and where a ray must
  lengthen its steps, the billows there are now read more coarsely to match, instead of being caught or
  missed by chance (which showed as speckle, and as rows of dots along thin walls of smoke).
* **In thin air a blast was a scatter of separate balls**, not a cloud: the same number of puffs, thrown
  nearly twice as far. Each now spreads as much wider on the way, and no thicker for it.
* **The fire of something that blew up at speed** left its light behind as a glowing ball where the
  blast had been; the light now goes with the fire. And a cloud flying fast used to stand still between
  one grid and the next and then leap; its box now goes along with it.
* **In the first half second of a very hard crash** the top of the dust was cut off flat, the grid not
  reaching that far up. Mended.
* The development command that sets test explosions off took "east" to mean west. Mended. (So wherever
  an earlier note says something was tried at sea, it may not have been.)

**Steadiness** (2026-10-07, a 400 kg fuel fire watched from 70 m by a still camera, the game running
normally and every frame it drew kept, 39 to 47 a second, for 22 seconds; four runs): from one frame to
the next the picture changed, on average, by 0.49 to 0.59 (of 255) from 2 to 6 seconds after the blast,
while the fire still burns and flickers, and by 0.45 to 0.49 after that. The worst single frame was 0.90,
in the first six seconds of one run; in the other three runs no frame changed by more than 0.65. The day
before, one run of the smoke as it then was gave 0.46 to 0.50 and a worst frame of 0.59: no steadier,
no less steady, within what one run differs from the next. All of this is with TUFX's own smoothing
between frames switched on, as it is by default.

**Without TUFX's smoothing between frames** (2026-10-07, the same measure, with the mod as it is now):
0.64 from 2 to 6 seconds, 0.59 to 0.60 from 6 to 12, 0.57 to 0.58 after, and the worst frame 0.79 to 0.81;
with the smoothing on, in two runs made the same afternoon, 0.53 to 0.54, 0.48 and 0.45, worst frame 0.64
to 0.71. The hundredth of the picture that flickers most does so by more than 2.3 to 2.8 without it and
1.2 to 1.4 with it. So the smoothing hides about a fifth of the flicker, and half of the worst of it.

**How evenly the shape of a cloud changes** (2026-10-07): with a cloud stopped where it was, so that
nothing changed but the billows taking turns, the picture's rate of change was followed for nine seconds
in tenths of a second. With two sets of billows to a size it rose and fell by a factor of 1.9, every 1.4
seconds. With three it stays between 9.8 and 10.8 (a factor of 1.1), with no beat in it.

**How long billows are kept** (the evening of 2026-10-07; a 1.5-tonne fuel fire on the launch pad, with
the wind made the same for every run: 3.5 m/s, or none). Two things were measured, each with all the
smoke changing its billows every 2.8 seconds (which is what the mod did from four seconds after a blast
on) and with each bit of smoke keeping them for its own length of time, in the same build:

* *How fast calm smoke changes shape.* The particles were stopped where they were, so that only the
  billows taking their turns changed the picture, and the picture compared with itself half a second
  later (the mean change of a pixel with smoke in it, in 255ths, less the grain of the recording, which
  by itself comes to about 0.4). 35 seconds after the blast in the wind: 3.8 before, 1.1 now. In
  still air: 3.6 before, 0.7 now; and at 60 seconds 3.6 before, 0.6 now. So smoke drifting on a light wind
  changes shape about three times more slowly than it did, and smoke hanging in still air five to six
  times. (At 40 seconds, in the wind, 56% of the puffs were keeping their big billows for 9.5 seconds and
  43% for 19; in still air 29% for 19 seconds and 70% for 38.)
* *How far billows are drawn out.* For every cell of the grid with smoke in it, how many times longer a
  lump of the big billows' pattern lay over the smoke than it should was worked out from where the smoke
  there "was". Before: more than twice as long for 14% of the smoke 4 seconds after the blast, and for 39%
  of the fastest tenth of it; at 6 seconds 5% and 17%; from 9 seconds on, next to none. Now: 2% and under
  1% at 4 seconds, 3% and under 1% at 6. **But it is the other way round later:** while the smoke is
  settling on to longer times, some of it shows billows drawn out more than twice that would not have
  before: 5% of it at 9 seconds, 10% at 14, 2% at 25, 1% at 40 (in still air, from 25 seconds on, under
  1%). That is the price of keeping them longer. Letting the air pull them only two thirds as far before
  they are replaced was tried: 6% at 14 seconds, but at 40 seconds in the wind nine tenths of the smoke
  was then keeping its billows for 9.5 seconds and almost none for 19.
* How evenly a cloud changes shape is as it was: the test above ("How evenly"), run again that evening,
  gave 6.1 to 7.9 with each bit of smoke keeping its own time and 5.9 to 7.9 with all of it keeping the
  same, and a faint beat in both (the rate of change repeats itself by 0.3 at most, where 1 would be a
  perfect beat).
* How jerkily the picture changes from one frame to the next is as it was too (how far each frame is from
  half-way between its two neighbours, in a recording of every frame of the fire from 2.5 to 9 seconds:
  0.53 and 0.54 now, 0.52 before, of which 0.31 is the grain of a picture in which nothing moves).

Not judged by eye by anyone but the mod's author, in still frames: whether the quicker changing of the
fastest smoke in the first seconds looks right in motion is for whoever plays it to say.

**That the short cuts in the walk change nothing** (2026-10-07). The smoke was drawn twice in the same
frame, into two pictures, with the short cuts and without, and the two compared pixel by pixel: 33 frames
from twelve kinds of scene (a 4-tonne fire from 70 m and from inside the cloud, a 400 kg fire from 40 m,
fires seen from 380 m, 900 m and 2.6 km, at night, solid propellant, a crash thrown along at 220 m/s,
Duna, the Mun, orbit). With both ways in one shader program, so that the graphics card rounds the same sums the same
way, **not one pixel differed in any of them**. Between the shader as it ships and the one before it,
which are two programs, up to 1 pixel in 100 of the smoke differs, by at most 0.015 where white is 1:
which is also what the old shader differed from itself by when it was built into two programs (up to 1
in 170, by at most 0.008). That much is the graphics card's own rounding.

**That the library makes the same grids as the C#** (2026-10-07, and the development build can repeat it
at any time: `dev_fx_call {method: NativeCheck}`). One grid made both ways from the same particles, at
four moments of a 4-tonne fire: the smoke, the flame and the smoke towards the sun differ by at most 1 in
65,535, in at most 425 of the 262,144 cells; the light of the sky, the heat and the smoke round about
differ nowhere, or by 1 in 255 in one or two cells; which way the smoke is going and the map of clear air
differ nowhere; where the smoke "was" differs by at most the last place of the number handed over. (The same
sums, but the game's runtime carries some of them at higher precision on the way, so the last place can
round differently.) The library was also run on made-up clouds with deliberately wild particles (no
number at all, infinities, ones a million kilometres off) under the compiler's checks for stepping
outside its memory: none.

**Eve, Laythe and Jool** (2026-10-07; a lander set down there with a development command). On Eve by day
(air 4.9 times Kerbin's at sea level): a 400 kg and a 4-tonne fuel fire; the blast is stopped short and
the fireball goes up as a tight mushroom. On Laythe (0.6): a 400 kg fire on a hillside. Nothing wrong
was seen in either and the log was clean. In Jool's upper air, 130 km up (0.024): the fireball and the
burning pieces look right, but see [Limits](Limits) for what the old smoke does.

A fault found on 2026-10-06: every few frames the game draws the kerbals' portraits in the middle of the
frame, and the mod took that for the frame's real drawing. With a crew aboard, clouds were then put where
the world had been a frame earlier, every few frames. Fixed. At 800 m/s with a crew aboard, a fire
followed frame by frame kept its place to within what the game's own physics steps allow (the ship
moves one or two of them to a frame, and everything that stands still in the world is seen to move
unevenly by as much).

**Solid things** (2026-10-07): with a fire set right beside a rocket on the pad, 1 or 2 of about 5,600
sampled smoke particles lay inside something solid with `collide` on, against 3 to 8 with it off. The
obstacles there are thin; it has not been tried in or against a building.

Not tested: Linux; Windows in either mode; other graphics cards; Parallax; a Mac with an Intel processor;
very long flights; anything without the four visual mods since the smoke was reworked. After the changes
of the afternoon of 2026-10-07 (three sets of billows, the short cuts, the library) these were gone
through again with the mod as it then stood, and the log was clean each time: the pad by day (400 kg and
4 tonnes, from 70 m, 28 m and 140 m) and by night, the kinds of propellant, the sea, Duna, the Mun, orbit,
the zoom out to 1.5 km and back, the 22-tonne rocket destroyed part by part, a rocket flown into the
ground at 758 m/s, and explosions beside a rocket in flight at 1.5 km and at 26 km (800 m/s), with the
rocket itself destroyed at 31 km (904 m/s). Not again: the 51-tonne rocket, the zoom in to 14 m, the
rocket launched past hanging smoke.

**Version 0.4.0** (2026-10-09: engines' smoke and flames, the turned grid, the mirror put right). With the
mod as it is now, on the development build and again on the release build, and the game's log clean of
anything of the mod's each time:

* An explosion: 4 tonnes of fuel and oxidiser beside the launch pad's water tower, watched from three
  sides for ten seconds. It is as it was, and lies round the tower on the side it is on. Nothing else of the
  list above was gone through again for 0.4.0: the changes to the air that an explosion uses are the mirror
  (which way each patch's first axis points) and nothing else, but that one goes through everything.
* Engines' smoke: the test rocket (a Swivel and two solid boosters) from the pad to 30 km, and a Kerbal X
  (seven engines), by day; the test rocket by night; a solid booster under a heavy tank; all with the
  ascent flown by the AI Bridge's own program. Looked at in stills from the chase camera, from the pad and
  from half a kilometre and a kilometre off, and frame by frame (films of six seconds of the climb, as
  the game ran them) for the head of the trail against the flame.
* Engines' flames: a Mainsail held on a test stand on the pad, at 400 m, and at 12, 18, 26, 30 and 80 km;
  a hydrogen engine, a solid booster, a small upper-stage engine and a four-nozzle cluster at 400 m; and
  the flights above.
* The test rocket blown up part by part seven seconds into its climb, its engines burning, through the
  game's own explosion call: the fireball and its smoke in the rocket's own trail. (The first time, the
  flames mod asked for the flame of an engine that was no longer there; mended, and tried again.)

What that turned up is on [the page about engines](Engines-smoke-and-flames). **Not tested:** a landing
under power, a plane, two rockets in the air at once, an engine still burning as its stage is cast off,
other worlds than Kerbin, Linux, Windows.


**Version 0.5.0** (2026-10-09, the same afternoon: young smoke that rides with the ship, and the pads' flame
trenches). On the development build, with Rocket Smoke 0.2.0 and Engine Flames 0.2.0, each looked at in
films of the game as it really ran (live, 20 to 30 pictures a second):

* The test rocket held down on the pad at full thrust for nine seconds, seen across the pad from the east:
  the smoke comes out of both of the trench's ends and rolls out north and south; the deck stays clear.
* The test rocket from the pad to 34 km by day, from close behind and below (films of ten seconds of the
  climb, sixteen frames in a row looked at side by side for the head of the column against the flame),
  and the same with the billows switched off (which showed that a first try's string of beads under the
  flame was the puffs themselves, now close enough together to make one column). Over 30 km there is no
  smoke, as there should not be.
* A solid booster under a heavy tank, from the pad; the test rocket at night (the trench's ends glow, and
  the clouds out of them are lit from inside).
* The test rocket with Engine Flames switched off (the game's and Waterfall's flames, Rocket Smoke's smoke).
* What it costs: the test rocket launched twice with the young smoke and twice the old way (the switch
  `TestYoung`), the frame limit off: 44, 47 and 52 frames a second on the pad, at 6 to 10 s and at 12 to 16 s
  into the climb, against 45, 45 and 51.

* Later the same afternoon, the lamps and the shadows: the night launch again with the scene's lamps on the
  smoke (set beside the same launch without them: the foot of the column is lit, no longer black); the
  trench clouds of the held test rocket seen from 140 m up in the late afternoon sun, and a launch seen from
  above, for the smoke's shadows (they fall away from the sun, as dark as the game's own shadows round them,
  and the smoke is not darkened by them). Every shader was compiled with `glcheck` before it went in (the
  first packing of the lamps was drawn solid pink for a minute: the reason for `glcheck`).
* Young smoke raising dust off bare ground: a lander fired held on a mountainside on Kerbin and on Duna's
  ground at night. Neither showed it (the landers lay on their sides, their jets along the ground, and Duna was
  dark): **not seen working yet**.

**Version 0.5.0, the evening** (2026-10-09: the patches put on the screen in depth order, a fireball's smoke, the
smoke of a burning wreck, wakes). On the development build, frame by frame (frame-locked films at 30 and 60 pictures
a second), each comparison in a scene loaded afresh or, for the depth order, the very same moment drawn both ways:

* **Depth order.** A crash like the one in the user's film (the test rocket thrown at the ground at 110 m/s, 35
  degrees down, beside the assembly building), its smoke held still four seconds in (`TestFreeze 3`) and drawn in
  turn the old way (`TestLayers 1`: the patches laid over one another in the order the game sorts them; and `2`:
  each patch put on the screen by its own box, as before), the new way, and with each patch in a colour of its own
  (`3`, sorted; `4`, the old order). In the old order a second patch's puffs, lying behind the main cloud, showed
  over it as specks; in depth order they are hidden. In that crash they were dark smoke on dark smoke and hard to
  see in true colours; the case of the user's film (pale puffs over black) is the same fault. The test rocket's
  engines lit behind the black cloud of a 4-tonne blast between it and the camera, the smoke held still: in the old
  order the ship's patch (its flame and young smoke) was drawn over the cloud in front of it; in depth order it is
  hidden. The game's log had no error; nothing was drawn pink.

![The test rocket's engines lit behind the black cloud of a blast between it and the camera, the smoke held still. Left: the patches laid over one another as before 0.5.0: the ship's patch, its flame and young smoke, drawn over the cloud in front of it. Right: in depth order](img/explosions-depth-order.jpg)

* **What depth order costs**: nothing that could be measured. A 4-tonne fire beside the pad, its smoke held still,
  the frame limit off, the new way and the old switched every five seconds, three times each: 51.7 ms a frame against
  53.4 (the game ran at 45 to 64 ms a frame that evening whatever was drawn, with every helper's mods in the
  development build, so a difference under a few milliseconds would not show). By what it does it should cost a
  little less than before with several patches (two or three changes of picture a frame instead of one per patch)
  and a little more with a ship's patch (one picture the size of the screen cleared and read).
* **A fireball's smoke.** A 4-tonne blast of fuel and oxidiser beside the pad by midday, the old way (`TestSoot 1`)
  and the new, each in a scene loaded afresh, filmed from 150 m, five times as the causes were found one by one: the
  old fireball was spotted all over with dark balls from a quarter of a second on. They were three things: the soot of
  the fireball's own outermost bits (dark within a quarter of a second, each a dense ball two metres across with
  flame between it and the next), the trails of the burning pieces the blast throws out (black within a fifth of a
  second, while still inside the fire), and the dust the blast raises off the ground (some 900 dense dark balls thrown
  out in a third of a second, those thrown up passing in front of the fire). Each is now as described under [What the
  smoke does](What-the-smoke-does) and [Real crash smoke](Real-crash-smoke). The new fireball stays luminous
  through its first second, its dark gathering softly at its edges and its foot, a few separate puffs left at its top
  edge in the first second.

![A 4-tonne blast of fuel and oxidiser, 0.6, 1.0 and 1.6 s after it went off, each in a scene loaded afresh and seen from 150 m. Above: as before 0.5.0. Below: as it is now](img/explosions-fireball-soot.jpg)

* **A crash's smoke.** The "side" shot of the user's film (the test rocket thrown along the runway at 80 m/s, 5
  degrees down), twice with the new smoke, set beside the film's own frames at the same moments: the dark balls that
  sat along the runway (burning pieces' smoke) are gone, and the cloud is one mass with a soft trailing wisp. In the
  first of the two a tank split open as the wreck slid and left a row of round white balls behind it (its spray,
  thrown out as an engine's smoke): changed to a low mist that thins away, and not seen since (the second crash had
  no such leak).
* **Wakes.** The AI Trainer thrown level along the runway at 100 m/s through the cloud of a 2-tonne blast 150 m
  ahead, the wakes on and off, from the side, from behind, and with the wakes shown in colour (`TestView 17`: red
  where a tunnel has cleared the smoke, green where the turning air winds it): each pass split 135 to 226 puffs, and
  the patch kept a wake for the craft (1.7 to 1.8 m wide, its air turning at 25 m/s at the edge) and one for each wing
  tip (0.5 m wide, 3 to 17 m/s by the lift), and the colours lay where the plane had flown. But in four passes the
  plane, having no thrust, sank to the foot of the cloud or under it, and a tunnel through the dense foot of a black
  cloud cannot be seen from the side; from behind the camera was too far off and not in line. **A picture that shows
  the tunnel and the swirl plainly has not been made yet.** Nor has the rocket climbing through a cloud: in two tries
  the wind carried the cloud off the pad before the rocket rose (the next try is set up with the air held still,
  `TestWindSpeed 0`, and thinner smoke).

**Version 0.5.0, the night** (2026-10-10: the wakes shown, the patches put on the screen with no order, the kinds of
source). On the development build, frame-locked films at 30 pictures a second, every run in a scene loaded afresh:

* **Wakes.** The AI Trainer, its engine lit and the cruise autopilot holding it level at 130 m/s (and at 70), through
  the upper part of the cloud of a 900 kg blast set off 30 m over the runway 300 m ahead seven seconds before (the
  cloud's middle found with the development call `Cloud`, the craft aimed six tenths of the cloud's spread above it),
  in still air (`TestWindSpeed 0`) and with the smoke at `thick` 0.6; the three wake settings on, and in a scene of its
  own off; filmed following it 26 m behind, from a camera on its way 60 m short of the cloud, and from the side 60 m
  off. Following it the wakes make the plainest difference: with them the craft is seen through its own tunnel as it
  goes through the cloud, and once the camera is in the smoke the runway shows down the tunnel ahead; without them
  the craft is lost in the cloud. From behind, the first films showed the tunnel as a clear disc, and four seconds on
  the billows round it wound into rings like a record's: that winding is now held to a fifth of a turn, and the wake
  churned instead. With that, and with the wake carried down by the wings' downwash, the tunnel from behind is a
  smaller, ragged, lighter patch drifting down (without the wakes the craft's own push and jet leave a fainter mark of
  their own). From the side, in that black column 25 m across, the tunnel cannot be seen; a wisp dragged out after
  the craft can. The wing tips' spirals were faint in every film. The patch kept a wake for the craft (1.8 m wide,
  its air turning at 17 to 30 m/s) and one for each tip (0.5 m wide, 20 to 27 m/s by the lift).

![The AI Trainer at 130 m/s through the upper part of a blast's black cloud, each side in a scene of its own: left without the wakes, right with them. Top: followed from 26 m behind, 0.07 s after it reached the cloud's middle. Middle: 0.2 s after, the camera itself in the smoke. Bottom: from a camera on its way 60 m short of the cloud, 0.8 s after it passed the middle, the middle of the picture enlarged twice](img/explosions-wakes.jpg)

* **A small piece.** `TestMover`'s ball, half a metre in radius, at 60 m/s through the middle of a 500 kg blast's
  cloud beside the pad, again and again, seen from the side 42 m off and down its way 45 m off: no tunnel could be
  seen either way (a hole a metre wide in twenty metres of black smoke); it split 158 puffs in its first passes. (In
  the first films it went through the middle of the patch's box, above the cloud; it now goes through the cloud's own
  middle, and there it showed the splitting running away: a puff split again and again while still in the way, the
  patch went from 4,500 puffs to 27,000 in fifteen seconds. A puff is now split once.)
* **The pale spots inside the black cloud as the test rocket climbs through it**, held still (`TestFreeze 3`) and
  looked at with each patch in a colour of its own and with the depth view (`TestLayers 6`): they are the rocket's
  own white smoke, lying nearer than the black smoke's own depth there (about 3 m nearer at the brightest spot, each
  spread over 3 to 4 m along the line of sight), near the top of the cloud, where the black in front of it is thin
  and the rocket's jet has blown the black smoke aside as it climbed. The same moment laid the old way (in depth
  order, mixed where close) and the new (no order) shows them alike: it is what is there, not the putting together. The test rocket lit behind a blast's fire, held still,
  is hidden as it was in depth order (and shows through in the old order and the old way, as before).
* **What the wakes cost**: too little to measure (see [What it costs](What-it-costs)).

**Version 0.5.0, the wind** (2026-10-10: the made-up wind still nine times in ten, the wind near the ground held back by
it, the weather's own wind at each height). On the development build, frame-locked at 12 pictures a second for 40 s,
each in a scene loaded afresh:

* **A 2-tonne fuel blast beside the pad** in still air, in a light wind (1.5 m/s at 10 m, `TestWindSpeed`) and in a
  rare strong one (8 m/s), seen from 170 m. In still air the cloud goes straight up as a column and stands there; in the
  light wind its column stands nearly upright for its first fifteen seconds (its own rise is far stronger) and leans
  over only higher up later, drifting off at about a metre a second; in the strong wind it is bent over at once, its
  fire on the ground leaning with it, its smoke streaming low downwind, and it is gone from sight within half a minute.
  No puffs were flung about by gusts in any of them.
* **The test rocket launched** in the same three: its trail stands straight in still air, its pad cloud drifts a
  little in the light wind, and in the strong one the trail is bent over and the pad cloud streams away.
* **The weather's wind at the pad** (Natural Weather 0.2, as `Sources.Wind` gives it, every quarter hour for six hours,
  development call `WindDay`): 0.4 to 1.8 m/s at 10 m, 0.3 to 1.4 at 2 m, 0.4 to 2.0 at 20 m, gusts of 0.3 to 0.6:
  light air all day, in which smoke drifts gently. Not too strong near the ground (the weather mod's own run of eight
  days at the pad found the air at 2 m still more than half the time).

![A 2-tonne fuel blast beside the pad, 5, 15 and 35 s after it went off, each row in a scene of its own: in still air (top), in a light wind of 1.5 m/s at 10 m (middle) and in a rare strong one of 8 m/s (bottom), blowing to the right](img/explosions-wind.jpg)

**Version 0.5.0, the fire** (2026-10-10: flames instead of a glow, fires standing on the ground and on ships). On the
development build, frame-locked at 30 pictures a second, each old-against-new pair as two scenes loaded afresh, the old
fire drawn with `TestFire 1`:

* **A 1-tonne fuel blast and the fire it leaves**, on open grass south of the pad and on the pad, in still air, from 70 m
  and from 35 to 40 m, over 16 s. The old fireball was a soft luminous glow, and once it had burnt out the smoke went on
  glowing orange all through for seconds (the "warm orange glow"). The new one is as luminous in its first second, with a
  white-hot core; by its second second it is a mass of orange flames with sharp-edged folds and dark creases between
  them; once it has burnt out the smoke no longer glows, and the fire it leaves burns on the ground as a small bright fire
  with tongues, its foot on the ground and its smoke above it. A first cut, which tore all but the thickest flame into
  tongues, made the young fireball smoke with a few bright patches in it: retuned so that most of the flame burns whole.
  The fire left on the ground is often hidden by the blast's own smoke, still low around it for its first ten seconds.
* **A fire on a ship.** The test rocket on the pad with a fire 0.6 m wide on its hull (`TestBurn`): told as an engine's
  jet (as Fragmentation's burning wreck is now) it is a torch standing off the hull with a big cloud of black smoke; told as
  something burning (`ExhaustKind.Burning`), flames on the hull where it burns, with a plume rising from them. A first
  cut gave too little flame, mostly smoke: three times the flame now.
* **The foot of a fire on the ground**, the grids made by the C# so as to set the old way (`TestFoot 1`) against the new in
  one scene: in the two tries the fire lay behind the pad's raised edge, or had burnt out, by the time the camera came to it;
  the new fire is seen with its foot on the ground in the films above, but **the same moment drawn both ways has not been
  shown yet**.

![A 1-tonne fuel blast on open grass, each picture in a scene of its own: left the fire as before, right as it is now. From 70 m, 1.2 s and 2.2 s after it went off; from 35 m at 2.2 s and at 14 s, when only the fire it left on the ground burns. Bottom: a fire 0.6 m wide on the test rocket's hull, told as an engine's jet (left) and as something burning (right)](img/explosions-fire.jpg)

**Not tested** for the night's work: the final wake (its sink matched to the downwash) from the side (filmed before the
churn, the spirals and the sink) and following (filmed with the sink at half its rate), at 70 m/s with it, the wakes
behind Fragmentation's pieces in a
real crash, kerbals on foot in smoke, the new putting together with more than three patches over one another and from
the far camera, and the kinds of source as Fragmentation will give them (nothing gives `kind` yet).

**Not tested** for the evening's work: the depth order with `half = false` (the slots are then the screen's size),
with more than four patches in view at once (more than one row of slots), at night, from the far camera (beyond
400 m: the depths are kept in sixty-fourths there), and on the release build; the wakes' cost; the predicting and
splitting with Fragmentation's pieces (it feeds only pieces wider than 0.6 m, at most eight); kerbals on foot in
smoke. As for the rest of 0.5.0:

**Not tested** for 0.5.0: anything of the list above that is not about engines (explosions are untouched
but for drawing a ship's patch after the others), the release build, a landing under power, a plane, an
engine still burning as its stage is cast off, two rockets on the pad at once, the Making History launch
sites' pads (found, each with its grate and two ends, but not launched from), other worlds, Linux, Windows.

**Version 0.6.0** (2026-10-10, afternoon, on the Mac: engines' flames made bright, each fuel its own; and the
changes that came from the Windows PC the same day). Development build, the game started afresh on it:

* Engines' flames on the test stand (one engine held burning in mid-air, the camera's exposure held still), each
  set beside the game's own in the same scene: a Mainsail at 400 m, 6, 12, 18, 26, 45 and 80 km; a Swivel at full
  and at three tenths of full; a Kickback; a Vector at 400 m and 80 km and a Mammoth (four nozzles: diamonds in
  each jet); a Poodle at 400 m and 80 km; a Spark; a Nerv at 400 m and 80 km. Frame by frame for a Mainsail over
  36 frames at sixty a second: the flame's whole reach steady to 7 pixels in 1,051, the reach of its white-hot
  part to 29 in 831. A vacuum plume photographed live at 35 frames a second and filmed at sixty: the same size
  (it had been twice as long at the lower rate, before the gas was made to cool by the time gone).
* Lift-off of the three-engine test rocket by day and by night with Rocket Smoke, and a Kerbal X's first 22
  seconds. Frame rates, a Kerbal X from the pad, the smoke on in both, two flights each way: 35.4 and 38.4 frames
  a second in its first four seconds with the game's and Waterfall's flames, 40.7 and 40.0 with these; 40.1 to
  42.7 and 43.5 to 46.2 over the next twelve (an Apple M5 Pro, 1280 by 720, Scatterer, EVE, TUFX, Waterfall,
  Natural Light, Natural Weather). 12,150 particles with ours, about half of them smoke.
* The shaders as they are now packed (each texture's uniform given a location where the driver has the extension
  for that, which this Mac's OpenGL 4.1 has not): all six compile here, with a warning that the extension is not
  supported, and each bundle holds that very text (`tools/shaderpack/glcheck_all.py`). In the game: a 4-tonne and
  a 2-tonne blast by the pad (the volume, the half-size picture enlarged, the shock, the smoke's shadow on the
  pad, the burn mark), nothing drawn pink.
* The library: `grids are made by vfxgrid....dylib` in the log with each system's native calls in methods of
  their own; and the check for a file macOS has marked as downloaded, on two scratch files, one marked by hand.

**Not tested** for 0.6.0: the release build beyond its start, a lift-off and the game's log (see the README's
dates); a flame's look at a landing under power, on a plane, or on another world; a ship of more than eight
nozzles; methane (no engine of the game's burns it); Linux. **Windows: nothing of 0.6.0's flames** (the smoke's
Direct3D shader has not been built from this version: until it is, Windows draws the new gas with 0.5.0's shader).

**Version 0.6.1** (2026-10-10, evening, on the Mac: engines' smoke reworked after pictures the user took of it in
flight: a row of balls behind the flame, a stretch that "generates" and then "becomes different", a dome on the
flame high up). Each of these in a flight of its own on the development build, filmed frame by frame, sixty frames
to the second, from 60 to 150 m behind the rocket:

* A small liquid-fuelled rocket with two solid boosters, flown by the autopilot: at 0.4, 1, 3, 7, 11, 15 and 20 km
  (to 850 m/s), one column from the flame's end at every height, its lumps going back along it from frame to
  frame, no row of balls, no gap where its trail takes over, nowhere wider than its trail. On to 44 km: the smoke a
  thin veil by 26 km and gone by 32, the flame a short bright lobe.
* A Kickback solid booster alone, with fins (to 1,240 m/s at 21 km, flying some way aslant of its own way through
  the air): the same. Where every puff was, written out along the flight line: the young smoke and its trail
  within three metres of one line, of nearly one width, and as much smoke in each to the metre.
* The Kerbal X: the same; 37 and 41 frames a second at 0.5 and 3 km, with 16,000 and 12,000 particles (0.6.0: 24 to
  29 from 6.6 km up, as one of the helpers measured it).
* Lift-off from the pad by day and by night: the trench's ends, the column under the flame lit by it at night, and
  nothing to be seen of the change, as the rocket passes 25 m/s, from copies of the young smoke to a trail laid straight.
* Every shader of every mod compiled as packed (`glcheck_all.py`), after the smoke's was changed.

**Not tested** for 0.6.1: a solid motor still burning above 21 km; a jet pointing far from the way the ship is
going (a landing under power, a plane); other worlds; Linux. **Windows: nothing** (the smoke's Direct3D shader must
be built again from this version on a Windows machine: until it is, Windows draws 0.6.1's smoke with 0.5.0's shader,
in which the trail's cut is the old one and the young smoke does not give way to it).

**Version 0.6.2** (2026-10-10, night, on the Mac: the fire a blast leaves on the ground burns for as long as there
is fuel for it, spills that overlap burn as one pool, and by day spilt fuel burns in patches round about the pool).
Development build, every run a blast set off beside the pad in a scene loaded afresh, in still air (`TestWindSpeed
0`), late in the afternoon (the sun 16 degrees up) or three hours on, at night; pictures from 150 m at twelve marks
between 1 and 60 to 90 s, the fires counted once a second; before and after by `TestBlaze` (1: the fire as it was,
which is 0.6.1's to the last number; 2: the new one without the patches):

* **How long it burns.** 400 kg: out 10 s after the blast as it was, 33 s as it is (reckoned 10.0 and 32.2). Four
  tonnes: 29 s as it was (27.3), 87 s as it is (84.7). (The counts are a second or two late.)
* **Four tonnes by day.** As it was: the fire shows from 9 s at the foot of the smoke, at 20 s a soft blob of flame
  some eleven metres wide and six high with an orange glow in the smoke over it, smaller at 25 s, out by 30 s, the
  column still standing on the spot at 60 s. As it is, the pool alone: the same low mound of flame, some thirteen
  metres wide and six high at 40 to 50 s (its flames go up inside the column), a tongue of flame over it at 60 and
  75 s as the smoke thins, six frames in a row at 45 s alike. As it is, with its patches (as installed by day): two
  fires clear of the smoke 6 s after the blast, three from 12 to 40 s, each with flames eight to ten metres tall,
  going out one by one from 40 s; the pool still burning at 60 s.
* **400 kg by day.** As it was: no fire to be seen at any mark. The pool alone: orange spots through the foot of the
  smoke from 9 to 25 s. With its two patches: a fire at the smoke's edge 3 s after the blast, two at 9 s, low flames
  along its foot to 30 s.
* **Two spills that overlap** (1,333 kg each, 6 m and a second and a half apart, the pool alone): one fire
  throughout, one lamp once the blasts' own flashes had gone, and at 30 to 40 s a bright pool with a tongue of flame
  some fifteen metres up the side of the column.
* **Four tonnes by night** (Natural Light's exposure as the user has it). As it was: the smoke lit orange from below
  until the fire went out, then a grey column in the pad's floodlights from 30 s. The pool alone, as installed by
  night: the pool glowing at the column's foot and lighting it and the ground to 60 s and beyond. With the patches
  (`TestBlaze 3` now): bright fires on ground that stayed black beside them, like glowing shapes; so they are left
  out after sundown.
* The before-and-after sheet on [What the smoke does](What-the-smoke-does) is made of these pictures, eight of
  them, each checked against its caption.

* **The rule that leaves the patches out, run either side of sunset** (2026-10-11, just after midnight; the same 4-tonne
  blast, from 150 m, the sun's height read from the weather's own figures; pictures in
  `~/.ksp-ai-bridge/pictures/fx/sundown/`). As first written the rule was the horizon, and it switched there: four
  fires (the pool and three patches) with the sun 2.9 and 1.1 degrees up, one (the pool) with it 1.1 and 4.0
  degrees down. But with the sun that low the scene is as good as dark already, and the patches were the same
  glowing shapes on unlit ground that they are by night; the pool alone, a degree after sunset, looked right. So the
  rule was moved to **ten degrees of sun**, and run again: at 12.1 degrees four fires, burning in daylight round the
  smoke's foot as they should; at 9.2 degrees the pool alone.
* **What the patches cost, switched off and on in one sitting** (the same blast three times each way, alternately,
  by day, the frame limit off, frames counted over seconds 0 to 40): with the patches 45 to 47 frames a second, 45
  to 46, 43 to 46; without them 45 to 47, 33 to 41 (that run was at 39 before the blast, where the others idled at
  53 to 56: the machine, not the fire), 42 to 45. Nothing that can be told apart; the patches add 800 to 900
  particles to the blast's 8,600.

**Not tested** for 0.6.2: a blast that came in at speed (its patches should lie further the way it was going); a big wreck blown up part by
part; grass (every blast here was on the pad's paving); slopes; other worlds; the release build; Windows and Linux.

**On Windows** (2026-10-09, version 0.5.0 as it stood that evening, release build; Windows 11, KSP 1.12.5 from
Steam on its own Direct3D 11, an NVIDIA GeForce RTX 4080 SUPER, 1280 x 720 windowed; a copy of the game with
no other mods but Keystone, Smooth Portraits, Kerbal Skins, Warm Start and the AI Bridge; a new sandbox save). The shaders were compiled for Direct3D
with Windows' own compiler (`tools/unityshaders/windows.py`) and the library with Microsoft's C compiler.

* The log: `smoke is drawn as a volume (by the shaders built for Direct3D11, from shaders-windows.bundle)`, no
  shader reported unsupported, and at the first explosion `grids are made by vfxgrid.dll`.
* A Kerbal X flown up 600 to 900 m, its engines cut, and let fall by the pad, twice, with pictures every half
  second and, the second time, the game paused at each of the first instants: fire and smoke drawn as a volume,
  the right way up (on Direct3D the rows of the screen run the other way from those of the game's pictures,
  which the shaders allow for), stopping at the ground and at the pad, lit by the sun and the fire, at half size
  and enlarged with the outlines of what stands in it clean; burn marks lying on the grass and the concrete
  alike; the ground ring of the shock front bending the road under it, with nothing of the picture turned
  over or out of place, and the white ring the mod falls back to never seen.
* The library against the C# (`NativeCheck` in the development build, three grids of a fire set off beside
  the pad, 2,434 to 4,146 particles): the smoke, the flame and the smoke towards the sun differ by at most 1
  in 65,535, in at most 1,159 of the 262,144 cells; the sky's light, the heat, the smoke round about, which
  way it goes and whose turn it is by at most 1 in 255 in a few cells; where the smoke "was" by 2 to 4 mm
  (the last place); the clear air and the fastest smoke not at all. The library took 12 ms a grid, the C# on
  one thread 49 to 59.

**On Windows again** (2026-10-10, the same computer; the mod with the patches put together without an order
and the wakes, as merged that night; with every other mod of this family installed but Natural Weather):

* Engines' flames and smoke: Kerbal X's lift-off and climb, its flames drawn into the volume by Engine Flames
  ("1 flame is burning" on its page), widening into a soft plume in thin air, and its trail as smoke by Rocket
  Smoke.
* Two fires set off about 45 m apart by the pad (development build): their smoke mingled where the clouds meet, with
  no seam and no edge where one comes in front of the other, the fire at their feet and burn marks round each,
  the right way up.
* The library against the C# on that code (`NativeCheck`, 17,650 particles): the smoke, the flame and the smoke
  towards the sun at most 1 in 65,535 apart, in at most 252 of the 262,144 cells; the rest at most 1 in 255;
  where the smoke was 0.0156 m. The library took 21 ms a grid, the C# on one thread 108.
* The game started with `-force-glcore` (OpenGL 4.5 on the NVIDIA driver, 610.74): the log said `smoke is drawn
  as a volume`, and a fire by the pad drew as a volume, lit by the low sun, the right way up. But from the first
  explosion on, the game's log took the line `OpenGL Error: Invalid texture unit!` once a frame for each patch of
  smoke (about 170 a second with one, at 170 frames a second), and stopped when the smoke was gone. Found later
  that day, with shaders packed the same way to probe it: NVIDIA's driver numbers a program's uniforms in the
  order of their names, and Unity cannot give a texture unit to a texture whose uniform comes 32nd or later,
  which is then read from unit 0. In the volume `_Volume` comes after the 76 `_Vol...` values; it is on unit 0
  anyway, so the picture was right, but Natural Weather's clouds, with five maps sorted so late, drew nothing
  at all. `tools/shaderpack/make_bundle.py` now gives each texture's uniform its own location where the driver
  takes one (OpenGL 4.3's explicit uniform locations; the Mac's OpenGL 4.1 reads the shader as before), and every
  OpenGL bundle was packed again: with smoke and clouds about, no such line since, and the clouds drawn.

**On Windows, the same day** (development build, every mod of this family installed, with HarmonyKSP, TUFX and
what TUFX needs):

* The library Zig 0.17.0 makes for Windows (`OTHERS=1`, as the Mac would make it; 114,688 bytes, with Windows' own
  C runtime where Microsoft's compiler's has its own built in) in place of the one built on Windows: `grids are
  made by` it, and `NativeCheck` (12,866 particles) the same as the C# to the last place: the smoke, the flame
  and the smoke towards the sun at most 1 in 65,535 apart, the rest at most 1 in 255; 15.8 ms a grid against
  106.6 for the C# on one thread.
* Frames a second with the game's cap lifted, camera 90 m off: 165 with no smoke; 141 while a 4-tonne fuel fire
  (power 0.6) burned in view and 13 s on; 149 once it was smoke, 50 s on.
* At night (the sun 23 degrees down): the fireball lit the water tower beside it, and the smoke after it was
  lit grey by the pad's floodlights, their beams through it.

Later that afternoon (development build, the same mods), each explosion `dev_explode` power 0.5, "fuel=1800
oxidizer=2200 cause=crash speed=60", 45 m east and 35 m north of the craft, the sun 35 degrees up:

* **The smoke's shadow by itself**: Kerbal X on the pad, the same cloud with `Shadows` off and on: with it, a broad
  shadow on the grass beside the cloud, away from the sun; without it, none.
* **The Mun**: "air 0.000 (vacuum)", no smoke. Slowed tenfold, the fire was a bright ball flying apart, as in the
  Mac's picture; then a grey shell of dust, a ring of it settling, and a burn mark. 596 particles.
* **Duna**: fire inside red dust, then a wide, thin grey-pink cloud and its shadow. Fuel alone ("fuel=1800"): no fire,
  only a cold white cloud, gone 17 s on.
* **Eve**: at 2.2 km up a hill the craft stood inside Natural Weather's low deck (stratus from 1.5 to 3.5 km), so the
  pictures were all cloud; at 4.0 km, above it: a tight fireball, a column of smoke and a fire burning on; fuel alone,
  a small white puff.
* **Laythe** (on dry land): a fireball and its smoke, the sea behind.
* **In orbit** (100 km over Kerbin, "space, nothing below"): slowed, a bright ball that swells and thins; gone 6 s on.
* 83 to 115 frames a second through these (the game's cap not lifted).
* The game's log on Windows had fifteen lines of "Fallback handler could not load library" for `libSystem.dylib` and
  `libdl.so.2` at every start, just before "grids are made by vfxgrid.dll": the game's Mono looked for the libraries of
  the Mac's and Linux's calls as it compiled the methods that held all three systems' calls. Each system's calls are now
  in methods of their own: on the release build, none of those lines.

**On Windows, 2026-10-11** (0.6.3; the six shaders built for Direct3D again that day from the smoke's shader as
0.6.0 and 0.6.1 changed it; the development build with every mod of the family, and then the release builds; the
same computer, by day). Each thing was filmed frame by frame and set beside the same thing filmed with the game
started on OpenGL (`-force-glcore`):

* Kerbal X from the pad, from 75 m: at ignition a white flame and a ring of orange fire on the grate, smoke out of
  both ends of the trench; a flame longer than the rocket, white at the nozzles and yellow to orange behind, lighting
  the pad; a dark column behind the rocket, thinning over a quarter of a minute, with its shadow on the grass.
  Kerbal 1-5's two solid boosters: pale smoke pouring from the trench's ends and rolling out wide, a dark column.
  Direct3D and OpenGL alike.
* Kerbal X let fall by the pad from 32, 110 and 150 m: the flash, a ball of fire with flames in brown smoke, the
  cloud's shadow, fires left burning on the ground. A Kerbal 1 from 45 m onto the road: earth thrown up in a ring,
  a scorched scar, three fires at the wreck's pieces.
* With Natural Weather's clouds in the sky the far clouds were drawn over all of this smoke on Direct3D, which draws
  the whole scene with one camera (on OpenGL the near camera draws near smoke after the far camera's clouds).
  Mended in Natural Weather (its clouds are laid on before the see-through things while the camera is below them):
  see that mod's Clouds page for what is still wrong.
* The launch and the Kerbal 1's fall again with TUFX moved out of the copy (the game then draws straight to the
  screen, 2x smoothed edges): the same, with less glow round the flame.
* No exception from the mod in the game's log. On the release builds: `smoke is drawn as a volume (by the shaders
  built for Direct3D11, from shaders-windows.bundle)`, a lift-off and climb seen.

Not tested on Windows: other graphics cards; of 0.6, how long the fires on the ground last, other worlds, night.

**BD Armory, 2026-11-03** (0.10.0 as it stood that night, development build; the PC: Windows 11, an NVIDIA RTX 4080
SUPER, KSP 1.12.5 on OpenGL at 1280 x 720 in a window, in a copy of the game of its own with BD Armory 1.13.1.0 and its
Harmony, Click Through Blocker and Toolbar Control beside every mod of this family, Scatterer, EVE and TUFX). BD Armory's own
explosions were set off through it beside the pad, as its shells and warheads set them off, but as effects only (nothing
damaged), by day under a clear sky, the camera held, and filmed with every frame the game drew
(`tools/dev/scratch-2026-11-03-pc/bdafilm.py`); the shots were filmed again with `bdarmory` off, to set its own beside ours:

* A 40 mm shell's (0.25 kg of TNT) bursting 12 m over the grass, from 30 m off: a flash and a dark grey puff that hangs
  where it burst and drifts. (Before its rise was cut it climbed at about a metre a second.)
* A 155 mm shell's (6.6 kg) 160 m east of the pad, where the game has paving, from 70 m off: a flash and a low grey cloud.
* A 500 lb bomb's (89 kg) on the grass, from 170 m and 90 m off: the flash, the shock front bending the picture, a fiery
  brown crown, then a broad dark-brown cloud of earth with lobes in it over a low surge of dust along the ground. (Before the ground it throws was made, it was a tan dome; then, with its jets too steep and too thin and the grid
  cutting what stood more than some 18 m from the rest, a dome and then a ball.)
* A fight, forty shells of 0.1 to 0.25 kg in four seconds over a patch 80 m across, from 110 m off: grey puffs, each
  where it burst.
* BD Armory's own, the same moments: yellow balls with no smoke.
* Every one was caught: 43 of 43 (41 of them small shells'), none left to BD Armory, the most a second never reached.
* The motion tool on every film: no flicker, no jitter; the only jumps were the bursts themselves.
* What a frame took, filmed (the filming itself takes some of it): about 19 to 22 ms with ours, about 15 ms with BD
  Armory's own in the same shots. (Smoke left from the shots before had added more until each was filmed from a quickload.)

**On Direct3D** (the same copy, started again on the game's own Direct3D 11; `smoke is drawn as a volume (by the shaders
built for Direct3D11, from shaders-windows.bundle)` in the log): the 40 mm burst, the bomb and the fight filmed again.
Every one caught, 42 of 42 (41 small), none left to BD Armory. The 40 mm: a flash with white sparks, then the dark grey
puff thinning as it drifts. The bomb: a white-hot flash on the ground, the shock front's ring bending the sky, a tan surge
along the ground, the dark column rising out of it and then the brown cloud of earth with lobes in it. The fight: grey
puffs in the air and on the ground running together into a low grey bank, their shadows on the grass. The motion tool:
no flicker; the only jump the burst (one film's other jumps were the sky clearing, Natural Weather's overcast going to the
clear sky the film asks for, filmed again once it had); in the bomb's first second some back and forth high in the middle
of the picture, the shock front's ring passing through the sky; no other jitter. A frame 17.6 to 18.2 ms, filmed.

Not tested with BD Armory: a real battle, with craft shooting at one another and parts destroyed; its missiles' warheads
going up with the missile; ammunition and fuel tanks it sets off; past the most a second; at night, over water, on other
worlds.

**Embers, 2026-11-03** (the same copy of the game and the same night): a 4-tonne fuel blast on the grass filmed with
every frame from 120 m, by day and with the sun 8 degrees under the horizon (`tools/dev/windows/firelook.py`): see
[Real fire](Real-fire#embers-0100).

**No sound of its own, 2026-11-11** (0.11.0, development build; the same PC, OpenGL): fuel blasts on the grass 90, 361 and
1561 m from the camera with the game's sound recorded (`tools/dev/scratch-2026-11-11-pc/vesound.py`). The game's own bang
was started 0.28, 1.10 and 4.61 s after the flash (sound takes 0.26, 1.06 and 4.59 s), and the recording's loudest tenth
of a second fell there each time, at -12.0, -12.7 and -17.0 dBFS. A blast filmed with every frame from 85 m
(`tools/dev/windows/blastfilm.py`): no flicker; the one jump the motion tool names is the flash itself. No exception from
the mod in the game's log. Not listened to by ear.

**Time warp, and fires where there is no oxygen, 2026-11-30** (development builds, this PC, Direct3D; the code before and
after by turns in the same running game, or the same build with the smoke's clock as it was; every frame filmed;
`warpfilm.py`, `warpmore.py` and `dunatry.py` in `tools/dev/scratch-2026-11-30-pc`). The PC was short of memory that day,
so what a frame took is left out but where two were timed by turns:

* **1,800 kg of fuel with its oxidiser (four tonnes in all) by day, warped on rails from six seconds after the blast.** At 5 and 10 times the smoke
  climbs, leans and drifts away as the fire feeds it; as it was, it all but stood still. At 50 times 7,533 particles were
  left after some 40 s of the game's time, 16 after some 95 s and none after some 150 s, with the fire burnt out and its
  mark on the ground; as it was, 12,146 were still there after some 250 s. The mod's own work fell from about 3 ms of a
  frame to 0.1 to 0.4 ms once the smoke was gone (2.4 to 5.4 ms as it was). At 1,000 times it was gone by the first look.
* **A nuclear blast of 20 kilotons**: at 10 times its age agreed with the game's clock (80 s: its cap 3.4 km up and 2 km
  wide), and at 50 times too (282 s: 5.7 km up, 3.8 km wide), rising as a mushroom.
* **In orbit**, 10 times: the fireball stays with the craft, grows and is gone within a second, as without warp.
* The motion tool: no flicker but a faint one at 50 times, where smoke moves some 2.5 s of the game's time a frame
  (looked at frame by frame: its shape is kept), one in the blast's first second at 10, and one in orbit (not looked at
  frame by frame).
* **Duna.** A whole Kerbal X dropped from 800 m, the code before and after: before, a pool went on burning under black
  smoke until the film ended, some 20 s later; after, smoke and nothing alight on the ground. The same rocket dropped on
  Kerbin (from 150 m) left a large fire and thick black smoke, as before.

Not tried: a wreck and its pieces on rails (the game gives only physics warp while pieces are near a craft that moves);
warp over water; more than 1,000 times with a nuclear cloud; Eve and Jool for the fires.

**The simulated air, 2026-11-24 to 2026-12-06** (0.13.0 as it was built up, development builds; the PC: Windows 11, the
game's Direct3D 11, an NVIDIA RTX 4080 SUPER, 1280 x 720; at `high` unless said; each flight flown and measured by a
test harness, most beside a control flight of the code before or of the particles):

* **Launches** of a Kerbal X and a Dynawing off the pad, by day and at night, and a Dynawing's climb from the pad to
  136 km: the pad's steam boils off and climbs as one warm body, the trench's smoke runs out along the ground, and the
  trail is left in windows along the way. With a rocket held on its clamps for 5 s, the trench's smoke fans out from
  both ends and billows up where it slows, to about 40 m by 8 s. Before the last change of 2026-12-06 it lay along the
  ground as two long tubes, under about 25 m. The launch cloud on the runway is a little too dark and grey.
* **Pad fires and crashes:** a rocket blown up on its pad, a fuel fire on the pad, rockets crashed by the pad, each
  burning as one fire under black smoke. A pad fire's flame is narrow for its pool: about 4 m wide on a pool of 29 m.
* **Buildings:** a building of the space centre, and mission control, brought down: their dust driven out along the
  ground round their foot.
* **Duna:** a crash there: no fire, the cloud grey, the ring of dust flat on the ground.
* **BD Armory 1.13.1.0:** burning parts and their soot, a holed tank's spray, missiles and their launch clouds, flares,
  smoke screens, guns, hits, and a 1.5 kiloton nuke on the ground and in the air. In the last flight with the release's
  settings (2026-12-06) the ground burst's cloud stood about 1.1 km high at 60 s, 2.0 km at 120 s and 2.5 km at
  175 s.
* **The levels:** launches at `lowest`, `low` and `medium` on the same card made slower by drawing every pass several
  times over (frame rates on [What it costs](What-it-costs)).

Not tried: a laptop or any other graphics card (slower cards only made up, this one drawing each of the air's passes
several times over); below `high`, a burning BD Armory part and a smoke screen at `lowest` and `medium`, and a nuclear
burst in the air at any level but `high` (the launch, a rocket blown up on its pad, a ground burst and missiles were flown
at every level, and a burning part and a smoke screen at `low`); time warp with the air; a flight longer than 215 s; a
second launch in one flight. On OpenGL the particles make everything, as in
0.12.0, untried since.
