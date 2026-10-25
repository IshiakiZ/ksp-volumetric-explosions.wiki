# Shock fronts debris and burn marks

## The shock front

A blast in air sends out a shock front: a shell of squeezed air that leaves the fireball faster than
sound and slows to the speed of sound of the air it is in. Nothing is drawn of the shell itself. It bends
the light that passes through it, so what lies behind it ripples as it goes over: a ring round the blast
that sweeps outward across the view, and a second ring racing along the ground. Whatever stands in front
of the shell is left alone. When the front reaches the camera the camera is jolted and the whole picture
swells for a moment and springs back. Small blasts make none, and there is none in a vacuum.

It travels at the real speed, so from 70 m it has passed in a fifth of a second; from further off you
see it cross the ground towards you. `bend` in the settings makes it stronger or weaker, and `shake`
turns off what it does to the camera.

**The bang comes with it** (since 0.3.2). The game starts an explosion's sound on the instant, however far
off it is. The mod holds it back for as long as sound takes to reach the camera in the air of the place:
the flash at once, the bang a second later for every 340 metres at sea level on Kerbin, and later than
that in thin air high up. Nearer than 20 metres it is left as the game has it, and so it is where there is
no air: the game plays its bang in a vacuum, and that is not this mod's to take away. `sound_travels` in
the settings turns it off. Measured on 2026-10-08: blasts 25, 311, 600 and 1727 metres from the camera had
their sound started 0.08, 0.93, 1.77 and 5.12 seconds after the flash. What it sounds like has not been
listened to: the Mac it was made on had its sound off.

**Its own bang** (since 0.8.0). The game's bang is two recordings, the same for every blast at every distance. A real one
is made by what went off and changed by the way to the ear: close by, a crack, the pressure jumping at the front and falling
back over a few milliseconds (a Friedlander wave, longer as the cube root of the charge: a few milliseconds for kilograms,
tens for tonnes) and its reflection off the ground arriving with it; then the roar of a fuel blast's fire as it burns, and
the bang coming back off the ground, hills and buildings for seconds, later and lower each time. The air takes the high
notes off with distance (tens of decibels a kilometre at a few kilohertz, next to nothing at a hundred hertz): from a
kilometre off a blast is a thump, from several a deep boom and a long rumble. So each blast's sound is made for it on
another thread when it goes off, from its charge (a tenth of the propellant that burns, as for liquid propellants going
off on a pad), the camera's distance and whether it was near the ground: the pulse and its reflection, a deep roar with
the fire's crackle in it as long as its fire burns, three to six echoes, all of it through the low-pass the air leaves at
that distance, and its loudest moments held down as a microphone near a blast is overloaded (a soft limit); and played from
where the blast was when its sound reaches the camera, started on the sound's own clock so that it begins when the sound
arrives and not up to a frame after. As loud as it may be up to a distance that grows as the cube root of the charge
(175 m for 200 kg of TNT, 300 m for a tonne) and falling as one over the distance beyond, as a blast wave's pressure does;
small blasts are quieter than large ones, where the game's two recordings are the same for all. Made once for each class
of charge (a factor of two) and distance (half an octave), and kept. `own_bang = false` in the settings gives the game's
two recordings back, and they are played wherever a blast's own is not ready in time (nearer than 20 m, where the sound
is due at once).

