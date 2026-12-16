# FAQ and Known Issues

## Is this an emulator or JIT?

No. It is a Native AOT Port. Your phone precompiles code from your own PC copy at first launch, then locks. There is no JIT during gameplay. A later locked AOT miss on an untested path is possible and will stop loudly rather than silently using JIT.

It is not a source port; no original source code was used.

## Why do the buttons stay in list mode?

Touch does not switch automatically. Tap the bottom-centre **PLAY** pill for gameplay controls. **NAV**, **MAP** and **PAUSE** return to the menu layout. See [Controls](Controls).

## Why is there no TAA, FSR2 or FSR3?

ROTTR DirectX 11 has no TAA option in this port. Anti-Aliasing is Off, FXAA or SMAA.

SGSR1 and FSR1 are spatial. FSR2/FSR3/SGSR2 would need motion vectors, identified depth, camera jitter and near/far/FOV data that this runtime does not have, so no fake temporal row ships.

## Are the FPS numbers real?

The HUD counts measured frames. With Win-FG it shows the measured real→screen shift, for example `25→50`. Performance is scene-dependent and there is no 80–120 FPS promise.

## Known issues in v0.2.0

- Early port: performance and heat are scene-, phone- and driver-dependent.
- Other phones, GPUs and drivers are unproven. Adreno 660 custom-driver crash is open in issue #1.
- FSR1, System-driver upscaling, external mouse, non-English language files and physical-gamepad rumble still need device proof.
- Shimmering can reduce with FXAA and SGSR1 on the test phone, but is not promised gone.
- Cutscene stretch is off deliberately; black sides stay stable. The movie-only SKIP detector may not appear and did not appear in the author test.
- Late texture pop-in can still happen, especially while first-run caches build.
- A later locked AOT miss on an untested path is possible.
- Exact v0.2.0 logger-off APK had no fresh device test at publish time.
- Uninstall deletes new private saves.

## How do I report a bug?

Use **Options → Export Log to Download**. Include the fresh log, phone/GPU/Android version, exact Graphics settings, what you expected, what happened, and a screenshot if anything is visible.
