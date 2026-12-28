# ChristmasEve theme for Windows 11 Start Menu Styler

A Start menu with a snowy night background, a fir garland behind the search box, gold headings and a ribbon border.

**Author**: [Remoan-Toumani](https://github.com/Remoan-Toumani)

![Screenshot](screenshot.png)

## Notes

- Designed for dark mode, and tested on Windows 11 build 26300 at 125% scaling. In light mode, the Start menu keeps its dark colors, and the search page has a light background to match the colors of the results.
- Highlights that follow the Windows accent color look best with a red accent such as `#B01E36`.
- Matching themes: [Taskbar](https://github.com/ramensoftware/windows-11-taskbar-styling-guide/blob/main/Themes/ChristmasEve/README.md), [Notification Center](https://github.com/ramensoftware/windows-11-notification-center-styling-guide/blob/main/Themes/ChristmasEve/README.md), [File Explorer](https://github.com/ramensoftware/windows-11-file-explorer-styling-guide/blob/main/Themes/ChristmasEve/README.md).

## Theme selection

The theme is integrated into the mod and can be selected directly from the mod's
settings:

* Open the Windows 11 Start Menu Styler mod in Windhawk.
* Go to the "Settings" tab.
* Select the theme and save the settings.

## Manual installation

The theme styles can also be imported manually. To do that, follow these steps:

* Open the Windows 11 Start Menu Styler mod in Windhawk.
* Go to the "Settings" tab and select "Textual mode".
* Copy the content below to the text box and click "Save settings".

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
  - 'Panel=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Offset="0" Color="#FA0B3528"/><GradientStop Offset="0.55" Color="#FA0A2230"/><GradientStop Offset="1" Color="#FA0C1B38"/></LinearGradientBrush>'
  - 'Ribbon=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Offset="0" Color="#FFE23B4E"/><GradientStop Offset="0.5" Color="#FFF6CF73"/><GradientStop Offset="1" Color="#FF2FA567"/></LinearGradientBrush>'
  - 'SearchPanel=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Offset="0" Color="{ThemeResource SearchPanelTop}"/><GradientStop Offset="0.55" Color="{ThemeResource SearchPanelMiddle}"/><GradientStop Offset="1" Color="{ThemeResource SearchPanelBottom}"/></LinearGradientBrush>'
controlStyles:
  - target: 'StartMenu.StartBlendedFlexFrame, Cortana.UI.Views.RichSearchBoxControl, MenuFlyoutPresenter, ToolTip'
    styles:
      - 'RequestedTheme=Dark'
  - target: 'Grid#MainMenu'
    styles:
      - 'Background:=$Panel'
      - 'CornerRadius=18'
  - target: 'Border#AcrylicBorder'
    styles:
      - 'Background:=<ImageBrush Stretch="UniformToFill" AlignmentY="Top" ImageSource="https://raw.githubusercontent.com/ramensoftware/windows-11-start-menu-styling-guide/refs/heads/main/Themes/ChristmasEve/Assets/start-bg.jpg"/>'
      - 'BorderBrush:=$Ribbon'
      - 'BorderThickness=2'
      - 'CornerRadius=18'
  - target: 'Grid#CompanionRoot > Border#AcrylicBorder'
    styles:
      - 'Background:=$Panel'
      - 'BorderBrush:=$Ribbon'
      - 'BorderThickness=1.5'
      - 'CornerRadius=18'
  - target: 'Border#StartDropShadow, Border#RightCompanionDropShadow, Border#dropshadow'
    styles:
      - 'CornerRadius=18'
  - target: 'Border#AcrylicOverlay'
    styles:
      - 'Visibility=Collapsed'
  - target: 'StartMenu.SearchBoxToggleButton > Grid > Border#BorderElement, Border#TaskbarSearchBackground'
    styles:
      - 'Background=#E60A2A24'
      - 'BorderBrush=#FFF6CF73'
      - 'BorderThickness=1.5'
      - 'CornerRadius=18'
  - target: 'StartMenu.SearchBoxToggleButton > Grid > ContentPresenter > TextBlock#PlaceholderText'
    styles:
      - 'Foreground=#C5FFFFFF'
  - target: 'Border#ContentBorder@CommonStates > Grid#DroppedFlickerWorkaroundWrapper > Border#BackgroundBorder'
    styles:
      - 'BorderThickness=1'
      - 'CornerRadius=12'
      - 'Background@PointerOver=#55E23B4E'
      - 'BorderBrush@PointerOver=#AAF6CF73'
      - 'Background@Pressed=#80E23B4E'
  - target: 'TextBlock#PinnedListHeaderText, TextBlock#AllListHeadingText, TextBlock#TopLevelSuggestionsListHeaderText, TextBlock#MoreSuggestionsListHeaderText, TextBlock#ZoomedOutHeading'
    styles:
      - 'Foreground=#FFF6CF73'
  - target: 'StartMenu.FolderModal > Grid > Border'
    styles:
      - 'Background:=$Panel'
      - 'BorderBrush:=$Ribbon'
      - 'BorderThickness=1.5'
      - 'CornerRadius=16'
  - target: 'StartMenu.CategoryControl > Grid#RootGrid > Border'
    styles:
      - 'Background=#400E4A38'
      - 'BorderBrush=#60F6CF73'
      - 'BorderThickness=1'
      - 'CornerRadius=14'
  - target: 'Border#AppBorder, Border#AccentAppBorder'
    styles:
      - 'Background:=$SearchPanel'
      - 'BorderBrush:=$Ribbon'
      - 'BorderThickness=1.5'
      - 'CornerRadius=18'
  - target: 'Border#LayerBorder, Border#AccentLayerBorder'
    styles:
      - 'Visibility=Collapsed'
  - target: 'MenuFlyoutPresenter > Border'
    styles:
      - 'Background:=$Panel'
      - 'BorderBrush:=$Ribbon'
      - 'BorderThickness=1.5'
      - 'CornerRadius=12'
  - target: 'ToolTip > ContentPresenter#LayoutRoot'
    styles:
      - 'Background:=$Panel'
      - 'BorderBrush=#FFF6CF73'
themeResourceVariables:
  - 'SearchPanelTop@Dark=#FA0B3528'
  - 'SearchPanelTop@Light=#FAE3F1E9'
  - 'SearchPanelMiddle@Dark=#FA0A2230'
  - 'SearchPanelMiddle@Light=#FAE5EEF2'
  - 'SearchPanelBottom@Dark=#FA0C1B38'
  - 'SearchPanelBottom@Light=#FAE4EAF6'
```
</details>
