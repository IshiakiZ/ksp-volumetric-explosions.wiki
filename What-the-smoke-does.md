# What the smoke does

This page is about the particle engine's smoke. From 0.13.0, where the game draws with Direct3D 11, the fire and smoke
are worked out as moving air instead ([The simulated air](The-simulated-air)): it rises on its own heat, is mixed
by eddies, is carried by the wind, lies on the ground and goes round buildings because the air does, not by the rules
below; craft
are not solid to it, and the particles' wakes and vortices are not in it. Where the air does not run, all of this page
holds.

* It rises as a bubble of hot gas that rolls over itself (which is what makes a mushroom), draws a stem
  up after it, slows, and then drifts.
* **A fuel fireball turns to smoke from the outside in** (0.5.0). For its first second or so it is luminous
  all through (its soot is glowing: that is what makes the flame yellow); then the soot goes dark where the
  burning stops, which is where cold air gets in: round the outside, soonest on the rising cap and in a few
  broad patches, so that a dark skin closes round the fire with the flame showing through it, and the
  luminous core shrinks until the whole is a black cloud. Until 0.5.0 each bit of the fire cooled at a
  pace of its own, and a tenth of the smoky bits were dark from the first frame: the fireball came up
  spotted with black balls. Each bit's soot is spread wider now too, so that neighbours run together into
  sheets. See [Real crash smoke](Real-crash-smoke).
* **What burns on after a crash sends up plumes** (0.5.0): a burning piece of wreckage, a chunk thrown by a
  blast burning where it landed, each sends its smoke up as hot gas that comes into view as it cools,
  narrow where it leaves the fire and widening as it climbs (by about an eighth of the height it has
  risen), leaning on the wind. Until 0.5.0 such smoke was laid as an engine's is, thrown out at twenty
  metres a second in a puff every half second, and hung over the wreck as dark balls. A wreck scraping
  along throws up dust behind it, cold and low, mostly the ground's own colour; a tank split open sprays a
  low mist that thins away within a second or two, instead of the row of white balls it left before.
