# Engines' smoke and flames (for other mods)

Since 0.4.0 the mod's air takes more than explosions. Another mod can say, once a frame, that something is
burning at a place, and the air makes its smoke and its flame as it makes a blast's: the same simulated
air, the same grid, the same lit volume. It was made for mods that draw the smoke and the flames of rocket
engines; without such a mod nothing here does anything, and explosions are as they were.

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
        fire = 1f,                 // its flame, as burning gas: how bright (0: none, the smoke alone; 1: a kerosene engine's)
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
| `ExhaustKind.Burning` (2) | something burning with no jet: a piece of wreckage on fire, a wreck burning | a plume: hot gas, unseen as it leaves the fire and coming into view as it cools in the first second, rising at a couple of metres a second and widening as it climbs (by about an eighth of the height risen), left behind in the air the thing moves through with a little of its speed | `nozzle` the size of the fire (a radius, metres); `along` up, or up and back from the way it moves; `running` hardly anything (0.05: the mod puts a lamp in what runs, and lights its smoke as if by its flame); `amount` a fifth or so, fading as it burns out |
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

**Since 0.5.0, where `rides` is given, the smoke rides with the ship while it is young.** It is made in the
jet itself, at the nozzle, as the flame's gas is, in the same patch of air that goes along with the ship:
hot, and showing no smoke while it is hot, and coming to show as it cools, over the second half of the
flame. So the smoke turns out of the flame where the flame dies, in the same grid as the flame, and the
column is one thing from where it begins. It leaves the nozzle at the jet's speed, slows more gently than
the flame's gas (it is what the flame becomes, and goes on past its end) and widens by about a tenth of the
way it goes. Puffs come close enough together (within a fifth of their width where they show) that the
fine grid of the ship's patch does not draw them as a string of beads.

Once a puff is well behind the ship (about one and a half flame lengths, never less than 22 metres) it is
the air's: a copy of it is begun in a patch that stays where it is, coming on over a third of a second or
so while the one in the ship's patch fades, and the trail is drawn from there on as described below. Of
the many puffs it takes to make the column smooth close to, only one in so many goes on, carrying the
others' smoke: the trail behind holds as many puffs as it did. (Before 0.5.0 the smoke was laid straight
into the trail's patch, beginning where the flame was taken to end, as a column already as wide as it would
be there, in a grid whose cells along the trail were metres long: seen close to, the top of the column came
on in lumps as the rocket climbed, and did not join the flame.)

The ship's patch is drawn after the patches that stay where they are. Two volumes that overlap cannot be
drawn into one another; drawn in whichever order their boxes happened to be sorted, the flame showed
through its trail's smoke in one frame and not in the next.

**Without `rides`** the smoke goes straight into a patch of air that stays where it is, as an explosion's
does:

* **It is laid along the way the nozzle went**, a puff for every so much of the way, so that an engine going
  at any speed leaves a trail and not a row of balls. It begins towards the end of the flame, is thrown on
  down the jet, widens by a tenth of how far the jet carries it, and after that is the air's.
* **One patch takes three and a half seconds of flight**, and then the next is begun: a grid has the same
  number of cells however long the trail in it. When there is no room for one more (nine patches in all,
  explosions' among them), the far end of the trail is let thin away.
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

Each nozzle puts out up to 1,500 bits of gas a second, enough that they overlap: each keeps most of its
speed (the flame's length in a sixth of a second), widens, is stirred at its edge, and cools out at the
flame's end. In thin air it opens out and is spent in half the length; in a vacuum nothing slows or stirs
it and it only spreads. The yellow flames and the blue of one ship are kept in a patch each, because a
patch shows its fire in the colours of one kind. The flames of four ships are drawn at once, and no more.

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
