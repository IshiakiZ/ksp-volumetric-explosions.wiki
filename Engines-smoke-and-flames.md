# Engines' smoke and flames (for other mods)

Since 0.4.0 the mod's air takes more than explosions. Another mod can say, once a frame, that something is
burning at a place, and the air makes its smoke and its flame as it makes a blast's: the same simulated
air, the same grid, the same lit volume. It was made for mods that draw the smoke and the flames of rocket
engines; without such a mod nothing here does anything, and explosions are as they were.

From 0.13.0, where the simulated air runs ([The simulated air](The-simulated-air)), an engine's smoke is said
another way, nozzle by nozzle by what flows through it, and much of what this page says of patches and grids is the
particle engine's: see the next section. Where the air does not run, all of it holds as before.

## The simulated air (Level 8, 0.13.0)

`Sources.Level` is 8 from 0.13.0. `Sources.Simulated` says whether the simulated air is running. While it is, a rocket
engine's smoke is said to `Flowing`, once a frame for each nozzle, by what goes through it; the air works out the smoke
itself (how much, what the pad's water makes of it, how it rolls out and rises), and the launch cloud and the trail
with it. Said to `Burning` instead, an engine's smoke is laid as particles, as before.

```csharp
void Asked()
{
    if (VolumetricExplosions.Sources.Simulated)
    {
        var n = new VolumetricExplosions.Nozzle
        {
            rim = mouth,               // the middle of the nozzle's mouth, in the scene's axes
            along = jet,               // which way the jet goes
            going = ship.srf_velocity, // how the nozzle is moving over the ground, m/s
            flow = kgPerSecond,        // kilograms a second through it now; 0: not running, but it may be lit
            speed = isp * 9.80665f,    // how fast its exhaust leaves, m/s
            fuel = 0,                  // 0 kerosene, 1 solid propellant, 2 monopropellant, 4 hydrogen, 5 methane, 6 the fuels that keep
            smoke = 1f,                // how much smoke, against what that fuel makes: 1 as it is
            flown = true,              // it is on the craft being flown: the air's windows go with that one
        };
        bool taken = VolumetricExplosions.Sources.Flowing(n);   // true where there is air to hold smoke
    }
}
```

A nozzle of the craft being flown can be said with `flow` at nought while it stands on the ground, so that the air
about it is ready when it lights. Three more are set, not asked: `Sources.PadWater` (water is poured under a rocket
lifting off a pad, and the air boils it into the launch cloud's steam), `Sources.Steam` (how much water, against the
usual: 0 to 3) and `Sources.Hangs` (how long the air keeps smoke that nothing feeds any more, against the usual two
minutes: 0.3 to 3). `Sources.Ready` is true while the air runs whatever the volume setting.

What else goes to the air while it runs:

* `Sources.Burning` with `kind` `Burning`, `Dust` or `Spray` is made by the air where one of its windows holds the
  place, and by the particles elsewhere. An `Engine`, `Unset`, `Plasma`, `Thermal` or `Screen` source is the particles'.
* `Trails.Smoking` is laid into the air where a window holds the place, and nowhere else: there is no laying into
  particles while the air runs.
* An engine's flame said to `Burning` (`fire` and `rides`) is still the particle engine's. While one is drawn, the air
  draws no flame core or engine light of its own for that engine.

Rocket Smoke 0.6.0 says its nozzles so. A mod built for an older Level keeps working, with its engines' smoke as
particles; ask for `Level` inside a method of its own and catch the error, as for the older Levels.

## Saying what burns

```csharp
// once, when your part of the game begins
VolumetricExplosions.Sources.Asked += Asked;

// every frame, when asked: one call for each nozzle that is burning
void Asked()
{
    if (!VolumetricExplosions.Sources.Ready) return;      // the mod is running, and can draw a volume here
    var exhaust = new VolumetricExplosions.Exhaust
    {
        id = 1234,                 // the same number every frame for the same nozzle
        rim = mouth,               // the middle of the nozzle's mouth, in the scene's axes
        along = jet,               // which way the jet goes, one long
        going = ship.srf_velocity, // how the nozzle is moving over the ground, m/s
        nozzle = 0.6f,             // the mouth's radius, metres
        flame = 26f,               // the length of the flame, metres
        running = 1f,              // 0 to 1: how hard it is burning
        amount = 1f, shade = 0.8f, warm = 0.1f, lasts = 16f,   // its smoke: how much (1: a solid booster's), how light, how brown, seconds it hangs
        tint = 1,                  // which fire's colours: 0 fuel, 1 solid propellant, 2 monopropellant, 4 hydrogen, 5 methane, 6 the fuels that keep, 7 gas heated by a reactor
        fire = 1f,                 // its flame, as burning gas: how bright (0: none, the smoke alone; 1: an engine's of its kind at full thrust. Before 0.6.0, 1 was a kerosene engine's whatever the kind: see "What each kind of flame is like")
        rides = ship.transform,    // what the nozzle is on: the flame (and, since 0.5.0, the young smoke) is worked out in air that goes along with this
        kind = VolumetricExplosions.ExhaustKind.Engine,   // (since 0.5.0) what it is: Engine, Burning, Dust or Spray (see below); left out, it is worked out
    };
    bool taken = VolumetricExplosions.Sources.Burning(exhaust);
}
```

**What a source is** (`kind`, since 0.5.0). Not everything that smokes is an engine, and its smoke should not come out as an
engine's does:

| `kind` | What it is | How its smoke comes out | What to give |
| --- | --- | --- | --- |
| `ExhaustKind.Engine` (1) | a rocket engine's jet, or a burning leak (which is one) | thrown down the jet at tens of metres a second, laid ahead of a fast nozzle and cut where it is; young smoke rides with the ship where `rides` is given | as above |
| `ExhaustKind.Burning` (2) | something burning with no jet: a piece of wreckage on fire, a wreck burning | a plume: hot gas, unseen as it leaves the fire and coming into view as it cools in the first second, rising at a couple of metres a second (faster from a bigger fire, since 0.8.0: as its width to the 0.4 beyond 1.5 m, some ten metres a second for a pool of fuel 28 m across) and widening as it climbs (by about an eighth of the height risen), left behind in the air the thing moves through with a little of its speed | `nozzle` the size of the fire (a radius, metres); `along` up, or up and back from the way it moves; `running` hardly anything (0.05: the mod puts a lamp in what runs, and lights its smoke as if by its flame); `amount` a fifth or so, fading as it burns out |
| `ExhaustKind.Dust` (3) | dust thrown up by something scraping along the ground | cold and low, mostly the ground's own colour (the patch knows the ground), thrown up and back at a fifth of the speed it slides at, rising only a little, spreading | `rim` at the ground (a little under it is fine), `going` how it is moving, `nozzle` how wide the scrape is, `shade`/`warm` the dust's own tone if the ground is not to be taken |
| `ExhaustKind.Spray` (4) | a split tank or a burst line that is not alight | a mist driven out of the split at a few metres a second, thinning away within a second or two, lying low | `along` the way the split faces, `nozzle` its size, `running` how hard it sprays (0 to 1), `shade` light (0.8: fuel and oxidiser mist) |

Only an engine's smoke rides with the ship while it is young. Something burning, dust or a spray goes straight into a patch
of air that stays where it is, and is made there as what it is, even where `rides` is given; a flame asked for (`fire` and
`rides`) still goes along with the ship. So a wreck burning as it slides can give `kind = ExhaustKind.Burning` with its
flame riding on it, and its smoke still rises off it as a plume. Such a flame is drawn as a fire standing on the ship
where it burns: over a patch as wide as `nozzle` around `rim`, licking up along `along` at the speed of its own rising
gas, as tall as `flame`, and swept back by the air as the ship moves. So give `rim` on the burning part itself, not above
it. (An engine's flame, or one left `Unset` on a ship, is a jet thrown out of `rim` at sixty metres a second and more: a
torch standing off a wreck.)

Left at `ExhaustKind.Unset` (0), as by a mod written before there was such a field, it is worked out from the rest:
something that says what ship it is on (`rides`), or has a flame (`fire`), is an engine; something on no ship and with no
flame is something burning when it hardly runs (`running` 0.08 or less) and its jet points up or level, dust when its jet is
aimed into the ground, and a spray when it runs more.

`Burning` says whether anything was taken: not where there is no air to hold smoke and no flame was asked
for, nor when there is no room left. A mod that hides the game's own effect while its own is drawn should
go by that.

`amount = 0` asks for no smoke and `fire = 0` (or no `rides`) for no flame: one mod can say the one and
another the other, with different `id`s, for the same nozzle.

The names above are all there is to it. A mod that should load without Volumetric Explosions keeps every
line that names them in a class of its own, in the bodies of methods only, and looks for the type
`VolumetricExplosions.Sources` by name before it calls any of them (see `Feed` in either of the two mods).

## Solid things that are not craft

The air finds craft by itself: their parts are spheres it goes round, and the ones that move shove it aside.
Anything else solid that moves through it (another mod's pieces of wreckage, say: the Fragmentation mod's)
can say so, once a frame, when the air asks:

```csharp
VolumetricExplosions.Movers.Moving(where, srfVelocity, radius);   // in the scene's axes, metres a second over the ground, metres
```

It is taken as a sphere of that radius, as a part of a craft is. Said for nothing, nothing changes. A copy of
the mod from before `Movers` has none of it: call it from a method of its own and catch the error once.

## Small things that trail smoke

A source said through `Sources.Burning` that is not in a patch of air already makes the mod begin one for it,
and a patch is a grid worked out and drawn every frame: beginning one is work for the game's own thread
(tens of milliseconds and more), and a dozen of them halve the frame rate. That is right for an engine, and
wrong for a hundred pieces of wreckage. For those there is a cheaper way, which never begins a patch:

```csharp
var trail = new VolumetricExplosions.Trail { id = n, at = where, going = srfVelocity, size = radius,
                                             smoke = 0.1f, fire = 0f, shade = 0.4f, warm = 0.2f, tint = 0, lasts = 6f };
bool tookLastFrame = VolumetricExplosions.Trails.Smoking(trail);   // once a frame, when Sources.Asked is raised
```

The first patch of air the thing is in or near (within its particles' box and some way round it) lays puffs
along the way the thing came since the frame before (so many a metre, and so many a second where it stands
still): flame that turns to smoke where it was (`fire` above nought: a burning piece), smoke alone (`smoke`:
0.3 smouldering, 1 burning hard), or a wisp (`smoke` 0.05). Where there is no patch near, nothing is laid. It
costs a few particles a frame for each thing. (Added for the Fragmentation mod, whose every piece trails a
little smoke.)

## A part that goes up and stays

The explosions are made from what the game says blew up: a destroyed part is noted as it dies, with what was
in it, and the game's explosion at that place is made from that. Another mod that blows a part's contents up
without destroying the part (Fragmentation tears a tank open and leaves its top) notes it the same way, then
sets the game's explosion off there in the same frame:

```csharp
VolumetricExplosions.Records.Burst(part, where, impactSpeed, collision: false);   // before the contents are taken out
FXMonger.Explode(part, where, part.explosionPotential);
```

The blast is then a crash's (or a collision's) at that speed, made from what was in the part; no pieces of the
part are made by this mod, the part still being there.

## Where the smoke goes

**Since 0.5.0, where `rides` is given, the smoke is drawn with the ship while it is young.** It is made in
the jet itself, at the nozzle, as the flame's gas is, in the same patch of air that goes along with the ship:
hot, and showing no smoke while it is hot, and coming to show as it cools, where the flame dies. So the
smoke turns out of the flame, in the same grid as the flame, and the column is one thing from where it
begins.

**Since 0.6.1 that young smoke is the air's from the first.** What a rocket puts out comes to rest in the air
it is put out into within a flame's length or two; seen from the ship, it goes back past the ship at the
ship's own speed, and its push besides. So it cools, spends its push and widens by how far from the nozzle
it has gone, not by how long ago it left: it comes to show where the flame ends at any speed, and is as wide
as its trail by the time the trail takes over. (Until then it left as the ship's, for the air to take up
as it would any smoke, which thin air does slowly: behind a rocket twenty kilometres up the smoke of the
last second kept up with the rocket and swelled, a dome on the end of the flame.) How much of it there is to
see goes down with the air: a liquid engine's is a quarter of itself by fifteen kilometres on Kerbin and
gone by thirty; a solid motor's goes on far higher.

**How it gets to be the trail** depends on how fast the ship is going:

* **Standing, and up to 25 metres a second**, a puff that is well behind the ship (about one and a half
  flame lengths, never less than 22 metres) is the air's: a copy of it is begun in a patch that stays where
  it is, coming on while the one in the ship's patch fades. Of the many puffs it takes to make the column
  smooth close to, one in so many goes on, carrying the others' smoke, chosen in turn so that they are
  evenly spaced.
* **Faster than that** the trail is laid straight into the air, as it is without `rides` (below), a quarter
  of a second ahead of the nozzle, where the young smoke will come to rest and as wide as it will be. None
  of it is seen before the place where the young smoke begins to give way, the same distance behind the
  nozzle; from there, over as far again, the one goes and the other comes, by the same curve, both told to
  the shader every frame. It is what each hides that is cut down, not how much smoke each is taken to be, so
  the two add up to one trail however thin the smoke. (Copies cannot do this at speed: a patch's grid is a
  tenth of a second old when it is seen, which at six hundred metres a second is sixty metres of trail. The
  copies came to be seen after the puffs they were copies of had gone, and the trail began after a gap.)

Three more things had to be so before a fast rocket's smoke stopped being "in balls" (0.6.1):

* What leaves in one frame is put on to where the flow has taken it within that frame, each bit by how long
  ago it left. Laid along the jet by the speed it left at and no more, each frame's smoke stayed bunched
  while the frames' lots drew apart: a ball to a frame.
* Each puff's speed goes by where across the jet it is, and by next to nothing else. Given speeds by chance,
  the puffs overtook one another and lay as chance would have them, in lumps as wide as the column.
* The billows' pattern is read turned, so that no line of the grid comes back on to it for many repeats, and
  how far it has been carried is added up in the grid's own axes. A trail lies along its grid: read
  straight, the same small lump stood at every repeat of the pattern along it. And in a ship's patch, whose
  grid turns with the ship, the pattern swam a metre or two at every grid, so that the young smoke's lumps
  were a different set in every frame.

(Before 0.5.0 the smoke was laid straight into the trail's patch at every speed, beginning where the flame
was taken to end, as a column already as wide as it would be there, in a grid whose cells along the trail
were metres long: seen close to, the top of the column came on in lumps as the rocket climbed, and did not
join the flame.)

The ship's patch is drawn after the patches that stay where they are. Two volumes that overlap cannot be
drawn into one another; drawn in whichever order their boxes happened to be sorted, the flame showed
through its trail's smoke in one frame and not in the next.

**Without `rides`** the smoke goes straight into a patch of air that stays where it is, as an explosion's
does:

* **It is laid along the way the nozzle went**, a puff for every so much of the way, so that an engine going
  at any speed leaves a trail and not a row of balls. It begins towards the end of the flame, is thrown on
  down the jet, widens by a tenth of how far the jet carries it, and after that is the air's. (Since 0.9.0 the
  most a frame may lay goes with the frame's length, 48 at sixty frames a second and as many a second however slow
  the frames: at 48 a frame whatever its length, a small engine at 20 frames a second and 1 km/s laid a puff a metre
  for puffs no wider, a row of beads.)
