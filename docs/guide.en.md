[← Fiend Client](../README.en.md) / Guide

# Getting started on Windows x64

1. Open the [latest release](https://github.com/nevxrbtw/Fiend-Client/releases/latest) and download **FiendClient.exe**. The automatic source archives contain documentation. For a buildable source bundle, choose **Fiend-Source.zip**.
2. To check the download, run `Get-FileHash .\FiendClient.exe -Algorithm SHA256` in PowerShell and compare the hash with **SHA256SUMS.txt** from the same release.
3. Launch the client, choose a Minecraft version and enter a world. Press **Right Shift**. Select **Mods** if the HUD editor opens first.
4. To update later, close the game and launcher before replacing the EXE.

## Build a texture set

Open **Custom RP → Мечи** (Swords). Filter by name and select a card. You can pick items in several categories before clicking **Применить** (Apply). Click the selected card again and apply to restore its default texture.

![Sword textures](media/sword-1060.png)

## Draw in Studio

Select a texture and click **В студию**. The canvas is 16 × 16 for items and 64 × 32 for armor. **Зеркало** mirrors strokes, **Пипетка** samples colors, **Заливка** flood-fills and **Ластик** erases. Enter a six-digit HEX color next to the palette. **Отменить** undoes a change. **Сохранить** creates and applies a new PNG.

![Studio](media/studio-1060.png)

## Display

Use **Edit HUD** to place widgets. Under **Mods → Visuals → Aspect Ratio**, enable the module and choose a preset. The world view transitions over 420 ms. Disable the module to restore the native ratio.

Some categories depend on the Minecraft version. Check [compatibility](../README.en.md#compatibility) first. If you [report an issue](https://github.com/nevxrbtw/Fiend-Client/issues/new/choose), include the client version, game version, steps and expected result. Remove personal data before attaching screenshots or log excerpts.
