# Real crash smoke, and what the mod does about it

(What this page says the mod does is the particle engine's. From 0.13.0, where the game draws with Direct3D 11, a
crash's fire and smoke are worked out as moving air instead: see [The simulated air](The-simulated-air). What it says
of real fires and crashes holds for both.)

Written for 0.5.0 (2026-10-09), after a film of crashes with Fragmentation, of which the user said: "I feel like
the smoke isn't super realistic with how it appears from the rocket", and "there are some issues with smoke
layering, like what gets rendered over what... lighter smoke over darker smoke when it's behind the darker smoke."
What real fuel fires and crashes look like, from fire science and from footage of real accidents, and what in the
mod was changed to match.

## How a fuel fireball turns to smoke

* **It is luminous all through at first.** The yellow of a hydrocarbon flame is the glow of soot particles a
  couple of thousand degrees hot, formed in the fuel-rich gas and burnt again at the flame front; soot that leaves
  the flame without burning, once cooled, is the black smoke (Glassman and Yetter, *Combustion*, 4th ed., 2008,
  on soot). So the dark does not come first: it comes where the burning stops.
* **Size and time.** Fireballs from ruptured tanks of hydrocarbon fuel follow cube-root laws: a largest diameter
  of about 5.8 m x M^(1/3) and a duration of about 0.45 s x M^(1/3) for M kilograms (Roberts' laws, as the UK
  Health and Safety Executive uses them: [HSE RR1185](https://www.hse.gov.uk/Research/assets/docs/rr1185.pdf);
  measured: 279 kg of propane gave 41 to 45 m and 3 to 3.8 s, 1,708 kg gave 71 to 85 m and 6.6 to 7 s). For rocket
  propellants NASA's collection of 47 tests and accidents gives, for kerosene (RP-1) and liquid oxygen, about
  3.8 m x M^0.325 and 0.26 s x M^0.349 ([NASA TM X-53314](https://ntrs.nasa.gov/citations/19650022652)): for
  four tonnes some 56 m and 5 s. The mod's fireballs keep that shape of law, a little smaller (4 t: 19 m across in
  radius), and burn for 0.8 + 0.3 x radius seconds (7 s at 4 t). The same report notes that kerosene is consumed
  only partly in the fireball, and that the puddles left burned on for hours: the mod's ground fire after a crash.
* **How it grows and rises.** A fireball from a tank on the ground starts as a hemisphere, swells into a flattened
  ball, reaches its largest size about a third of the way through its life, and then lifts off and rises at a
  steady speed, as a mushroom with a stem, its middle going from one radius to about three radii up while it burns
  (HSE RR1185, which also gives the cap as about twice as wide as its stem).
* **Where and when the smoke appears.** Filmed frame by frame, an 80-tonne fuel fireball was luminous all through
  for its first second, with a bright yellow-white edge (about 1300 degrees); in its second second soot built up,
  its colour went over to a light red (about 900 degrees) and about a tenth of its surface turned dark and sooty
  ([Crawley 1982](https://www.icheme.org/media/25177/the-assessment-of-major-hazards-icheme-symposium-series-71-1982-11-crawley.pdf)).
  After that the luminous core shrinks inside a growing dark skin until the whole is a black cloud, as in the films
  of the Antares Orb-3 failure (28 October 2014) and the Falcon 9 AMOS-6 explosion (1 September 2016), which left a
  thick black plume ([Spaceflight101's frames](https://spaceflight101.com/falcon-9-on-pad-explosion-still-frames/)).
  In big fuel fires the dark smoke blankets the outside, with luminous patches appearing at random in it
  ([Steinhaus et al.](https://era.ed.ac.uk/items/f5637103-3b74-4823-ad58-c0ad0000c2ee/full)). No source was found
  that describes the dark as coming in separate dots: in every film it comes in patches and sheets.

**What was wrong:** each bit of the mod's fireball cooled at a pace of its own (a throw of the dice per bit), a
tenth of the smoky bits were dark from the first frame, the "rind" of smoke round the outside came into view at
once, and each bit's soot was a dense ball two metres across with flame or clear air between it and the next: the
fireball came up spotted with dark balls, the "blobs" of the film. **Now:** how fast each bit cools follows a
smooth pattern over the ball (a few broad patches fixed for the blast, the top soonest), the outermost bits stay
luminous for the first second or so, the rind is hot gas that turns to smoke as it cools (from a third of the way
through the burning), and each bit's soot is spread half as wide again with the same smoke in it, so that
neighbours run into sheets. (`SiteBlasts.cs`, Fireball; `TestSoot = 1` for the old way.)

## The colour of the smoke, by what burns

| Propellant | Smoke |
| --- | --- |
| Kerosene (RP-1) and oxygen | black, with brown where it is thin and the sun is behind it. Heavy fuels burning in pools give off a tenth of their weight as soot or more (crude oil 0.10 to 0.15 g a gram: [NIST](https://firedoc.nist.gov/article/sXcyXYQBWEcjUZEYysfm)) |
| Liquid hydrogen and oxygen | hardly any smoke: it burns completely (NASA TM X-53314); what is seen is steam, white |
| Solid propellant (with aluminium) | white and pale grey: aluminium oxide and hydrogen chloride ([NASA](https://ntrs.nasa.gov/api/citations/19720015140/downloads/19720015140.pdf)) |
| Hypergolic (hydrazines and nitrogen tetroxide) | orange-brown: nitrogen dioxide; the Proton-M of 2 July 2013, with some 170 t of hydrazine fuel aboard, left an orange-tinged cloud that drifted towards Baikonur ([Space.com](https://www.space.com/21811-russian-rocket-crash-details-revealed.html)); Challenger's fireball showed the reddish brown of its orbiter's thruster propellants at its edge ([Rogers report](https://www.nasa.gov/history/rogersrep/v1ch3.htm)) |

The mod already gave each fuel its fire and smoke colours (see [What decides the look](What-decides-how-an-explosion-looks));
nothing was changed there. The game's stock propellants have no hypergolic tank.

## A wreck burning on the ground

* **Pool fires breathe.** A fire of liquid fuel puffs at about 1.5 / sqrt(D) times a second for a pool D metres
  across (Cetegen and Ahmed, *Combustion and Flame* 93, 1993; [a summary](https://arxiv.org/pdf/1803.10400)): 0.5
  a second at 10 m. The mod's ground fires already breathed at that rate, sending up a bubble of hot gas with each
  breath. Their flames reach about 0.235 Q^(2/5) - 1.02 D metres for Q kilowatts (Heskestad).
* **Big ones are mostly smoke.** Over pools of some ten metres the flame is blanketed in its own black smoke: a
  steady luminous base under a pulsing upper part, luminous patches appearing at random in the smoke round it
  (Koseki, *Fire Technology* 25, 1989, as summarised in [DNV's pool fire model](https://mysoftware.dnv.com/download/public/phast/technical_documentation/07_fire_models/POLF%20Pool%20Fire%20Model%20Theory.pdf);
  Steinhaus et al., above). A 20 m kerosene fire radiates a quarter of what a clean gas fire does, for the smoke
  ([Mizner and Eyre 1982](https://www.icheme.org/media/25178/the-assessment-of-major-hazards-icheme-symposium-series-71-1982-12-mizner.pdf)).
* **A plume widens as it climbs.** The rising smoke draws in the air round it and widens at a steady angle: its
  radius grows by about an eighth of the height it has risen (an entrainment coefficient of about 0.1: Morton,
  Taylor and Turner, *Proceedings of the Royal Society* A 234, 1956), and it leans over in a wind once the wind is
  stronger than its rise (in the American Gas Association's rule the cosine of the lean is one over the square root
  of the wind against the fire's own buoyant speed, DNV, above).
* **Burning pieces** send up a thin plume of their own, narrow at the piece, and a piece still flying leaves a
  trail.
* **A pool burns for as long as its depth lasts.** A large pool of liquid fuel burns down at a steady rate whatever
  its width: 0.039 kg a second from each square metre for kerosene, 0.054 for jet fuel (Babrauskas, *Estimating large
  pool fire burning rates*, Fire Technology 19, 1983), which is three to four millimetres of its depth a minute. So
  how long a spill burns is how deep it lies: a centimetre of kerosene is gone in about three minutes. **In the
  mod** (0.6.2) a fifth of what blew up is taken to be left in a pool as wide as the fire is drawn, burning at a
  twentieth of a kilogram a second to the square metre: 2.6 seconds times the kilograms to the power 0.42, which is
  half a minute for 400 kg, a minute and a half for four tonnes and three minutes at most. Until then it was 3 to
  30 s whatever was spilt. Spills that overlap burn as one pool as wide as both together; and some of what is spilt
  burns where the blast threw it, in one to three patches round about the pool, which are what is seen of the fire
  while the blast's smoke stands on the pool (in daylight; with the sun lower than ten degrees the pool burns alone: see [Limits](Limits))
  (`Plan.cs`, `burn`; `SiteBlasts.cs`, AddFire).

**What was wrong:** the smoke of a burning piece of wreckage (fed in by Fragmentation) was laid as an engine's is:
thrown out at twenty metres a second, a puff every half second, each puff hanging as a dark ball over the wreck; a
chunk thrown by a blast burning where it landed made a dense puff rising at 0.6 m/s every sixth of a second, which
gathered into a black ball; a tank split open sprayed puffs as an engine's smoke, which hung behind a sliding wreck
as a row of white balls. **Now:** something burning with no jet sends its smoke up as a plume of many small puffs,
hot and unseen as it leaves the fire and coming into view as it cools, rising at a couple of metres a second and
widening as it climbs; dust a wreck throws up is cold, low and mostly the ground's colour; a split tank's spray is a
low mist that thins away within a second or two. (`SiteExhaust.cs`, Smoulder and Spray; `SiteBlasts.cs`, Trail.)
**Since 0.8.0** a bigger fire's plume goes up faster, as real ones do: a plume's speed grows as the fifth root of the
fire's heat (McCaffrey's plume), and a fire burning over an area gives heat as the area, so beyond a wreck's size (1.5 m)
its smoke rises faster as the fire's width to the 0.4: some ten metres a second off a pool of fuel 28 m across, whose
smoke now stands as a black column leaning with the wind (Fragmentation's burning spills, 2026-10-18), where it had
lain over the fire as a low ball.

## Things going through smoke

* **Vortex streets.** Behind a blunt body the wake sheds eddies turning one way and the other, at a Strouhal number
  near 0.2 (frequency times width over speed) over a very wide range of speeds (Williamson, *Annual Review of
  Fluid Mechanics* 28, 1996): one each way for about every five widths of the path.
* **Wing-tip vortices.** A wing carrying lift leaves two tubes of air turning against each other at its tips, each
  of circulation about lift / (air density x speed x span), which sink behind the craft, carrying each other down
  (Gerz, Holzäpfel and Darracq, *Progress in Aerospace Sciences* 38, 2002).

The mod's three answers (look ahead and split the smoke in the way; a tunnel drawn at the pixel; the air left
turning) are described under [What the smoke does](What-the-smoke-does).

## How games draw several volumes together

Each patch of the mod's air is a volume walked by itself. Putting several on the screen in the right order is an
old problem of see-through things, with these known answers:

* **One grid for everything:** Frostbite puts all the scene's fog and smoke into one grid shaped like the camera's
  view (8 by 8 pixel tiles, 64 slices deep) and integrates it front to back once, so overlapping sources come out
  right by construction ([Hillaire, SIGGRAPH 2015](https://www.slideshare.net/DICEStudio/physically-based-and-unified-volumetric-rendering-in-frostbite));
  far too coarse for billows a pixel across, and it needs compute shaders, which the Mac's OpenGL 4.1 has not.
  Unreal's volumetric fog is the same kind ([Epic](https://dev.epicgames.com/documentation/en-us/unreal-engine/volumetric-fog-in-unreal-engine));
  its heterogeneous volumes are drawn one by one, and its documents warn that overlapping ones can look wrong
  ([Epic](https://dev.epicgames.com/documentation/en-us/unreal-engine/heterogeneous-volumes-in-unreal-engine)).
* **Walking all volumes in one pass:** marching each pixel once through every overlapping patch, summing their
  smoke at each step, is exact (Counter-Strike 2's smoke grenades are voxel grids of about half a metre, and a
  grenade's blast opens a hole in them that heals over half a second to five seconds: an unofficial
  [account](https://memorin.app/mechanics/smoke-voxels); Valve has published nothing on how several smokes are
  drawn). For the mod it would need every patch's dozen grids bound at once, and a shader can read sixteen
  textures.
* **Depth peeling** ([Everitt, NVIDIA, 2001](http://developer.download.nvidia.com/assets/gamedev/docs/OrderIndependentTransparency.pdf))
  draws the layers front to back in as many passes as there are layers; **k-buffers**
  ([Bavoil et al., I3D 2007](https://www.sci.utah.edu/~csilva/papers/i3d2007.pdf)) keep a few layers per pixel
  and sort them; **weighted blended transparency**
  ([McGuire and Bavoil, 2013](https://casual-effects.blogspot.com/2014/03/weighted-blended-order-independent.html))
  blends without sorting by weights that fall with depth, which lets far smoke show through near; IO
  Interactive's smoke in *007 First Light* uses order-independent transparency to sit right against foliage
  ([PCGH](https://www.pcgameshardware.de/007-First-Light-Spiel-75274/Specials/Release-Test-Benchmarks-Review-1537195/2/)).
* **Noise cut only into the edges** ("the high detail noise is always applied as an erosion from the edge of the
  base cloud shape": [Schneider, SIGGRAPH 2015](https://www.advances.realtimerendering.com/s2015/The%20Real-time%20Volumetric%20Cloudscapes%20of%20Horizon%20-%20Zero%20Dawn%20-%20ARTR.pdf))
  is what the mod's billows already do; and smoke that comes into being without popping is grown or faded in, never
  switched on ([alpha erosion](https://vfxdoc.readthedocs.io/en/latest/shaders/alpha-erosion/)): here, hot gas
  whose soot comes into view as it cools.

**What was wrong:** each patch was put on the screen whole, in the order the game sorts see-through things in (the
middle of each box's distance from the camera; the ships' patches after all the rest). **Now:** a k-buffer with one
layer per patch, sorted exactly: each walk keeps where along each ray its smoke lies, and one pass lays the patches
on per pixel, farthest first, mixing those at much the same depth. See [How it is drawn](How-it-is-drawn).