* **Things that go through smoke leave a wake** (0.5.0; settings `predict`, `wakes`, `vortices`). The way
  each craft, kerbal or piece of wreckage in or near the smoke is going is looked ahead along for half a
  second, and the puffs it will pass through (across a winged craft's whole span) are split into smaller
  ones before it gets there, once each (the smoke in them kept), so that it pushes aside finer smoke.
  Behind it a tunnel as wide as it is, drawn at the pixel whatever the grid, is clear at first and fills
  in from its ragged walls over a second or two, widening as it does, the smoke round it churned by eddies
  about as wide as the tunnel that come up within a quarter of a second and die away over several. The air
  in its wake is dragged after it (a fifth of its speed close behind it, dying away within a second or
  so), and the wake runs on a third of a second's going out of the cloud, so smoke it has gone through is
  drawn out of the cloud after it in a wisp; and the air left turning there winds the smoke round: behind
  a blunt thing in eddies turning one way and then the other every two and a half widths (a vortex street,
  shed at about a fifth of the speed over the width); behind a craft's wings in two tubes turning against
  each other at the tips, as strong as the lift the wings carry (circulation = lift / (air density x speed
  x span)). Each tube turns the air round it as a vortex does, out to beyond the other tube, so between the
  two the air goes down and outside them it goes up: the pair sinks, carrying the smoke between them and
  the craft's own wake down with it (the trench a craft leaves in a cloud it flies through), and round each
  tube the smoke is drawn out into a spiral about a clear core. The tubes fade to half their strength in
  about three seconds. A rocket in the trail its own engines are laying turns and drags that smoke but
  clears no tunnel in it (its exhaust fills its way).
* A fire left on the ground breathes. With each breath a bubble of hot gas goes up from it, turning over
  as it climbs and drawing the air in behind it; one after another these carry the smoke up as a column,
  roll it into billows on the way, and pull nearby smoke in towards the fire.
* **It burns for as long as there is fuel for it** (0.6.2). A pool of kerosene burns away at about a
  twentieth of a kilogram a second from each square metre; taking a fifth of what blew up to be left lying
  in a pool as wide as the fire is drawn, that is half a minute for 400 kg, a minute and a half for four
  tonnes, nearly three minutes for twenty, and never more than three, dying down over the last two fifths
  of it. Until 0.6.2 it was three seconds to half a minute whatever was spilt (fifteen seconds for a
  tonne), and a wreck's fire was dying down by the time its blast's smoke had lifted enough for it to be
  seen. And what is spilt where a pool is burning already runs into it: one pool as wide as both together,
  burning for as long as their fuel lasts over that width. (A rocket that comes down in one place blows up
  tank by tank; each used to leave a pool of its own, up to eight of them on the same spot.)
* **Spilt fuel burns round about the pool too** (0.6.2). Not all that a blast spills lies in one pool under
  it: some is thrown out and burns where it falls, in patches from just inside the fireball's rim to half
  as far out again, further the way the wreck was going. One for a blast a few metres wide, three for a big
  one; each a fire of its own, a quarter to a half as wide as the pool, its flames standing a few times its
  width, out sooner than the pool is. They are what is seen of the fire first, and for most of the time it
  burns: the pool is under the foot of the blast's own smoke for its first minute, and until 0.6.2 it was
  all there was. In daylight only: with the sun lower than ten degrees a blast leaves its pool alone (the patches throw no light on the
  ground, and by night that shows: see [Limits](Limits)).

![A 4-tonne and a 400 kg blast beside the pad, before and in 0.6.2, each picture in a scene of its own loaded afresh, in still air, from 150 m. By day the old fire is one small blob under the smoke and is out by 30 s (10 s for 400 kg); the new one burns round about the pool too and goes on for a minute and a half (half a minute). By night the old fire has left a dead grey column by 40 s; the new one still burns under it and lights it](img/explosions-fires-burn-on.jpg)
* **Under time warp it goes on at the game's own pace** (0.13.0;
  [asked for by a player](https://github.com/IshiakiZ/ksp-volumetric-explosions/issues/6) whose smoke hung frozen
  for hours of warp). On rails the game's clock runs up to 100,000 times as fast as the one the smoke went by. Now
  each frame's time is taken in two parts: a step of up to a fifth of a second, worked out as ever, and all the rest
  in one go, each puff taken straight to where its rise, its drag, the wind, its growth and its fading bring it, or
  let go if it would be gone by then. So a skip of hours costs no more than one of seconds, and as the smoke goes,
  its cost goes with it. Fires and pools burn out by the same clock, burning pieces burn out and cool by it, and a
  nuclear cloud climbs and spreads by it. Physics warp was never wrong: it speeds up the smoke's clock too. The
  simulated air keeps the game's clock as well: under physics warp it takes longer steps, and on rails what burns and
  how long its windows are kept go by the game's clock. It has not yet been flown under warp.
* It leans and drifts on a wind, when there is one, and mostly there is none. The game has no wind, so
  one is made up for each place and half hour (setting `breeze`): nine times in ten the air is still, and
  smoke goes straight up on its own heat and hangs where it is; otherwise it is most often a light air or a
  light breeze (half a metre to two and a half a second, ten metres up), now and then up to a moderate
  breeze, and about one time in five hundred a strong wind (six to ten). The ground holds it back: it goes
  as the logarithm of the height over how rough the ground is, so over grass smoke two metres up goes with
  seven tenths of the ten-metre wind, smoke lying on the ground with a third or less, and at night, when the
  air near the ground settles into layers, with less still (half of it at a metre); higher up it gains,
  which leans a column over more the higher it gets. With Natural Weather installed the weather's own wind
  is taken instead, at each height as the weather has it (it holds the wind back near the ground in its own
  way, and is still or nearly so at two metres more than half the time), so smoke drifts as the weather
  says: calm at night, a sea breeze by day, a gust front under a storm. It comes in gusts in proportion to it (none in still air)
  that travel downwind, and swings from side to side. A blast's own heat and spread are far stronger than a
  light wind for its first seconds: its column stands nearly upright and leans only higher up. It moves the
  smoke only, never your craft.
* It is stirred by eddies of three sizes, which are carried along by that wind as real ones are, so smoke
  drifting with the wind is wound up by the eddy it is in. It spreads by mixing with the air around it and
  thins as it spreads, so it lingers for a minute or so and fades by getting thinner.
* A later blast shoves aside the smoke of an earlier one.
* **Ships push it about.** A craft moving through smoke parts it and drags it along in its wake, and a
  running engine blows it away down the line of its exhaust.
* **It does not pass through solid things.** The ground, buildings and the parts of ships turn it aside.
* **It lies on the ground as the ground really is.** The mod sounds the ground under every cloud (a few
  thousand of the game's own collision queries, on its worker threads, again whenever the cloud outgrows
  or drifts off what has been sounded) and keeps its height on a lattice. None of the smoke is under the
  ground: a puff that would reach below it is stood on it, flatter and wider, and each part of it stands
  on the ground under that part, so the foot of a cloud follows a slope down, dips into a hollow and hangs
  over an edge like a blanket instead of ending flat in the air. A blast on a slope throws its fire and
  dust out over the ground as it lies, up the slope and down it. The air near the ground goes along it, up
  a rise and down a fall. And smoke that has cooled, dust and cold vapour, being heavier than air, run
  slowly downhill where they lie on a slope (about a metre a second on a slope of one in three), while
  what is still hot goes up as before. Over water the sea is the ground.
* It is thick. The body of a cloud is solid to look at, and nothing shows through it: where less than a
  fiftieth of the light behind would get through, none does. Billows are cut only into its surface, so it
  ends in rounded bulges with creases between them and not in a blur.
* **The billows belong to the smoke.** Every particle carries with it the place whose billows it shows,
  so a billow rises with the smoke it is made of, turns in the eddies that carry it and is drawn out as
  the smoke spreads, instead of the smoke sliding through a pattern that stands still in the air. Billows
  are replaced by fresh ones as eddies in real smoke come and go, small ones twice as often as big ones.
  There are always three sets of each size on the go, a third of a lifetime apart, each counting for
  nothing when it is new, for most in the middle of its life and for nothing again at its end: so the
  shape of a cloud changes at one even rate. (With two sets, as it was until 2026-10-07, a cloud held its
  shape for most of a second, changed in a rush, and held again.)
* **How fast its billows change depends on what the smoke is doing.** A set of billows is kept for as long
  as the air where the smoke is takes to pull it out of shape by about one and a half times its own size,
  and no longer: half a second or a second in what a blast flings out and a fire sends up, ten or twenty
  seconds in a cloud drifting on the wind, twenty to forty in smoke left hanging in still air, which
  hardly changes at all. (Until the evening of 2026-10-07 all the smoke of an explosion changed its big
  billows every 2.8 seconds and its small ones every 1.4, whatever it was doing: smoke that had come to
  rest went on churning as fast as the fire, and for some seconds after a blast the billows of the fastest
  smoke were drawn out into streaks. What the change is worth, and what it costs, is under [What was tested](What-was-tested).)
* A puff that strays off on its own is not a soft ball: where there is little smoke round about, the
  billows cut right through it and leave a ragged scrap.
* It is shaded as a volume: the side away from the sun is dark, the underside darker, each billow has a
  lit side and a shaded one, thin smoke in front of the sun shines, and firelight shows on it from inside.
* It is hidden by whatever stands in front of it, and stops at whatever it meets.
* Between one grid and the next (a grid takes a few frames to make) the shader carries the smoke on at
  the speed each part of it was moving, so it moves every frame and not in steps. Where a whole cloud is
  flying along (the fire of a ship that blew up at speed), its box goes along with it meanwhile.

![A rocket flying up through hanging smoke](img/explosions-through.jpg)

![Above: a fire three metres from the side wall of the launch pad's ramp, with the ground taken as one flat plane (as it was until 2026-10-07) and as it really lies. Below: a fire on a mountainside, and the cloud of a rocket that crashed on a hillside at 769 m/s](img/explosions-ground.jpg)