Recorded from the game's own sound (2026-10-18; the sound-recording mode of AI Bridge's recorder, 200 kg of TNT's worth at
300 m and 1500 m): it starts 0.94 s after the flash at 300 m (sound takes 0.89 s; the game's own 0.90 s) and 4.5 s at
1500 m; from 300 m to 1500 m it falls 13.9 dB (one over the distance: 14). The first version was as loud at 1500 m as at
300 m (the speaker's own fall-off with distance did not act on it: its loudness is now set by the mod) and, as heard, some
10 dB under the game's recordings at the same distance (one crack and a bass too deep for small speakers); a copy of its
making in Python, checked against the recording within a decibel, set the roar and the limit that bring it level with the
game's, and recorded again: momentary loudness (BS.1770, 400 ms) at its loudest -29.9 LUFS at 300 m against the game's
-31.1, and -42.7 at 1500 m against -43.0, still the sharper at its start (its peak 7 dB over the game's).

**The ring of dust** (since 0.8.0). Behind a blast's front the air rushes outwards for a moment (the blast wind: some 15 m/s
where the front squeezes the air by a hundredth of an atmosphere, more nearer in), and over bare ground it lifts the loose
dust: films of big blasts on open ground show a low ring of dust racing out from under the fireball at the front's speed,
far beyond the crater's own skirt, and lying as a haze on the ground after. So a blast of more than a few kilograms of TNT's
worth on bare ground lifts the ground's own dust as its front sweeps over it, out to where the front still squeezes the air
by some 3 kPa (22 times the cube root of the charge in kilograms of TNT: 130 m for 200 kg, 220 m for a tonne), thinner the
further out as the push falls, low, carried out a little way by that wind and settling over five to twelve seconds; the
puffs as wide as the dust has spread where they lie, and enough of them to cover the ground swept. Not off paving or water,
nor where the air is too thin to carry a front. Filmed in the game (2026-10-18, a tonne of TNT's worth on the grass east of
the pad, from 450 m off and 40 m up, with and without the ring): from half a second after the flash a low tan skirt spreads
from under the fireball to some three times its width, and still lies round its foot five seconds on; without it, nothing
round the foot.

**On the sea** (since 0.8.0, with Natural Ocean). A blast in the water, or a fireball over it, dents the water itself where
Natural Ocean draws it, as that mod does for a craft striking the sea: the crater, its walls falling back, the rings it sends
out and the white water it leaves. The blow it is given is the blast's charge in TNT (4.2 MJ a kilogram), all of it for one in
the water and a twentieth for one over it (the push of its front reflected off the water: the most of a burst in the air goes
into the air). Filmed in the game (2026-10-18, some four tonnes of propellant 2.8 km out at sea, from 160 m): 2 m under the
water, a white dome of spray rising and spreading over twelve seconds; 3 m over it, the fireball, and the pieces it threw
splashing white where they came down. The water's own dent was not told apart in those pictures. (A hump that seemed to rise
over the fireball in its first half second was the shock front bending the view behind it, as it does over land.)

## A blast that pushes (0.9.0, off as installed)

With `blasts_push = true` in the settings file, a blast pushes the craft round it and breaks what it knocks harder than it
can take. It changes the game (a tank going up on the pad can split the rocket beside it), so it is off as it comes. The
equations are the published ones, not any other mod's (BDArmory, which also pushes and breaks parts with blasts, was what
suggested it).

**The blow.** What reaches a part from a blast is the squeezed air going past it: an impulse, the pressure over the time it
lasts, in pascal seconds. In the open air it is Kinney and Graham's (1985, *Explosive Shocks in Air*), by the distance over
the cube root of the charge in kilograms of TNT; in thinner air as Sachs's scaling has it (distances as at sea level by the
cube root of the air's pressure; the blow less by its pressure to the two thirds, more by how much slower sound is). Where
the air is thin, the blast's own gas strikes before the air has stopped it: as much of its momentum falls on each square
metre as the sphere it has spread to; in a vacuum that is all there is, and it reaches a few tens of metres. The charge is
the one the mod gives every blast (a tenth of the propellant that burns), and 1.8 times that on the ground, half of whose
blast comes back up off it.

