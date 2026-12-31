[← Fiend Client](../README.en.md) / Guide

# Getting started on Windows x64

1. Open the [latest release](https://github.com/nevxrbtw/Fiend-Client/releases/latest) and download **FiendClient.exe**. The automatic source archives contain documentation. For a buildable source bundle, choose **Fiend-Source.zip**.
2. To check the download, run `Get-FileHash .\FiendClient.exe -Algorithm SHA256` in PowerShell and compare the hash with **SHA256SUMS.txt** from the same release.
3. Launch the client, choose a Minecraft version and enter a world. Press **Right Shift**. Select **Mods** if the HUD editor opens first.
4. If you have fiend.3 or earlier, replace the EXE manually once. Starting with fiend.4, the launcher checks GitHub on startup and downloads newer stable builds automatically by default. Keep the launcher in a writable folder. Wait for the download to finish, then restart the launcher. Signed updates are checked against the embedded public key and the SHA-256 digest before installation.

## PvP setup

These mod names are from the 26.2 profile. Use **Mods** to find each one and check server rules before enabling visual changes.

- **Duels** · Draw a crosshair in PolyCrosshair. Keep CPS and Keystrokes near the edge. PolyHitbox changes the visual outline of hitboxes without changing attack range.
- **Shield fights** · Add Shield Status and armor indicators near your hotbar. Open **Overlay Tweaks → Items → Shields** to lower the shield. Use **HUD → Fire** for fire height and opacity.
- **Effects** · Place EffectTimerPlus near the armor indicators. Check for overlap with chat and the scoreboard.
- **Controls** · Check sprint and Zoomify in **Keybinds**. Use **Profiles** to switch between setups.
- **Performance** · Compare frame rate in the same scene with shaders off. Change render distance one step at a time in Sodium and watch frame stability.

![Shield position](media/overlay-shield.png)

## Display

Use **Edit HUD** to place widgets. Under **Mods → Visuals → Aspect Ratio**, enable the module and choose a preset. The world view transitions over 420 ms. Disable the module to restore the native ratio.

[Custom RP and texture studio](custom-rp.en.md)

Some categories depend on the Minecraft version. Check [compatibility](../README.en.md#compatibility) first. If you [report an issue](https://github.com/nevxrbtw/Fiend-Client/issues/new/choose), include the client version, game version, steps and expected result. Remove personal data before attaching screenshots or log excerpts.