* **One patch takes three and a half seconds of flight**, and then the next is begun: a grid has the same
  number of cells however long the trail in it. When there is no room for one more (`patches` in the settings, 12 as
  installed, explosions' among them; nine until 0.10.0), the far end of the trail is let thin away.
* **The grid of a trail is turned to lie along it.** A grid's box lies east, up and north, which suits a
  cloud. A trail climbing at an angle would cross it cornerwise, in cells metres across: so the grid of a
  patch that a fast engine begins is turned, once, to lie along the way the engine is going, and its cells
  across the trail are as fine as the trail is narrow.
* **None of it is drawn ahead of the engine.** A grid is a frame or two old, and an engine may do hundreds of
  metres a second: the head of a trail, as any one grid has it, is where the engine was. So the smoke is
  laid a little way ahead of the engine, where it is about to be, and the shader is told every frame exactly
  where the engine is: ahead of that, along the line it is flying, nothing is drawn yet.
* **Where the jet lands** the smoke begins wider, rises faster, and takes the ground's own dust with it (or
  spray, off water). Its flame's light on it is kept above the ground.

## Launch pads

The middle of each of the game's launch pads is a grate over a flame trench, and the trench comes out at
two holes low in the sides of the pad, with the ground in front of them burnt. The game knows where: each
pad has a "receiver" of exhaust over its grate (the box its own pad smoke is driven from, `LaunchPadFX`) and
that smoke comes out of the trench's two ends. Every pad has them, the Making History launch sites' too.

