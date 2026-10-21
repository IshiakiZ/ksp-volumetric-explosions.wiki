# What decides how an explosion looks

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
does not burn. Dust takes the colour of the ground of that body and biome. At night the smoke is lit
only by its own fire. On water there is spray and mist, and under water no fire. A cloud started by a blast at the
sea's surface is water thrown up, not smoke: it is cut into billows half as deep as smoke's, and its lumps shade one
another half as much, so a splash reads as bright, finely grained spray. (Cut as smoke is, a big splash seen from the
camera following the craft in read as one soft grey lump stamped over and over; 2026-10-20. The development switch
`SeaBillows`, 1, draws it as smoke again.)

![At night, on Duna, on the Mun and in orbit](img/explosions-places.jpg)
