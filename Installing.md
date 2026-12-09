# Installing

Copy the `VolumetricExplosions` folder from the download into your KSP `GameData` folder and start the game. To remove it,
delete that folder.

Made on KSP 1.12.5: up to 0.9.0 on a Mac, and since then on Windows 11. 0.13.0 was made and tried on Windows 11 with
the game's Direct3D 11, on one graphics card. Its fire and smoke worked out as moving air need Direct3D 11; on OpenGL
(a Mac, Linux, or a Windows game started with `-force-glcore`) the mod makes them as particles, as 0.12.0 did (see
[The simulated air](The-simulated-air#where-it-runs), and [How it is drawn](How-it-is-drawn) for what was and was
not tried on each system).

**On a Mac.** This version's download carries the mod's library for Windows only (`vfxgrid.dll`), so on a Mac the
particles' heaviest sums are done with the mod's own code, slower; the picture is the same. A copy with the Mac's
library in it (`PluginData/vfxgrid.dylib`) uses that, with one more step if the copy came through a browser. macOS marks everything a browser downloads,
and will not let a game load a marked library without stopping to ask. So the mod does not try: it leaves
a marked library alone, says so once in the game's log, and does those sums the slow way. The picture is
the same; the frame rate while there is smoke about is lower (see [What it costs](What-it-costs)). To have the library
used, take the mark off that one file yourself, in Terminal:

```bash
xattr -d com.apple.quarantine "<your KSP folder>/GameData/VolumetricExplosions/PluginData/vfxgrid.dylib"
```

That mark is how macOS knows a file came from the internet, so only do this for a copy of the mod you
trust. A copy you build yourself (see [Building](Building)) is never marked. The log says which way it went:
`[VolumetricExplosions] grids are made by vfxgrid.dylib`, or `... by the mod's own code` with the reason.
