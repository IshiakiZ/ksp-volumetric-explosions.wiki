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
        rides = ship.transform,    // what the nozzle is on: the flame is worked out in air that goes along with this
    };
    bool taken = VolumetricExplosions.Sources.Burning(exhaust);
}
```

`Burning` says whether anything was taken: not where there is no air to hold smoke and no flame was asked
for, nor when there is no room left. A mod that hides the game's own effect while its own is drawn should
go by that.

`amount = 0` asks for no smoke and `fire = 0` (or no `rides`) for no flame: one mod can say the one and
another the other, with different `id`s, for the same nozzle.

The names above are all there is to it. A mod that should load without Volumetric Explosions keeps every
line that names them in a class of its own, in the bodies of methods only, and looks for the type
`VolumetricExplosions.Sources` by name before it calls any of them (see `Feed` in either of the two mods).

## Where the smoke goes

Smoke goes into a patch of air that stays where it is, as an explosion's does.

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

## Where the flame goes

A flame goes into a patch of air that goes along with its ship (`rides`). The nozzle stands still in that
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
