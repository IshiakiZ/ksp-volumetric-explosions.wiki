# Limits

* On Windows' Direct3D the smoke is drawn by shaders compiled for it (`PluginData/shaders-windows.bundle`); a copy of
  the mod without that file draws sprites there, not a volume, and flat burn marks. Windows has been tried by day
  and by night, on Kerbin, the Mun, Duna, Eve, Laythe and in orbit (see [What was tested](What-was-tested)).
* The grid has 64 cells each way, stretched over the cloud, so its cells grow with the cloud. How smooth
  the smoke is comes from the particles and the billows from the shader, so the smoke does not coarsen
  with it; but a small fire at the foot of a very large cloud is drawn coarsely.
* From inside a large cloud its grid shows. With the camera in the smoke of a whole rocket, a cell of the
  grid is two metres across or more. Looked into on 2026-10-07: what shows is thick smoke ending, or light
  failing, across the width of one cell; the grid's cells lie east, north and up, so seen from inside along
  one of those lines such an edge is a straight line down the picture. Smoother reading of the grid would
  only soften it; a finer grid round the camera is what it wants, and has not been made.
* In next to no air (tried at 2.4% of Kerbin's sea level, 130 km up on Jool; presumably the same above
  about 25 km on Kerbin) an old knot of thick smoke shows as a block with rounded corners. The smoke
  there stays where the fire was instead of spreading, far thicker than the grid's cells can give an edge
  to, and with so little air there are next to no billows to cut the edge as they do lower down.
* Billows do not last: they are replaced as soon as the air has pulled them about one and a half times
  out of shape, which is half a second in a blast and half a minute in still air. How fast the air is
  doing that is taken from a grid of 32 cells each way, so a thin stream of fast smoke inside a large calm
  cloud is not told apart from the cloud, and its billows are kept too long and drawn out.
* For half a minute or so after a fire goes out, up to a tenth of the smoke shows big billows drawn out
  to more than twice their length (see [What was tested](What-was-tested)).
* Deep in a cloud seen from close by (past some ten metres of smoke along the line of sight) the billows
  are drawn more coarsely than those in front.
* A cloud flying fast is carried along whole between one grid and the next. Parts of it that are moving
  differently from the whole (its head and its tail, while it is being drawn out) still move in steps,
  smaller ones since the grids are made in C: a grid is then a frame or two old when it is drawn and not
  three to five. (Following the front of a fire thrown at 300 m/s frame by frame, its speed was 44% out
  from one frame to the next, taking the middle case, with the C# and 30% with the library, and the worst
  tenth of frames were out by 3.6 times the speed against 1.1 times. A rough measure, three runs each.)
* With TUFX's default smoothing between frames (TAA), anything see-through that moves across the view is
  smeared a little, this smoke included; that is TUFX's doing and its other settings do not do it.
* The few particles that stray right out of the grid's box are not drawn.
* The wind is invented and does not affect craft.
* The ground is known as heights on a lattice of 65 points each way under the cloud, half a metre apart
  under a small fire and two, four or eight metres under a large cloud: a ditch, a kerb or a step narrower
  than that is smoothed over, and a wall is taken as a steep bank one step wide. Something thin and tall (a
  mast, a flagpole) is left out on purpose. A building is taken as a hill the shape of its roof: smoke goes
  over it, not into it or under an overhang.
* Smoke lying at the top of a cliff or a wall hangs over the edge by no more than its own width; it does
  not pour to the bottom all at once, though what is heavy enough goes on down as it drifts.
* Smoke that is still hot does not follow falling ground: what a blast throws out level from the top of a
  bank goes on level. Only cooled smoke, dust and cold vapour run downhill, and slowly.
* Water gets spray and mist, not ripples or foam.
* Pieces of wreckage pass through things, and smoke takes a frame or two to notice an obstacle.
* Patches of smoke are put in order by where each one's smoke lies along a line of sight, on the whole: two
  patches whose smoke is truly mixed along the same line are mixed as two smokes in one stretch of air, not
  stepped through together. Other see-through things (another mod's flames, the game's particles, this mod's
  sparks) take their turn with all the smoke at once, by the distance of the nearest patch. OpenGL only, as the
  volume is: where the shader cannot be had the patches are laid over one another as before 0.5.0.
