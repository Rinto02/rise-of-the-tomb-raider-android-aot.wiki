# Installation

## Requirements

- ARM64 Android phone
- Android 10 / API 29 or newer
- Your own PC copy of *Rise of the Tomb Raider*, including `ROTTR.exe` and the `.tiger` archives
- Enough free storage for the game, the on-device AOT cache and graphics caches

The author test phone is a Redmi Turbo 4 Pro with Snapdragon 8s Gen 4, Adreno 825 and 12/256 GB. Other phones, GPUs and drivers are not guaranteed.

## Install and import

1. Install the v0.2.0 APK from the repository releases. It installs over v0.1.0 with the same signing.
2. Copy your own PC game folder to the phone.
3. Open the app and use **Choose Folder**, or **Choose Data Pack (ZIP)** if your copy is packed that way.
4. For the safest first test, open **Graphics** and set **Vulkan Driver: System Vulkan**.
5. Press **Start** and let the first launch finish.

First launch takes time. The phone precompiles the AOT cache from your copy before gameplay, and first graphics loads can stutter while shader and pipeline caches build. Later launches should reuse those caches.

Do not clear **Clear AOT Cache** unless troubleshooting asks for it. Clearing it means the game must precompile again and first-run graphics stutter can return.

## Saves

Saves are kept in private app storage (`data/data`). **Uninstalling the app deletes new private saves.** Updating in place is the safe route.

## Logs

For a bug report, use **Options → Export Log to Download** and attach the fresh log to a GitHub issue. Routine loggers are off in v0.2.0, but the diagnostic header and crash/fatal reporting remain so the build, phone and settings can be identified.
