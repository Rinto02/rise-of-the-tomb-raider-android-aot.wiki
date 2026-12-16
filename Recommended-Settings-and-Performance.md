# Recommended Settings and Performance

## Device-tested setup

On the author Redmi Turbo 4 Pro / Adreno 825 with an imported Turnip v27 driver, the tested setup was:

- **Resolution: 1560×720**
- **Preset: Balanced**
- **Anti-Aliasing: FXAA**
- **Motion Blur: Off**
- **Depth of Field: Off**
- **Frame Rate: 60 FPS**
- **Win-FG x2: On**
- **Upscaling: SGSR1**
- **Sharpen: Default**

The author reported shimmering very low. The CI #49 test log showed 48,000 real frames → 95,983 output frames, all 95,983 upscaled with zero upscale fallback, and no crash. FXAA hid shimmering better than SMAA on that phone.

This is one phone and one driver, not a promise for every device. The exact v0.2.0 logger-off APK had not had a fresh device test at publish time; it is the tested build plus the version name, documentation and logger-off changes.

For a first test on an unknown phone, use **Vulkan Driver: System Vulkan**, **Win-FG x2: Off** and **Upscaling: Off**. Add the optional features only after the base game reaches gameplay.

## Honest performance

Performance is scene-dependent:

- Heavier scenes measured roughly **8–20 FPS** earlier.
- Balanced gameplay was reported around **25–30 real FPS** before frame generation in another scene.
- Mountain Peak samples on the imported custom-driver path showed **38 FPS** and **40 FPS**, but exact build and settings were not recorded with those screenshots.
- A Win-FG screenshot showed a measured **25→50 FPS** shift. The HUD reports measured real→screen frames, never fake arithmetic.

There is **no 80–120 FPS promise**. That range is an emulator benchmark target, not this port's result.

## Graphics rows

The launcher has **Preset**, actual-pixel **Resolution**, **Anti-Aliasing** (Off/FXAA/SMAA), **Motion Blur**, **Depth of Field**, **Frame Rate**, **Win-FG x2**, **Upscaling** (Off/SGSR1/FSR1), **Sharpen** (Low/Default/High), **Vulkan Driver** and **HUD**. **Language** is in Options and needs the language files to be present in your copy.

Resolution labels are actual pixels for your panel. On the test panel examples include 960×448, 1280×592, 1386×640, 1560×720, 1950×900 and Native. Other panels can show different heights.

ROTTR has no TAA in this DirectX 11 port, so shimmering can reduce but is not promised gone.

SGSR1 and FSR1 are real spatial upscalers. There is no FSR2, FSR3 or SGSR2 row because temporal upscaling needs motion vectors, identified depth, camera jitter and near/far/FOV data that this runtime does not have.

FSR1 look/cost and System-driver upscaling still need device proof.