* A wake is kept as a few straight lengths for each thing (it bends where the thing turned by more than eight
  degrees); at most eight in a patch. Pieces of wreckage leave one only as far as the mod that makes them says
  they are moving (Fragmentation tells of the biggest eight). In thick dark smoke a tunnel is seen only end on:
  from the side a plane through a black column shows little but the tail it drags out after it. A small piece's
  tunnel is not seen at all (a ball a metre across through a 500 kg blast's cloud, from the side and down its way),
  and that is how it would be: from the side a hole a metre wide is a twentieth of the smoke along a line of sight
  through twenty metres of it, which changes what is seen by a few parts in a hundred; and down its way the tunnel
  is clean only for its first quarter of a second, after which the eddies in it have brought a part of the smoke
  back in patches, and a fifth of twenty metres of black smoke hides everything. What shows of a small thing going
  through real smoke is the wisp it drags out and the stir where it comes out, and those are made here of puffs a
  metre and more across. The puffs move
  with the air the wakes turn, but a wing tip's vortex is finer than they are: the smoke rolled up round it is
  drawn (a spiral round a clear core, wound in the shader), not worked out. A puff is split ahead of something
  coming only once, so a second pass through the same smoke soon after finds it no finer.
* A fuel fire on the ground burns for as long as a fifth of what blew up would feed a pool of its width (0.6.2: half a
  minute for 400 kg, a minute and a half for four tonnes, three minutes at most; it was 3 to 30 s). That is still short
  of a real spill, which is deeper than that in places and burns on in puddles for a long while. The pool itself is
  small to look at for as long as the blast's own smoke stands on it, which is a minute or so: its flames go up
  inside the foot of the column, and what shows from outside is their lowest few metres (a low mound of flame some
  thirteen metres wide and six high at the foot of a 4-tonne blast's smoke, seen from 150 m, where its flames are
  reckoned to stand twenty metres); under a small blast's smoke (400 kg) it is a few orange spots showing through.
  What is seen of the fire is mostly the patches of spilt fuel that burn round about the pool (0.6.2). **Those burn
  by day only.** A patch throws no light on the ground (a patch of air has two real lamps, and they are the blast's
  and the pool's): by night the patches were bright fires standing on ground that stayed black beside them, glowing
  shapes more than fire, so a blast in the dusk or the dark (the sun lower than ten degrees) leaves its pool alone,
  which lights the ground and its own smoke. (At twelve degrees of sun the patches are fires in daylight; at three
  degrees and at one they were already the glowing shapes of the night.) The burning
  pieces a blast throws out are still out within five seconds of landing: small fires cannot be drawn well, for a
  fire is drawn on the same grid as the smoke over it, and nothing on a grid is finer than about two and a half of
  its cells, which under a column 150 m tall is six metres or so (the patches are fed more flame than their width
  warrants for that reason, and are all drawn much of a size; and the size of the tongues the shader cuts is one for
  the whole patch of air, the pool's, so a patch's flame is a lobe or two). A fire's flames are drawn from the flame
  its particles carry, which is coarser than real flames; the tongues and folds are the shader's.
* A burn mark is also thrown onto anything standing in it that faces the same way as the ground (the
  foot of a landing leg, say).
* **BD Armory** (0.10.0). Only its pooled explosions are laid as ours: its shells', rockets', missiles' and bombs'
  warheads, ammunition going up and the fuel tanks it sets off (the rest of its effects have a page of their own:
  [With BD Armory](BD-Armory)). Past `bdarmory_most` of them in a second, or more than six in one frame,
  BD Armory's own show. A small shell's burst (under 1.5 kg of TNT) is laid only where a patch of air already takes it
  or there is room for a patch to spare (nine at once, the explosions' and the engines' trails together), so in a
  fight that has filled them the rest of the small bursts are BD Armory's own. Its explosions are found by name in its
  code: a BD Armory that renames what is read is left as it is, with a line in the log saying so. Tried with BD Armory
  1.13.1.0 only, on Windows (OpenGL and Direct3D 11). The bang is BD Armory's own, not this mod's.
