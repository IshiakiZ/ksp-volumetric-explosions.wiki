# How it is drawn, and where

**Since 0.13.0**, where the game draws with Direct3D 11, the fire and smoke are worked out as moving air on the
graphics card and drawn by the air's own programs (`PluginData/kernels-windows.bundle`), every window in one pass: see
[The simulated air](The-simulated-air). This page is about the particle engine, which draws everything on OpenGL and
on a card too slow for the air, and beside the air draws a blast's sparks, pieces, shock front and burn marks.

The particle engine's shaders (the smoke, the one that puts it on the screen, its shadow, the burn mark and the shock
front) are OpenGL text, packed into bundles without the Unity editor (see `tools/shaderpack`).

* **Mac and Linux:** the game runs on OpenGL: smoke is drawn as a volume, burn marks are thrown onto the
  ground, and shock fronts bend the picture. (Made and tested on a Mac only, up to 0.9.0. The OpenGL bundles are
  those of 2026-10-26: the shaders' changes since have not been packed for OpenGL, where 0.10.0 to 0.13.0 are
  untried.)
* **Windows:** the game runs on Direct3D 11 by default, which needs the shaders compiled. The same shaders,
  turned into HLSL and compiled with Windows' own compiler without the Unity editor
  (`tools/unityshaders/windows.py`), are in `PluginData/shaders-windows.bundle`, and the mod uses them
  wherever the game is not on OpenGL. Tried on Windows 11 (KSP 1.12.5, Direct3D 11, an NVIDIA GeForce RTX
  4080 SUPER, 2026-10-09): a rocket crashed by the pad drew its fire and smoke as a volume, the right way
  up, stopping at the ground and at the pad, at half size and enlarged; burn marks lay on the grass and the
  concrete; the shock front bent the picture with nothing turned over; on 2026-10-10, with the patches put
  together without an order, two fires side by side mingled with no seam, and engines' flames and smoke
  (Engine Flames, Rocket Smoke) were drawn into the volume; at night the fire lit what stood round it and
  the pad's floodlights lit the smoke. Started with `-force-glcore` the game runs on OpenGL and the mod
  uses its OpenGL shaders, which drew the same (since 2026-10-10 with nothing in the log: see
  [What was tested](What-was-tested)). Not yet looked at there: the shadow by itself.
  Without the bundle (an older copy of the mod) the same simulation is drawn as thousands of soft sprites
  instead, each lit from the same 3D grid, burn marks are flat sheets, and a shock front is a faint white
  ring. From 0.13.0 the simulated air takes the fire and smoke on Direct3D 11; these shaders draw what it leaves
  to the particles.

The smoke is drawn with half as many pixels each way as the screen and then enlarged (`half` in the
settings). Enlarged plainly it would smear over the outline of anything standing in it, so each small pixel
stops at the nearest or the farthest of the things behind it, turn about, and each pixel of the screen
takes its smoke from the small pixels that stopped where its own surface is. ("Where its own surface is"
allows for a surface that slopes away from the camera, as level ground does seen from low down.)

**Patches in depth order** (0.5.0). The smoke of a scene is in several patches of air at once: the cloud
of a blast, the dust of a wreck sliding, the smoke of a leak, of burning pieces, of a tank that went up
later, a rocket's trail, a ship's flame and young smoke. Each has its own grid and is walked by itself.
Until 0.5.0 each patch was then put on the screen whole, one over another, in the order the game sorts
see-through things in: by how far the middle of each patch's box is from the camera, and the ships'
patches after all the rest. Patches overlap and their boxes differ in size, so that order was wrong over
parts of the screen: the pale puffs of a small patch half inside a crash's black cloud, the middle of
its box nearer the camera, were drawn over the cloud even where they lay behind it; and a rocket's
flame lit behind a black cloud showed through the cloud.