So when a jet points down at a pad's grate, the share of it that goes down the grate (how much of the jet,
as wide as it has spread by then, lies on the grate, and less the further it has come, none from about 90
metres up) is let go there. Its young smoke goes on down and out of sight, and so does its flame; and the
smoke of it comes out at the trench's two ends, low and fast, along the ground and a little up the ramp each
end is, already cooled and stirred hard, rolling out and up over the ground. The trench takes a third of a
second to fill when the engines light and a second or so to empty when they stop. The fire down in it
lights the smoke coming out: at night its ends glow, and the clouds are lit from inside and below. The deck
round the rocket stays clear until it has climbed high enough for its jet to spread over the pad.

## Lamps

Since 0.5.0 smoke at night is lit by the lamps round about as well as by its own fire: the four lamps of the
scene that light a patch of air most (point lights and spotlights that are not on a ship and not the
mod's own; the floodlights at a launch site, the pad's own lights, the windows' light where Natural Light
is installed), each falling off much as the game's own lamps' light does, a spotlight's only inside its
cone. Only by night: by day the sun's light is all that shows on smoke. (Lamps inside ships' cabins, and
those of the planets seen from afar, are left out: they sit near the scene's middle, which is where the
ship being flown is.) Like a fire's, a lamp's light is not shaded by the smoke between.

