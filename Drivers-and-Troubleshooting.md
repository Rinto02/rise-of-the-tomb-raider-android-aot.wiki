# Drivers and Troubleshooting

## Graphics paths

The **Vulkan Driver** row chooses more than a driver:

- **System Vulkan**, **Auto** and **Bundled Turnip** use the baseline graphics path.
- Only an imported **Custom** driver uses the newer experimental graphics path.

On the author Adreno 825, the newer path renders with imported Turnip v27, while the 3D scene stayed black on the System Qualcomm driver in that path. That is why custom and System are separated.

**System Vulkan** is the safe first test on an unknown phone. Use **Import Vulkan Driver (.zip / .so)** only when you know the driver matches your GPU. **Remove Custom Driver** switches back to Auto.

If an imported custom driver fails its probe and falls back after the newer path is loaded, the scene can be black. Switch explicitly to **System Vulkan** and relaunch.

## Adreno 660 custom-driver crash

Issue #1 is open: https://github.com/Rinto02/rise-of-the-tomb-raider-android-aot/issues/1

The reporter log shows v0.2.0 on OPPO CPH2173 / Adreno 660 with imported `Turnip-Peanuts-A6xx-A7xx-2648b2059f`. It repeatedly crashes with signal 11 during `CreateDXGIFactory`, while the graphics backend is first setting up Vulkan. It does not reach device/swapchain creation, logos or menu in that log.

The baseline path is **not proven on Adreno 660 yet**. The requested bundled test, without clearing AOT or graphics caches, is:

1. **Vulkan Driver: System Vulkan** explicitly, not Auto
2. **Win-FG x2: Off**
3. **Upscaling: Off**
4. **Frame Rate: 60 FPS**
5. Keep the same resolution, Balanced and FXAA, then launch once

Report whether it crashes, stays black, or reaches logos/menu/gameplay, with a screenshot if anything appears and a fresh log either way.

## Black screen or crash

1. Set **Vulkan Driver: System Vulkan**, **Win-FG x2: Off**, **Upscaling: Off**.
2. Launch once without clearing caches.
3. If it still fails, export a fresh log with **Options → Export Log to Download**.
4. Open an issue with phone, GPU, Android version, exact settings, screenshot and log.

Do not change many settings between launches if you want the log to identify the failing path.

## Stutter and pop-in

First launch includes AOT precompile. First graphics loads can also stutter while shader and pipeline caches build, and late texture pop-in can still happen. Judge normal performance after caches have built, in the same scene and with the same settings.

## Saves

Saves are private app storage. Updating in place keeps them; **uninstalling deletes new private saves**.