**On a part.** The front reaches each part as it goes out (faster than sound where it squeezes the air hard), once. The
blow falls on the area the part turns to the blast (its colliders' extent across the way the blast comes), more for the
air piling up against it as it strikes: twice the blow where the front squeezes the air a little, up to eight times where
it squeezes it hard (a shock turned back off a wall), six tenths of that for a part, which is not a wall. Less than a third
of it reaches a part with something between it and the blast (another part, the ground, a building). It pushes the part
away from the blast, and turns it. A part knocked faster than it could hit the ground and survive (its crash tolerance) is
broken as a crash breaks it, and what it held goes up after it: a light, wide part (a fin, a nose cone, a solar panel)
breaks further off than a heavy one, and a broken decoupler splits the craft.

| A Jumbo's 36 t going up on the pad (6.5 t of TNT on the ground) | at 30 m | 100 m | 300 m | 1 km |
| --- | --- | --- | --- | --- |
| the front squeezes the air by | 345 kPa | 26 kPa | 5.6 kPa | 1.6 kPa |
| a kerbal (0.6 m², 94 kg) is knocked at | 28 m/s | 5.7 m/s | 1.8 m/s | 0.5 m/s |
| a solar panel (1 m², 25 kg) at | 175 m/s | 36 m/s | 11 m/s | 3.3 m/s |

Tried (2026-10-24, the Mac): two tonnes of propellant set off on the pad 15 m from the test rocket (360 kg of TNT on the
ground, 185 kPa there): the parts facing it took 500 to 620 Pa s, those behind others under a third of that; its four fins,
two nose cones and two decouplers broke (fins knocked at 19 to 72 m/s against a tolerance of 4), the tanks, engines,
boosters and pod were shoved at 0.4 to 3 m/s, and the rocket came apart at its decouplers. In space only the gas's own push,
looked at in its numbers only. On Windows (2026-10-25, the PC, its own Kerbal X, the same blast 15 m off): both decouplers,
the battery, the solar panels and both nose cones broke, the rest was shoved at 0.4 to 5.4 m/s, and the rocket came apart in three.

## Pieces of the ship

When a part is destroyed, pieces of that part may be thrown out: patches of its own skin, torn off
where its triangles meet, tumbling, falling and bouncing. How many, how big and how fast depends on
what happened. A fuel tank that burst is torn into small panels and flung, some of them burning and
trailing smoke, all of them scorched and glowing hot for a few seconds. A part that crumpled in a slow
crash leaves a few large pieces where it lay; one that hit at speed sprays small ones ahead of it. A
part that burned up mostly leaves nothing. Small parts often leave nothing either.

Since 0.8.0 a piece coming down throws up what it strikes: a puff of the ground's dust off bare ground, spray off water,
grit off paving, more and higher the harder it lands (off airless ground the dust flies out on its own paths and falls back,
as the landers' films show of anything striking the Moon); and a burning one lies burning for three to ten seconds where it
landed, its smoke thinning as its fire dies (it was out in two to five before), and goes out at once in water. Not yet looked
at closely in the game (in the ring's film the burning pieces' trails show; their landings are not told apart there).

The pieces are drawn but are not solid. Nothing in the game can be hit or damaged by one.

## Burn marks

A fire on the ground leaves a mark, and embers that glow in it for the first few seconds. It is drawn out
along the direction of a crash and fades over five minutes.

**As photographs show real ones** (since 0.8.0). Until then the mark was a round black blot with an even
fringe of fine rays, the same every time. Photographs of real burn marks (shell bursts on snow seen from
above, the scars rockets left where they blew up on the ground, the ground round a launch pad burnt by its
exhaust, a mortar's burst on paving) show them otherwise:
* **lopsided:** the char in lobes, reaching further on one side (the side a crash was going, the wind's, the
  slope's); never a circle;
* **soot thrown out in a few broad tongues and fans,** of different lengths and widening outward, each
  finely streaked along its length and ragged where it ends, with cleaner ground between them, not an even
  ring of hairlines;
* **a thin veil of soot round it,** brown where it lies thin (as smoke stains are) and black where thick,
  the ground showing through it;
* **pale ash in patches** over the char, most toward its middle;
* **a few dashes where pieces struck,** short and pointing away, most just beyond the char and fewer
  further out (a mark full of them, as on a mortar's paving, is a shell's splinters, not a fuel fire).

There are four kinds of mark, each made by `tools/fxbake` from its own random numbers (`Burn` there), with
its embers in the char and in a few bits burning out along its strongest tongues. Each fire takes one of
them at random and turns it, so no two marks are alike; a crash's mark reaches furthest the way it was
going. In the game (2026-10-19, 22:20, `tools/dev/scratch-2026-10-18b/scorch.py`: the same three blasts each
set in a fresh scene, the old marks and the new): on the pad's concrete and on the grass the new marks are irregular chars with
ragged fingers and soot streaks running outward over a thin veil, the crash's drawn out its way, where the old were the same
round black blot with a fringe of hairlines and specks every time (`dist/progress/burn-marks-before-after-2026-10-19.jpg`, not
in git). The first bake, seen at 18:46, had a char too black and even with a bubbly outline and tongues too faint to read
from above: the char's edge was broken into fingers reaching outward instead, and the tongues made stronger and more streaked.

The mark is not a sheet laid on the ground. It is thrown onto whatever is there, pixel by pixel, so it
follows ramps, steps and roofs exactly and cannot float over a slope or sink into one. (That is on OpenGL;
see [How it is drawn](How-it-is-drawn). Elsewhere it is a sheet dropped onto the ground from above, which cuts corners.)