Now every patch's walk keeps, with its colour and how much it hides, how far along each ray what it
hides lies (the depth of each step weighed by how much that step added) and how widely that is spread
along the ray (a dense cloud's sharp face hardly at all, thin smoke over all its depth). The patches that
stay where they are are walked into slots of one shared picture at half size, the ships' patches all into
one picture at full size (a flame's fine tongues keep their sharpness), and one sheet then puts all of
them on the screen together, with no order at all. As a walk goes along a ray, what it has hidden so far
is exactly how much its smoke hides of anything at that depth; so the depth and spread it kept (taken as
a bell curve along the ray) say how much of any other patch's smoke it hides, wherever that lies. Each
patch's light is dimmed by every other patch as much as the other hides in front of it: wholly by one
that lies wholly in front, not at all by one wholly behind, by half as much as it hides where the two
are mixed through the same stretch of air. The patches are separate smokes, so what they let through
together is what each lets through, in any order: the result is exact but for the bell curves, and
there is no edge anywhere where one patch goes from behind another to in front of it. (Until 2026-10-10
the patches were sorted by their depth on the whole and laid one over another, mixed only where their
depths were close; that was right wherever one patch lay plainly behind another, and the test views
below were made with it.) This is what order-independent transparency methods approximate for
separately drawn layers (a k-buffer with one layer per patch, here with each layer's own spread along
the ray), done exactly because there are seldom more than a dozen patches. It fits a hand-packed shader:
no compute shaders (which the Mac's OpenGL 4.1 has not), two extra numbers per pixel per patch, and
fewer changes of picture than before (two or three a frame instead of one per patch, each about 0.15 ms
on this Mac). Marching all patches in one pass, as Counter-Strike 2 does its smoke grenades in one
shared voxel buffer, would need every patch's dozen grids bound at once (the shader may read sixteen
textures); a frustum-shaped grid for the whole scene (Frostbite's froxels) is far too coarse for the
billows. See `tools/shaderpack/layers.glsl` and `Layers.cs`. The development switch `TestLayers` sets
the old order (1, 2), the sorted laying of before 2026-10-10 (7), a colour for each patch (3, 4) and a
view of the two nearest patches' depths and spreads (6) against the new.

**Wakes** (0.5.0). What goes through smoke leaves a tunnel in it, drawn by the smoke's own walk at the
pixel whatever the size of the grid's cells (so a piece of wreckage a metre wide cuts a hole a metre
wide): the patch keeps each moving thing's way through its smoke as a few straight lengths with their
ages, and along them the smoke is thinned (clean at first, filling in from the walls over a second or
two, the tunnel widening as it does), the walls a little thicker for the smoke pushed into them. The
billows in a wake are pushed this way and that by eddies about as wide as it is (the slope of the billows'
own pattern, read large, gives each place a way to be pushed that changes smoothly but has no order), so
the tunnel's edge is ragged and the smoke round it churned; and round a wing tip's vortex they are wound
into a spiral about a clear core, the core turning whole and the air outside it the slower the further
out. (Wound round a craft's own wake as well, as far as half a turn, the billows were drawn out into
rings, as of a record, plain to see down the wake: that winding is now held to a fifth of a turn.) See
[What the smoke does](What-the-smoke-does).

A ray is walked through the smoke in steps about as long as a pixel is wide out there, but never longer
than half a cell of the grid, so a cloud far away is walked as finely as its grid is; and where a ray
has to take longer steps to get through a great depth of smoke, the billows there are read more coarsely
to match.

Three things are left out of that walk because they cannot change the picture. Clear air is crossed in
leaps: the mod works out, for every cell of a coarser grid, how far it is to the nearest cell with any
smoke in it, and a ray in clear air goes that far at once without looking. A set of billows that counts for
nothing at the moment is not read. And the small billows are not read where the big ones have already cut
the smoke right away, which in the thin skirts of a cloud is most of the time. Of the two cameras the game
draws a flight with (one for what is within 400 m, one for what is beyond), a cloud is drawn only by those
it reaches into.

And one thing is left out that can change the picture, by less than can be seen: smoke too thin to show.
A cloud is wrapped in haze thinner than anything visible, and a ray used to be walked through all of it,
billows and all, to add up to nothing. Now each ray keeps count of the most that the smoke it has passed
over could have hidden, and until that comes to `thin` 255ths of what is behind (2, as installed) the smoke
is passed over; from there on everything counts as before, and flame always does. `thin = 0` walks all of it.

The game's log says which is in use: `[VolumetricExplosions] smoke is drawn as a volume`, or
`... as sprites` with the reason; and whether the simulated air runs (see
[The simulated air](The-simulated-air#where-it-runs)).

**The grids are made in C** where the mod's library can be used. The download carries the one for Windows
(`PluginData/vfxgrid.dll`). The mod loads one on a Mac too (`vfxgrid.dylib`, in a copy that has it: see
[Installing](Installing); the library is built for Intel processors, which is what the game itself is built for, and
Apple's own processors run both the same way) and on Linux (`vfxgrid.so`). On Windows `./build.sh` makes the DLL with Microsoft's own C compiler where Visual Studio or its
Build Tools are there; one made so was run in the game on 2026-10-09 and made the same grids as the C# to
the last place (`NativeCheck`, see [What was tested](What-was-tested)). On a Mac `OTHERS=1 ./build.sh`
makes both where it finds a compiler that can (Zig, or MinGW for Windows alone). The Windows one made so with
Zig 0.17.0 was run in the game on Windows on 2026-10-10 and made the same grids as the C# too; **the Linux one
has never been run, and neither is in the download yet**: a library that goes wrong takes the whole game
down with it, which the mod's own code cannot do. Wherever the library is
missing the same sums are done in C#, as they always were, spread over the processor's cores; the picture
is the same either way, and only the frame rate differs.

While there is smoke or a burn mark in view, the mod asks the game's camera to keep a depth picture of
the scene (the game's own light cones at the space centre do the same at night). That is how the smoke
knows what is in front of it.

**Shadows** (0.5.0). In sunlight each patch of smoke throws its shadow on whatever is under it: the ground, the
pad, the buildings, the ships. A box is drawn out from the patch's grid away from the sun, down to the ground,
and for each place the game has drawn inside it (found from the same depth picture) the way to the sun is
followed back into the grid, where how much smoke lies between each cell and the sun is already kept (it is
what the smoke's own light is worked out from). The place is darkened by as much of the sunlight as that smoke
takes, and never past seven tenths, since the light of the open sky is still there. A face turned from the sun
is left as it is. Drawn after everything solid and before anything see-through, so the smoke does not darken
itself. One more small shader (`tools/shaderpack/shadow.glsl`), packed for OpenGL and built for Direct3D like the
rest (`shaders-windows.bundle`); `shadows = false` in the settings switches it off. The simulated air throws its own
shadow, whatever `shadows` says.

**Lamps** (0.5.0). At night smoke is lit by the lamps round about as well as by its own fire: the four of the
scene's lamps that light a patch most, each falling off much as the game's own lamps' light does. See
[engines' smoke and flames](Engines-smoke-and-flames#lamps).

## With Smooth Running

Where Smooth Running draws each frame at its own moment (carrying every craft on to where it has got to between the
game's physics steps), a patch that goes along with a ship (an engine's flame, its young smoke) is drawn where that ship
is drawn, and one kept beside the ship flown in space where the ship flown is: read from Keystone by name, so this mod
needs neither (2026-10-18). Without it, a flame would stand behind its nozzle by up to a step: five metres at 260 m/s.
