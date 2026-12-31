# Compact Pinned Start

A space-efficient theme for the redesigned Windows 11 Start menu. It keeps the native search field and power controls, reduces the pinned grid spacing, and hides unnecessary headings and labels. Its layout values are exposed as named style constants.

Author: [granterogers](https://github.com/granterogers)

![Compact Pinned Start screenshot](screenshot.png)

*Screenshot of the tested personal setup, with the separate native application launcher button and All apps section hidden. The theme does not add that button.*

## Compatibility

Tested on Windows 11 build 26300.10251 with Windows 11 Start Menu Styler 1.8. The redesigned Start menu is required. Older/classic layouts and other Windows builds have not been tested.

The theme was tested with the All apps section hidden via a separate Windows setting and a separate native application launcher. The theme itself changes neither Windows policies nor the installed app list, and does not add an All apps button. For a pinned-only layout, users may try the existing **Pinned Only on Start Menu** Windhawk mod; that combination has not yet been validated. Keep an alternative way to access all applications, such as Windows Search, if removing the native All apps section.

## Manual installation

1. Install Windows 11 Start Menu Styler in Windhawk.
2. Back up your current settings.
3. From the Styler settings tab, select Textual mode. Replace the previous configuration with the following and save.
4. Open Start. If needed, restart StartMenuExperienceHost or sign out and back in.

<details>
<summary>Content to import</summary>

```yaml
theme: ''
styleConstants:
  - 'CompactPinnedLabelsValue=Collapsed'
  - 'CompactTileHeightValue=64'
  - 'CompactTileWidthValue=64'
  - 'CompactMenuWidthValue=500'
  - 'CompactMenuHeightValue=460'
  - 'CompactRecommendationsValue=Collapsed'
  - 'CompactPinnedHeadingValue=Collapsed'
  - 'CompactAccountValue=Collapsed'
  - 'CompactPinnedAreaHeightValue=300'
  - 'CompactShowMoreValue=Collapsed'
  - 'CompactPinnedItemWidthValue=72'
  - 'CompactPinnedItemHeightValue=64'
  - 'CompactPinnedColumnsValue=6'
controlStyles:
  - target: 'TextBlock#DisplayName'
    styles:
      - 'Visibility=$CompactPinnedLabelsValue'
  - target: 'Grid#DroppedFlickerWorkaroundWrapper'
    styles:
      - 'Height=$CompactTileHeightValue'
  - target: 'Grid#DroppedFlickerWorkaroundWrapper > Border#BackgroundBorder'
    styles:
      - 'Height=$CompactTileHeightValue'
      - 'Width=$CompactTileWidthValue'
  - target: 'Grid#MainMenu'
    styles:
      - 'Width=$CompactMenuWidthValue'
  - target: 'Grid#FrameRoot'
    styles:
      - 'Height=$CompactMenuHeightValue'
  - target: 'Grid#TopLevelSuggestionsRoot'
    styles:
      - 'Visibility=$CompactRecommendationsValue'
  - target: 'TextBlock#PinnedListHeaderText'
    styles:
      - 'Visibility=$CompactPinnedHeadingValue'
  - target: 'StartDocked.UserTileView'
    styles:
      - 'Visibility=$CompactAccountValue'
  - target: 'StartMenu.PinnedList#StartMenuPinnedList > Grid#Root > GridView#PinnedList'
    styles:
      - 'MinHeight=8400'
  - target: 'StartMenu.PinnedList#StartMenuPinnedList > Grid#Root > GridView#PinnedList > Border > ScrollViewer'
    styles:
      - 'VerticalAlignment=Top'
      - 'Height=$CompactPinnedAreaHeightValue'
  - target: 'Grid#ShowMorePinnedGrid'
    styles:
      - 'Visibility=$CompactShowMoreValue'
  - target: 'GridView#PinnedList > * > ItemsWrapGrid'
    styles:
      - 'ItemWidth=$CompactPinnedItemWidthValue'
      - 'ItemHeight=$CompactPinnedItemHeightValue'
      - 'MaximumRowsOrColumns=$CompactPinnedColumnsValue'
```
</details>

## Customisation

Edit the values in Settings > Style constants. Numbers are XAML effective pixels unless otherwise noted. Adjust one at a time and test on your display.

| Constant | Default | Purpose |
| --- | --- | --- |
| CompactMenuWidthValue | 500 | Outer menu width |
| CompactMenuHeightValue | 460 | Outer menu height |
| CompactPinnedAreaHeightValue | 300 | Visible pinned scroll area |
| CompactPinnedColumnsValue | 6 | Maximum items per row |
| CompactPinnedItemWidthValue | 72 | Pinned grid item width |
| CompactPinnedItemHeightValue | 64 | Pinned grid item height |
| CompactTileWidthValue | 64 | Tile background width |
| CompactTileHeightValue | 64 | Tile height |
| CompactPinnedLabelsValue | Collapsed | App names |
| CompactRecommendationsValue | Collapsed | Recommendations |
| CompactPinnedHeadingValue | Collapsed | Pinned heading |
| CompactAccountValue | Collapsed | User profile control |
| CompactShowMoreValue | Collapsed | Expand pinned grid control |

Use Visible or Collapsed for visibility constants. Showing labels may require increasing both tile height and grid item height, and widening the tiles if names clip. If pinned apps do not fit, increase the pinned area height and outer menu height together; showing the expand control is another option. Hiding recommendations through Windows or another mod takes precedence over the theme's visibility toggle.

## Reverting

Disable the theme/mod or restore the previous saved configuration. No registry policies are installed by this theme.

## Credits

Built from the Start menu styling guide's documented selectors and tested as a personal configuration. Thanks to the Windhawk and Start Menu Styler maintainers.
