# What decides how an explosion looks

Both of the mod's engines start from the same reading of what blew up, why and where. Where the simulated air runs
(0.13.0, Direct3D 11), it makes the fire and smoke from that reading ([The simulated air](The-simulated-air)); the
pictures on this page and what it says of particles and patches are the particle engine's.

**What blew up.** The mod notes what was in each part in the moment before the game destroys it.

| In the part | What you get |
| --- | --- |
| Liquid fuel and oxidiser | An orange fireball that rolls up into thick dark smoke, burning pieces thrown out on trails, and a fire left burning on the ground |
| Liquid fuel alone | In air with oxygen: a slower, redder, sootier fire. With no oxygen (Duna, Eve, a vacuum): no fire at all, only a cold white cloud |
| Solid propellant | A white-hot flash, pale grey smoke, burning chunks on white trails |
| Monopropellant | A pale yellow fire and little smoke |
| Xenon and other gases | A cold white burst and no fire |
| Batteries, with nothing that burns | A blue-white electrical flash and sparks |
| Ore | Dust |
| Nothing | Sparks and dust; a small bang if the game counts the part as explosive |

![Each kind by itself: liquid fuel and oxidiser (its fireball, then its smoke); fuel alone burning in the air; solid propellant (its flash, then its smoke); monopropellant; a battery bank; a xenon tank; and fuel alone on Duna, where there is no oxygen for it to burn in](img/explosions-kinds.jpg)

*Each panel is a blast of its own, set off alone in a scene with no other smoke in it. The battery and the xenon tank are seen from closer: they are small.*

The size comes from the amount of propellant, not from a fixed list: the radius of the fireball grows
with roughly the cube root of the kilograms that burn (4 tonnes gives about 19 m).

**Why it blew up.** A crash throws the fire and the dust on ahead in the direction of travel and leaves
a burn mark drawn out the same way; so does a ship that blows up in flight, whose fire flies on along its
path, light and all, until the air has stopped it. A part that overheats burns up brightly with little smoke and many
sparks. Parts torn off by over-stress or pressure come apart quietly.

**Where it is.** Air density sets how far the blast spreads before the air stops it, how the smoke
rises and how long it hangs. Thin air (Duna, or high up) lets a blast spread nearly twice as far, and
what it throws out spreads as much wider and thinner on the way: a wide, see-through cloud. In a vacuum there is no smoke: the fire flies outward, thins and is gone,
and dust flies in clean arcs and drops back. What is let out and does not burn (fuel with nothing to burn it, a burst tank)
boils at once in a vacuum, and the boiling freezes most of it into fine grains: a white cloud flying out in straight lines,
never billowing (since 0.8.0). It is as thick as what was let out (grains of some fifty micrometres hide as much as their own
cross-section: through the middle of a cloud R across, a column of 3A / (2 pi R2), A being 37.5 m2 for each kilogram), so a
tonne let go is a white ball, solid for its first seconds and thinning with the square of its size as it spreads, gone in
some twenty seconds; ten tonnes in some forty. (Real vented propellant in orbit is seen for that long: a Space Shuttle's
water dump was photographed 2.5 km long, Pike 1990.) With no oxygen in the air, fuel without its own oxidiser
does not burn, and nothing burns on there (see below). Dust takes the colour of the ground of that body and biome. At night the smoke is lit
only by its own fire. On water there is spray and mist, and under water no fire. A cloud started by a blast at the
sea's surface is water thrown up, not smoke: it is cut into billows half as deep as smoke's, and its lumps shade one
another half as much, so a splash reads as bright, finely grained spray. (Cut as smoke is, a big splash seen from the
camera following the craft in read as one soft grey lump stamped over and over; 2026-10-20. The development switch
`SeaBillows`, 1, draws it as smoke again.)

![At night, on Duna, on the Mun and in orbit](img/explosions-places.jpg)

**Where the air has no oxygen in it** (Duna, Eve, Jool), since 0.13.0 (a player
[saw parts burn on Duna](https://github.com/IshiakiZ/ksp-volumetric-explosions/issues/6) as if there were air to burn in):

| | |
| --- | --- |
| Fuel and oxidiser that go up together | their fireball, as before: they burn each other |
| What they leave burning on the ground | out in one to five seconds, as soon as the oxidiser spilt with the fuel is gone (half a second times the fourth root of the kilograms spilt). It was up to three minutes, as on Kerbin |
| Burning chunks and burning pieces of wreckage | only from solid propellant, which has its oxygen in it |
| A part with nothing in it to burn | no small fireball |
| A part that overheats | no fire below 600 m/s, more above it, all of it from 2,000 m/s: at such speeds it is the air itself that glows. Its sparks, hot metal thrown off, as before |

In a vacuum all this is as it was. In the simulated air nothing burns there but a blast's own propellant either: a
kerosene blast's burning pieces burn for a second to three on the oxidiser they carry away, solid propellant burns on,
and no fire is left on the ground.

## BD Armory's explosions (0.10.0)

With [BD Armory](https://github.com/BrettRyland/BDArmory) installed, its explosions are laid as ours: its shells, rockets,
missiles and bombs, and the ammunition and fuel tanks that go up in a fight. Each is sized by the high explosive BD Armory
gives it, in kilograms of TNT. Its sound and its damage stay its own; only the picture and its light are ours. Nothing of BD
Armory's is needed for this, and without it nothing changes. `bdarmory = false` in the settings leaves its own explosions.

High explosive does not burn in the air round it as fuel does: it goes off all at once, with its oxygen in it, in a flash
over within a few hundredths of a second for a shell and some tenths for a big bomb. It leaves a ball of hot gas thick
with soot (TNT has too little oxygen in it to burn all its carbon), dark smoke as soon as it has spread and cooled, and no
fire left burning. Its ball is 3.6 m across times the cube root of the kilograms: 2.3 m for a 40 mm shell's quarter of a
kilogram, 16 m for a 500 lb bomb's 89 kg, 36 m for a tonne. What it throws reaches a little less than twice as far. A blast
with fuel in it too (a missile's warhead going up with the missile) is one blast, its fireball the sum of both.

| What went off | What you get |
| --- | --- |
| A small shell in the air (under 1.5 kg of TNT: a 40 mm shell has 0.25) | A flash and a puff of dark grey smoke that hangs where it burst and drifts, as flak's did. Laid cheaply: a few dozen bits, no shock front, no rising heat |
| A shell on paving | A low grey cloud, little dust |
| A bomb on the ground | A flash and the shock front bending the picture, a fiery brown crown, then a broad dark-brown cloud of earth with lobes in it, over a low surge of dust rolling out along the ground. Jets of earth thrown up in a fan round the crater, clods falling back out of them, a column standing over the middle |
| A fuel tank set going by the fire in it | A fuel blast, as a craft's |

A fight sets off dozens a second. Past `bdarmory_most` of them in a second (40 as installed), or more than six in one frame,
BD Armory's own are left to show until the second is up. A small shell's is laid only where a patch of air already takes
it or there is room for a patch to spare (see [Limits](Limits)). Where the simulated air runs, a small shell's burst
stays the particle engine's; bigger ones go to the air as any other blast does.
