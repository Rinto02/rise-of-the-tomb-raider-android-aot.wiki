# Controls

## Touch controls

**Touch Controls: Always On.** Touch is hidden only for a real external gamepad.

The controls do **not** switch automatically in v0.2.0. They start in the menu/list layout so menus work immediately, because there is no reliable game signal that tells the port when a menu, movie or gameplay is on screen.

Tap the **PLAY** pill at the bottom centre to switch to gameplay controls. The small **NAV** button switches back. **MAP** and **PAUSE** also return to the menu layout, so tap **PLAY** again when you go back into gameplay.

Gameplay controls include:

- Move and camera sticks
- **JUMP** (A), **DODGE** (B), **INTERACT** (X), **MELEE** (Y)
- **AIM**, **INSTINCT**, **SPRINT**, **HEAL**
- Weapon chip for **BOW**, **PISTOL**, **SHOTGUN** and **RIFLE**
- While AIM is held: **FIRE**, **RELOAD**, **SPECIAL** and **ZOOM**
- **NAV**, **MAP** and **PAUSE**

The menu layout has D-pad arrows, **CONFIRM**, **BACK**, **MAP**, **PAUSE** and **PLAY**.

If **PLAY** is missing or tapping it does not change the controls, open an issue with a full-screen screenshot before tapping it, a fresh log from **Options → Export Log to Download**, and whether you changed the touch layout in the editor. See issue #2: https://github.com/Rinto02/rise-of-the-tomb-raider-android-aot/issues/2

## Touch editor

Use **Controls → Customize Controller Layout**. The editor has **GAME**, **AIM**, **WEAPON** and **NAV** tabs, drag positioning, touch size and opacity. **Reset Controller** restores the default layout.

## Physical gamepad

A real external gamepad hides touch controls. The pad is sent as a gamepad only; the old keyboard mirror that broke B/Y was deleted and the author confirmed ROTTR gamepad problems fixed on the test pad.

Rumble is heavy-actions-only. Physical-gamepad rumble and external mouse still need wider device proof.
