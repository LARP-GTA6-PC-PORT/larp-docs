# Settings

**Settings → Graphics**: Console quality profile, Quality preset, **Undo** reverts the last profile change only.

**Settings → Display**: resolution (24 sizes, aspect filter), HDR, frame cap. **Auto** takes your display group first.

**Settings → Advanced**: shader preparation mode (Full default, Balanced, Fast), GPU crash diagnostics.

| Option | Default | Effect |
|---|---|---|
| Frame pacing | On | Evens frames below the cap, adds slight delay |
| Rain fix | On | Restores rain in free roam on 1.0.2.1 |
| Anisotropic filtering | 16× | Off returns the game's own |
| Raw Reflections | Off | RTX + Ray Reconstruction only |
| Overlay | Simple | Off / Simple / Full |

`LARP_FRAME_PACING=0`, `LARP_RAIN_FIX=0`, `LARP_RR_RAW=1`, `LARP_ANISO_16=0` override the saved value for one launch; the launcher clears them.
