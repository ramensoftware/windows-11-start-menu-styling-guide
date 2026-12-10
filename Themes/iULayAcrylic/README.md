# iULayAcrylic theme for Windows 11 Start Menu Styler

One dark acrylic material for the Start menu background and the Start menu context menus. Layout is not changed.

The same recipe is used in every piece, so the shell looks like a single surface: blur 24, tint `#202020` at 80%, 1 px border `#26FFFFFF` (white at 15%) and corner radius 8. Companion themes with the same recipe exist for the other styler mods (taskbar flyouts, notification center and jump lists, Start menu, File Explorer menus, Settings).

**Author**: [weslleyrufinow](https://github.com/weslleyrufinow)

![Screenshot](screenshot.png)

## Notes

- Designed and tested for dark mode on Windows 11 26H2 (build 26300), Windows 11 Start Menu Styler version 1.8.
- To change the material, replace `TintOpacity="0.8"` (and `TintColor`) in all targets.

## Manual installation

To import the theme manually, follow these steps:

* Open the **Windows 11 Start Menu Styler** mod in Windhawk.
* Go to the **Settings** tab and select **Textual mode**.
* Copy the content below into the text box and click **Save settings**.

<details>
<summary>Content to import (click to expand)</summary>

```yaml
controlStyles:
  - target: 'Border#AcrylicBorder'
    styles:
      - 'Background:=<WindhawkBlur BlurAmount="24" TintColor="#202020" TintOpacity="0.8" />'
      - 'BorderBrush=#26FFFFFF'
      - 'BorderThickness=1'
      - 'CornerRadius=8'
  - target: 'Border#AcrylicOverlay'
    styles:
      - 'Visibility=Collapsed'
  - target: 'Border#AppBorder, Border#AccentAppBorder'
    styles:
      - 'Background:=<WindhawkBlur BlurAmount="24" TintColor="#202020" TintOpacity="0.8" />'
      - 'BorderBrush=#26FFFFFF'
      - 'BorderThickness=1'
      - 'CornerRadius=8'
  - target: 'Border#LayerBorder, Border#AccentLayerBorder'
    styles:
      - 'Visibility=Collapsed'
  - target: 'MenuFlyoutPresenter'
    styles:
      - 'CornerRadius=8'
  - target: 'MenuFlyoutPresenter > Border'
    styles:
      - 'Background:=<WindhawkBlur BlurAmount="24" TintColor="#202020" TintOpacity="0.8" />'
      - 'BorderBrush=#26FFFFFF'
      - 'BorderThickness=1'
      - 'CornerRadius=8'
```

</details>