## Where the flame goes

A flame goes into a patch of air that goes along with its ship (`rides`), with the ship's young smoke. The nozzle stands still in that
patch; the air goes by at the ship's speed; the ground under it is looked for afresh every frame; its grid
is turned, every time one is made, to lie along the jets. A flame worked out in air that stayed where it
was would be left behind its nozzle between one frame and the next.

Each nozzle puts out up to 5,000 bits of gas a second (it was 1,500 a second before 0.6.0, too few for the
jet to burn as one body), taken in turn from a list that fills the nozzle's mouth and the frame's stretch
evenly, so that no lump comes of where the bits happen to fall.

**How the gas goes, since 0.6.4.** Until then each bit kept most of its speed to the flame's end (the flame's
length in a sixth of a second), and the whole came out the same from one moment to the next. The flame's owner,
on playing with it (2026-10-11): "The fire on the rocket fire moves very slowly. If the rocket's turning, the
fire acts like a rod. It doesn't bend at all. It doesn't act like fire." Three things were behind that, and
each is changed:

* *It slows as a jet does.* A jet is slowed by the air it draws in at its sides, and draws in the more the
  faster it goes: past a first stretch where the air has not reached its middle (a quarter of the flame, in
  thick air), its speed falls off as one over how far it has come. So the gas leaves faster than it did (nine
  of the flame's lengths a second), is at a fifth of that by the flame's far end, and has been out two or three
  times as long there as before. That slow end is what is left behind when the ship turns, and what the wind
  takes. (As it slows it spends longer in every metre, so some of the bits are spent early, by chance, and each
  that is kept burns for those that were not: the count of bits is what it was. And it cools by how far it has
  come, since it is the air drawn in on the way that cools it: the flame is as long, and coloured along its
  length, as before.)
* *A swinging nozzle leaves its gas behind.* The patch of air a flame is worked out in is fixed to a point on
  the ship, and when the ship turns that point swings. Whatever was in the patch swung with it. Now the change
  in the patch's own speed over the ground, step by step, is taken off everything in it: the gas goes on as it
  was going, and the nozzle moves away from it.
* *It does not come out even.* How much gas, how hot, how fast and how hard thrown outward now change smoothly
  with the moment a bit leaves and the place round the nozzle it leaves from, and the whole jet wavers a little
  about its line. Those differences go down the jet with the gas, at the gas's speed, and are what is seen to
  stream. They go by the moment, not by the frame (a frame's own rhythm showed as lumps, once), and die away as
  the air thins, where there is nothing to tear the jet.

And the pattern the flame is drawn with (below) runs down the jet five times as fast as it did: it was made slow
so that the game's smoothing between frames should not blur it, and took eight seconds to go the length of a big
engine's flame, which is what read as "moves very slowly".

Seen so far: one kerosene engine on the test stand, turned to and fro at 25 degrees a second (the flame's far end
trails in an arc where it was a straight shaft; `tools/dev/flame_turn.py`), a lift-off and a climb to a few
kilometres (as long and as bright as before, the smoke beginning at its end as before), and the frame rate at
lift-off, by turns, the same to within the noise. **Not yet looked at:** hydrogen and solid flames, thin air, the
pad at night, a whole ascent; and the drawn pattern still lies along the nozzle's own line, so in a hard turn the
streaks in the flame's far end do not follow its bend. Nothing here is a shader's: it is the same on Windows.

Each bit widens as it goes, is stirred at its edge, and cools out at the flame's end. In thin air it opens out and is spent in half the length; in a vacuum it fans out from the
nozzle's lip, cools as it spreads, and is seen only as a bright lobe a few nozzles' widths long. The yellow
flames and the blue of one ship are kept in a patch each, because a patch shows its fire in the colours of one
kind. The flames of four ships are drawn at once, and no more.

## What each kind of flame is like

Since 0.6.0 the mod knows for itself how thick and how bright each kind of engine's flame is (`tint`), and
`fire` is against that kind's own usual: give 1 for an engine at full thrust, less for one throttled down.
(Before, `fire` was against a kerosene engine's, and a mod had to know that a hydrogen flame was 0.38 of
that. A mod built for either can ask: `Sources.Level` is 2 or more where the mod knows the kinds; the
property is not there at all before 0.6.0, so ask it inside a method of its own and catch the error.)

| `tint` | What burns | How it is drawn at the ground |
| --- | --- | --- |
| 0 | kerosene | A blinding white-hot body of gas that hides what is behind it, for more than half its length; a thin yellow and orange sheath where it meets the air; cooling out through yellow into ragged orange tongues at its far end. |
| 1 | solid fuel | The same, half as thick again and a third brighter. |
| 4 | hydrogen | A clear pale veil one sees through, seen by its own light alone, with four or five shock diamonds standing in it that glow of themselves: a bright disc where each shock stands, narrowing to a point behind it. |
| 5 | methane | Between the two: bright, half clear, with diamonds. |
| 6 | the fuels that keep | A bright clean flame, white to pale pink, thinning away to nothing. |
| 2, 7 | monopropellant, a reactor's | Faint and clear. |

How bright a flame is goes steeply with its heat (a quarter, two thirds, one and a half and nearly three times
a fire's brightness at a quarter, half, three quarters and full heat), so its white-hot part is several times
as bright as white paper in the sun, and its cooled orange end a dull glow: which is why the gas is sent out
hotter than white-hot, to stay white for most of the flame's length. In thin air every kind turns into the
clear kind: no soot, no sharp edge, cooled gas gone from sight, and what there is of it three times as bright.

**Shock diamonds** stand in the jet of each of the first eight nozzles a ship says are burning, each by its
own nozzle's width (two and a half nozzle radii apart, the first three quarters of that out); a ship of more
nozzles than eight has them in eight. The flame's pattern, and where its edge begins to be torn, are
reckoned from the strongest nozzle alone, and all of a ship's jets are taken to go the same way.

## Two things found on the way

* **Everything was drawn mirrored east to west**, about the middle of each patch, until 0.4.0. The patch's own
  "east" pointed west, and the thing everything is drawn from was turned the other way: each was right by
  itself and they were each other's mirror image. An explosion is in the middle of its own patch, so it
  never showed, though its smoke went round a building on the wrong side. An engine's trail, laid along a
  path leaning away from the patch's middle, was drawn leaning the other way, tens of metres to one side of
  the rocket.
* **How fast a ship is going cannot be had from how far it came since the last frame.** The game moves a
  ship fifty times a second whatever the frame rate: at sixty frames a second it does not move at all in
  one frame in six, and in a slow frame it moves twice. So `going` is asked for, and not worked out.
