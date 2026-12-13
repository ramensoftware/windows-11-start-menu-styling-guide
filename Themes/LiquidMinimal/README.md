# LiquidMinimal theme for Windows 11 Start Menu Styler

A sculpted obsidian liquid-glass Start Menu & Search theme (CornerRadius=24, capsule search bar & footer buttons, side-by-side layout) that dynamically adapts to your Windows 11 accent color (SystemAccentColor -> Obsidian gradient). Designed as part of the unified **LiquidMinimal** suite alongside the companion [Taskbar](https://github.com/ramensoftware/windows-11-taskbar-styling-guide/pull/739) and [Notification Center](https://github.com/ramensoftware/windows-11-notification-center-styling-guide/pull/155) themes.

**Author**: [nyaa666](https://github.com/nyaa666)

![LiquidMinimal preview](preview.png)

![LiquidMinimal Suite Showcase](showcase.png)

> [!NOTE]
> - Designed for Windows 11 **Dark Mode**.
> - This standalone theme uses the `newLayoutSideBySide` Start menu layout. It incorporates styles from [Fluid by Sand216](https://github.com/ramensoftware/windows-11-start-menu-styling-guide/blob/main/Themes/Fluid/README.md), which are included below; no preset is required.
> - Hover states, active search focus, and glass rim highlights automatically adapt to your Windows accent color (**Settings -> Personalization -> Colors**). Web search suggestions use neutral frosted obsidian glass for seamless contrast with any accent color.

## Manual installation

To import the theme manually, follow these steps:

* Open the **Windows 11 Start Menu Styler** mod in Windhawk.
* Go to the **Settings** tab and select **Textual mode**.
* Copy the content below into the text box and click **Save settings**.

<details>
<summary>Content to import (click to expand)</summary>

```yaml
theme: ""
disableNewStartMenuLayout: newLayoutSideBySide
styleConstants:
  - 'borderColor=<LinearGradientBrush x:Key="ShellTaskbarItemGradientStrokeColorSecondaryBrush" MappingMode="Absolute" StartPoint="0,0" EndPoint="0,3"><LinearGradientBrush.GradientStops><GradientStop Offset="0.33" Color="#1AFFFFFF" /><GradientStop Offset="1" Color="#0FFFFFFF" /></LinearGradientBrush.GradientStops></LinearGradientBrush>'
  - 'backgroundNormal=<SolidColorBrush Color="{ThemeResource ControlFillColorDefault}" />'
  - 'backgroundHover=<SolidColorBrush Color="{ThemeResource ControlFillColorSecondary}" />'
  - 'backgroundPressed=<SolidColorBrush Color="{ThemeResource ControlFillColorTertiary}" />'
  - 'glassMain=<WindhawkBlur BlurAmount="22" TintColor="#200B0C10" TintSaturation="1.60" TintLuminosityOpacity="0.30" FallbackColor="#FF0D0E12"/>'
  - 'glassSection=<WindhawkBlur BlurAmount="18" TintColor="#1C0E1015" TintSaturation="1.45" TintLuminosityOpacity="0.26" FallbackColor="#FF111318"/>'
  - 'glassSearch=<WindhawkBlur BlurAmount="22" TintColor="#200B0C10" TintSaturation="1.60" TintLuminosityOpacity="0.30" FallbackColor="#FF0D0E12"/>'
  - 'glassFlyout=<WindhawkBlur BlurAmount="22" TintColor="#2A0C0D12" TintSaturation="1.55" TintLuminosityOpacity="0.34" FallbackColor="#FF111217"/>'
  - 'surfaceNormal=<LinearGradientBrush StartPoint="0,0" EndPoint="1,1"><GradientStop Color="#18FFFFFF" Offset="0.0"/><GradientStop Color="#1214161D" Offset="0.48"/><GradientStop Color="#16090A0D" Offset="1.0"/></LinearGradientBrush>'
  - 'surfaceSoft=<LinearGradientBrush StartPoint="0,0" EndPoint="1,1"><GradientStop Color="#12FFFFFF" Offset="0.0"/><GradientStop Color="#1012141A" Offset="0.45"/><GradientStop Color="#1C090A0D" Offset="1.0"/></LinearGradientBrush>'
  - 'surfaceSearch=<LinearGradientBrush StartPoint="0,0" EndPoint="1,1"><GradientStop Color="#1CFFFFFF" Offset="0.0"/><GradientStop Color="#1A151820" Offset="0.50"/><GradientStop Color="#240A0B0E" Offset="1.0"/></LinearGradientBrush>'
  - 'surfaceSearchActive=<LinearGradientBrush Opacity="0.30" StartPoint="0,0" EndPoint="1,1"><GradientStop Color="{ThemeResource SystemAccentColor}" Offset="0.0"/><GradientStop Color="{ThemeResource SystemAccentColorDark2}" Offset="0.52"/><GradientStop Color="#FF0A0B0E" Offset="1.0"/></LinearGradientBrush>'
  - 'surfaceHover=<LinearGradientBrush Opacity="0.32" StartPoint="0,0" EndPoint="1,1"><GradientStop Color="{ThemeResource SystemAccentColor}" Offset="0.0"/><GradientStop Color="{ThemeResource SystemAccentColorDark2}" Offset="0.55"/><GradientStop Color="#FF0B0C10" Offset="1.0"/></LinearGradientBrush>'
  - 'surfacePressed=<LinearGradientBrush Opacity="0.46" StartPoint="0,0" EndPoint="1,1"><GradientStop Color="{ThemeResource SystemAccentColorLight1}" Offset="0.0"/><GradientStop Color="{ThemeResource SystemAccentColorDark1}" Offset="0.52"/><GradientStop Color="#FF0E1015" Offset="1.0"/></LinearGradientBrush>'
  - 'rimLight=<LinearGradientBrush Opacity="0.52" StartPoint="0,0" EndPoint="1,1"><GradientStop Color="#FFFFFFFF" Offset="0.0"/><GradientStop Color="{ThemeResource SystemAccentColor}" Offset="0.25"/><GradientStop Color="#22FFFFFF" Offset="0.55"/><GradientStop Color="#240A0B0E" Offset="0.80"/><GradientStop Color="{ThemeResource SystemAccentColorLight1}" Offset="1.0"/></LinearGradientBrush>'
  - 'rimLightSoft=<LinearGradientBrush Opacity="0.38" StartPoint="0,0" EndPoint="1,1"><GradientStop Color="#FFFFFFFF" Offset="0.0"/><GradientStop Color="{ThemeResource SystemAccentColor}" Offset="0.28"/><GradientStop Color="#1CFFFFFF" Offset="0.60"/><GradientStop Color="{ThemeResource SystemAccentColorLight1}" Offset="1.0"/></LinearGradientBrush>'
  - 'rimLightHover=<LinearGradientBrush Opacity="0.86" StartPoint="0,0" EndPoint="1,1"><GradientStop Color="{ThemeResource SystemAccentColorLight2}" Offset="0.0"/><GradientStop Color="{ThemeResource SystemAccentColor}" Offset="0.45"/><GradientStop Color="#880B0C10" Offset="0.78"/><GradientStop Color="{ThemeResource SystemAccentColorLight1}" Offset="1.0"/></LinearGradientBrush>'
  - 'itemBorderNormal=<SolidColorBrush Color="White" Opacity="0.00"/>'
  - 'itemBorderHover=<LinearGradientBrush Opacity="0.72" StartPoint="0,0" EndPoint="1,1"><GradientStop Color="{ThemeResource SystemAccentColorLight2}" Offset="0.0"/><GradientStop Color="{ThemeResource SystemAccentColor}" Offset="0.50"/><GradientStop Color="#660B0C10" Offset="1.0"/></LinearGradientBrush>'
  - 'itemBorderPressed=<LinearGradientBrush Opacity="0.88" StartPoint="0,0" EndPoint="1,1"><GradientStop Color="{ThemeResource SystemAccentColorLight2}" Offset="0.0"/><GradientStop Color="{ThemeResource SystemAccentColor}" Offset="0.48"/><GradientStop Color="{ThemeResource SystemAccentColorLight1}" Offset="1.0"/></LinearGradientBrush>'
controlStyles:
  - target: 'Border#ContentBorder@CommonStates > Grid > Border#BackgroundBorder'
    styles:
      - 'BorderThickness=2'
      - 'BorderBrush@PointerOver:=$borderColor'
      - 'BorderBrush@Pressed:=$borderColor'
  - target: 'Button > Grid@CommonStates > Border#BackgroundBorder'
    styles:
      - 'BorderThickness=2'
      - 'BorderBrush@PointerOver:=$borderColor'
      - 'BorderBrush@Pressed:=$borderColor'
      - 'BackgroundSizing=InnerBorderEdge'
  - target: 'StartMenu.CategoryControl > Grid > Border'
    styles:
      - 'BorderThickness=2'
      - 'BorderBrush:=$borderColor'
      - 'BackgroundSizing=InnerBorderEdge'
      - 'Background:=<SolidColorBrush Color="{ThemeResource ControlFillColorDefault}" />'
      - 'Opacity=0.8'
  - target: 'Grid#LayoutRoot'
    styles:
      - 'BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />'
  - target: 'Border#BackgroundBorder'
    styles:
      - 'BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />'
  - target: 'Button#Header > Border@CommonStates'
    styles:
      - 'BorderThickness=2'
      - 'BorderBrush@PointerOver:=$borderColor'
      - 'BorderBrush@Pressed:=$borderColor'
      - 'BackgroundSizing=InnerBorderEdge'
  - target: 'ListViewItem > Grid@CommonStates > Border#BorderBackground'
    styles:
      - 'BorderThickness=2'
      - 'BorderBrush@PointerOver:=$borderColor'
      - 'BorderBrush@Pressed:=$borderColor'
      - 'BackgroundSizing=InnerBorderEdge'
  - target: 'StartMenu.SearchBoxToggleButton > Grid@CommonStates > Border#BorderElement'
    styles:
      - 'CornerRadius=4'
      - 'BorderThickness=1'
      - 'BorderBrush:=$borderColor'
      - 'Background@Checked:=$backgroundNormal'
      - 'Background@CheckedPointerOver:=$backgroundHover'
      - 'Background@CheckedPressed:=$backgroundPressed'
      - 'BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />'
  - target: 'Button#HideMoreSuggestionsButton > Grid@CommonStates > Border#BackgroundBorder'
    styles:
      - 'Background@Normal:=$backgroundNormal'
      - 'BorderBrush@Normal:=$borderColor'
      - 'BorderBrush@PointerOver:=$borderColor'
      - 'BorderBrush@Pressed:=$borderColor'
      - 'Background@PointerOver:=$backgroundHover'
      - 'Background@Pressed:=$backgroundPressed'
      - 'BorderThickness=1'
      - 'Margin=2'
  - target: 'Button#ShowMoreSuggestionsButton > Grid@CommonStates > Border#BackgroundBorder'
    styles:
      - 'Background@Normal:=$backgroundNormal'
      - 'BorderBrush@Normal:=$borderColor'
      - 'BorderBrush@PointerOver:=$borderColor'
      - 'BorderBrush@Pressed:=$borderColor'
      - 'Background@PointerOver:=$backgroundHover'
      - 'Background@Pressed:=$backgroundPressed'
      - 'BorderThickness=1'
      - 'Margin=2'
  - target: 'StartMenu.FolderModal > Grid#Root > Border'
    styles:
      - 'BorderThickness=1'
      - 'BorderBrush:=$borderColor'
  - target: 'MenuFlyoutPresenter > Border'
    styles:
      - 'BorderThickness=1'
      - 'BorderBrush:=$borderColor'
  - target: 'Border#ContentBorder@CommonStates > Grid#DroppedFlickerWorkaroundWrapper > ContentPresenter#ContentPresenter > ContentControl > Grid#RootGrid > Border#LogoBackgroundPlate > Image#AllAppsItemLogo'
    styles:
      - 'RenderTransform@Pressed:=<ScaleTransform ScaleX="0.8" ScaleY="0.8" />'
      - 'RenderTransformOrigin=0.5,0.5'
  - target: 'StartDocked.NavigationPaneButton > Grid@CommonStates > Border#BackgroundBorder'
    styles:
      - 'BorderThickness=1'
      - 'BorderBrush@PointerOver:=$borderColor'
      - 'BorderBrush@Pressed:=$borderColor'
      - 'BackgroundSizing=InnerBorderEdge'
  - target: 'StartDocked.AppListViewItem > Grid@CommonStates > Border#BackgroundBorder'
    styles:
      - 'BorderThickness=1'
      - 'BorderBrush@PointerOver:=$borderColor'
      - 'BorderBrush@Pressed:=$borderColor'
      - 'BackgroundSizing=InnerBorderEdge'
  - target: 'Microsoft.UI.Xaml.Controls.DropDownButton > Grid@CommonStates'
    styles:
      - 'Background@PointerOver:=$backgroundHover'
      - 'Background@Pressed:=$backgroundPressed'
      - 'BorderBrush@PointerOver:=$borderColor'
      - 'BorderBrush@Pressed:=$borderColor'
      - 'BackgroundSizing=InnerBorderEdge'
      - 'Background@Normal:=$backgroundNormal'
      - 'BorderBrush@Normal:=$borderColor'
      - 'Padding=9,3,7,4'
  - target: 'Border#ContentBorder@CommonStates > Grid#DroppedFlickerWorkaroundWrapper > ContentPresenter#ContentPresenter > ContentControl > Grid#RootGrid > Grid#LogoContainer > Image#AllAppsTileLogo'
    styles:
      - 'RenderTransform@Pressed:=<ScaleTransform ScaleX="0.8" ScaleY="0.8" />'
      - 'RenderTransformOrigin=0.5,0.5'
  - target: 'Border#ContentBorder@CommonStates > Grid#DroppedFlickerWorkaroundWrapper > ContentPresenter > Grid > Grid#LogoContainer > Grid'
    styles:
      - 'RenderTransform@Pressed:=<ScaleTransform ScaleX="0.8" ScaleY="0.8" />'
      - 'RenderTransformOrigin=0.5,0.5'
  - target: 'Grid#ContentBorder@CommonStates > Grid#DroppedFlickerWorkaroundWrapper > ContentPresenter > Grid > Grid#LogoContainer > Grid'
    styles:
      - 'RenderTransform@Pressed:=<ScaleTransform ScaleX="0.8" ScaleY="0.8" />'
      - 'RenderTransformOrigin=0.5,0.5'
  - target: 'ScrollViewer#MenuFlyoutPresenterScrollViewer > Border > Grid > ScrollContentPresenter > ItemsPresenter > StackPanel'
    styles:
      - 'ChildrenTransitions:=<TransitionCollection><EntranceThemeTransition IsStaggeringEnabled="False" FromHorizontalOffset="-25" FromVerticalOffset="0" /></TransitionCollection>'
  - target: 'FlyoutPresenter > Border > ScrollViewer > Border > Grid > ScrollContentPresenter > ContentPresenter > Border'
    styles:
      - 'BorderBrush:=$borderColor'
      - 'BorderThickness=1'
  - target: 'Button > ContentPresenter#ContentPresenter@CommonStates'
    styles:
      - 'Background@PointerOver:=$backgroundHover'
      - 'Background@Pressed:=$backgroundPressed'
      - 'BorderBrush@PointerOver:=$borderColor'
      - 'BorderBrush@Pressed:=$borderColor'
      - 'BorderThickness=1'
      - 'Background@Normal=Transparent'
  - target: 'Grid@SearchBoxInputStates > Border#TaskbarSearchBackground'
    styles:
      - 'CornerRadius=4'
      - 'Background@ActiveInput:=$backgroundNormal'
      - 'BorderBrush:=$borderColor'
      - 'BorderThickness=1'
      - 'Background@SearchBoxHover:=$backgroundHover'
      - 'Background@NoFocus:=$backgroundNormal'
      - 'BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />'
  - target: 'Border@CommonStates > Grid#DroppedFlickerWorkaroundWrapper > ContentPresenter > Grid > Grid#LogoContainer > Image'
    styles:
      - 'RenderTransform@Pressed:=<ScaleTransform ScaleX="0.8" ScaleY="0.8" />'
      - 'RenderTransformOrigin=0.5,0.5'
  - target: 'Grid#ContentBorder@CommonStates > ContentPresenter > Grid > Grid#LogoContainer > Grid'
    styles:
      - 'RenderTransform@Pressed:=<ScaleTransform ScaleX="0.8" ScaleY="0.8" />'
      - 'RenderTransformOrigin=0.5,0.5'
  - target: 'Border#AcrylicBorder'
    styles:
      - 'Background:=$glassMain'
      - BorderThickness=1.25
      - 'BorderBrush:=$rimLight'
      - CornerRadius=24
      - BackgroundSizing=InnerBorderEdge
  - target: 'Border#AcrylicOverlay'
    styles:
      - Visibility=Collapsed
  - target: 'Border#AppBorder, Border#AccentAppBorder'
    styles:
      - 'Background:=$glassSearch'
      - BorderThickness=1.25
      - 'BorderBrush:=$rimLight'
      - CornerRadius=22
      - BackgroundSizing=InnerBorderEdge
  - target: 'Border#LayerBorder, Border#AccentLayerBorder'
    styles:
      - Visibility=Collapsed
  - target: 'Border#StartDropShadow, Border#RootGridDropShadow, Border#DropShadow, Border#dropshadow'
    styles:
      - Opacity=0.45
      - CornerRadius=24
  - target: StartMenu.SearchBoxToggleButton
    styles:
      - 'Margin=0,6,0,-8'
  - target: 'StartMenu.SearchBoxToggleButton > Grid@CommonStates > Border#BorderElement'
    styles:
      - CornerRadius=18
      - BorderThickness=1
      - Margin=0
      - BackgroundSizing=InnerBorderEdge
      - 'Background@Checked:=$surfaceSearch'
      - 'Background@CheckedPointerOver:=$surfaceHover'
      - 'Background@CheckedPressed:=$surfacePressed'
      - 'BorderBrush@Checked:=$rimLightSoft'
      - 'BorderBrush@CheckedPointerOver:=$rimLightHover'
      - 'BorderBrush@CheckedPressed:=$itemBorderPressed'
      - 'BackgroundTransition:=<BrushTransition Duration="0:0:0.083"/>'
  - target: 'Grid@SearchBoxInputStates > Border#TaskbarSearchBackground'
    styles:
      - CornerRadius=18
      - BorderThickness=1
      - BackgroundSizing=InnerBorderEdge
      - 'BorderBrush@NoFocus:=$rimLightSoft'
      - 'BorderBrush@SearchBoxHover:=$rimLightHover'
      - 'BorderBrush@ActiveInput:=$rimLightHover'
      - 'Background@NoFocus:=$surfaceSearch'
      - 'Background@SearchBoxHover:=$surfaceHover'
      - 'Background@ActiveInput:=$surfaceSearchActive'
      - 'BackgroundTransition:=<BrushTransition Duration="0:0:0.083"/>'
  - target: 'Grid#SideBySidePinnedWrapper'
    styles:
      - HorizontalAlignment=Stretch
  - target: 'ScrollViewer#SideBySidePinnedScrollViewer'
    styles:
      - Margin=0
      - Padding=0
  - target: 'ScrollViewer#SideBySidePinnedScrollViewer > Border#Root'
    styles:
      - 'Background:=$surfaceSoft'
      - BorderThickness=1
      - 'BorderBrush:=$rimLightSoft'
      - CornerRadius=16
      - 'Margin=8,0,4,6'
      - BackgroundSizing=InnerBorderEdge
  - target: 'StartMenu.PinnedList#StartMenuPinnedList'
    styles:
      - Margin=0
      - 'Padding=4,4,4,4'
  - target: 'Grid#TopLevelSuggestionsContainer'
    styles:
      - 'Margin=8,0,4,0'
      - HorizontalAlignment=Stretch
      - Background=Transparent
  - target: 'GridView#RecommendedList'
    styles:
      - Margin=0
      - HorizontalAlignment=Stretch
  - target: 'GridView#RecommendedList > Border'
    styles:
      - 'Background:=$surfaceSoft'
      - BorderThickness=1
      - 'BorderBrush:=$rimLightSoft'
      - CornerRadius=16
      - 'Margin=0,0,0,2'
      - 'Padding=4,2,4,2'
      - BackgroundSizing=InnerBorderEdge
  - target: 'StartDocked.AllAppsGridListView#AppsList'
    styles:
      - Margin=0
      - 'Padding=4,4,4,10'
      - HorizontalAlignment=Stretch
  - target: 'GridView#AllAppsGrid'
    styles:
      - Margin=0
      - Padding=0
      - HorizontalAlignment=Stretch
  - target: 'GridView#AllAppsGrid > Border > Grid#SideBySidePinnedWrapper > ScrollViewer#ScrollViewer'
    styles:
      - Margin=0
      - Padding=0
      - HorizontalAlignment=Stretch
  - target: 'GridView#AllAppsGrid > Border > Grid#SideBySidePinnedWrapper > ScrollViewer#ScrollViewer > Border#Root'
    styles:
      - 'Background:=$surfaceSoft'
      - BorderThickness=1
      - 'BorderBrush:=$rimLightSoft'
      - CornerRadius=16
      - 'Margin=2,0,4,6'
      - Padding=0
      - BackgroundSizing=InnerBorderEdge
  - target: StartDocked.AppListViewItem
    styles:
      - 'Margin=0,1,0,1'
      - HorizontalAlignment=Stretch
  - target: 'StartDocked.AppListViewItem > Grid@CommonStates > Border#BackgroundBorder, ListViewItem > Grid@CommonStates > Border#BorderBackground, Border#ContentBorder@CommonStates > Grid > Border#BackgroundBorder, GridViewItem > Grid@CommonStates > Border#BackgroundBorder'
    styles:
      - CornerRadius=12
      - 'Margin=1,1,1,1'
      - BackgroundSizing=InnerBorderEdge
      - 'BackgroundTransition:=<BrushTransition Duration="0:0:0.083"/>'
      - 'Background@Normal=Transparent'
      - 'BorderBrush@Normal:=$itemBorderNormal'
      - 'BorderThickness@Normal=1'
      - 'Background@PointerOver:=$surfaceHover'
      - 'BorderBrush@PointerOver:=$itemBorderHover'
      - 'BorderThickness@PointerOver=1'
      - 'Background@Pressed:=$surfacePressed'
      - 'BorderBrush@Pressed:=$itemBorderPressed'
      - 'BorderThickness@Pressed=1'
  - target: 'StartDocked.NavigationPaneView#UserControl > Grid#RootPanel'
    styles:
      - Margin=-5
      - HorizontalAlignment=Right
  - target: 'StartDocked.NavigationPaneButton > Grid@CommonStates > Border#BackgroundBorder'
    styles:
      - CornerRadius=16
      - BorderThickness=1
      - BackgroundSizing=InnerBorderEdge
      - 'Background@Normal:=$surfaceNormal'
      - 'BorderBrush@Normal:=$rimLightSoft'
      - 'Background@PointerOver:=$surfaceHover'
      - 'BorderBrush@PointerOver:=$rimLightHover'
      - 'Background@Pressed:=$surfacePressed'
      - 'BorderBrush@Pressed:=$itemBorderPressed'
      - 'BackgroundTransition:=<BrushTransition Duration="0:0:0.083"/>'
  - target: 'StartDocked.PowerOptionsView#PowerButton > Grid@CommonStates > Border#BackgroundBorder'
    styles:
      - CornerRadius=16
      - BorderThickness=1
      - 'Margin=2,0,0,0'
      - BackgroundSizing=InnerBorderEdge
      - 'Background@Normal:=$surfaceNormal'
      - 'BorderBrush@Normal:=$rimLightSoft'
      - 'Background@PointerOver:=$surfaceHover'
      - 'BorderBrush@PointerOver:=$rimLightHover'
      - 'Background@Pressed:=$surfacePressed'
      - 'BorderBrush@Pressed:=$itemBorderPressed'
      - 'BackgroundTransition:=<BrushTransition Duration="0:0:0.083"/>'
  - target: 'StartMenu.ExpandedFolderList > Grid > Border, StartMenu.FolderModal > Grid > Border'
    styles:
      - 'Background:=$glassSection'
      - BorderThickness=1.25
      - 'BorderBrush:=$rimLight'
      - CornerRadius=20
      - BackgroundSizing=InnerBorderEdge
  - target: 'MenuFlyoutPresenter > Border, FlyoutPresenter > Border'
    styles:
      - 'Background:=$glassFlyout'
      - BorderThickness=1.25
      - 'BorderBrush:=$rimLight'
      - CornerRadius=16
      - Padding=4
      - BackgroundSizing=InnerBorderEdge
  - target: 'Cortana.UI.Views.RichSearchBoxControl#SearchBoxControl > Grid#RootGrid'
    styles:
      - CornerRadius=18
      - BorderThickness=1
      - 'Margin=0,2,0,4'
      - 'Background:=$surfaceSearch'
      - 'BorderBrush:=$rimLightSoft'
  - target: 'Button#HideMoreSuggestionsButton > Grid@CommonStates > Border#BackgroundBorder, Button#ShowMoreSuggestionsButton > Grid@CommonStates > Border#BackgroundBorder'
    styles:
      - CornerRadius=12
      - BorderThickness=1
      - BackgroundSizing=InnerBorderEdge
      - 'Background@Normal:=$surfaceNormal'
      - 'BorderBrush@Normal:=$rimLightSoft'
      - 'Background@PointerOver:=$surfaceHover'
      - 'BorderBrush@PointerOver:=$rimLightHover'
      - 'Background@Pressed:=$surfacePressed'
      - 'BorderBrush@Pressed:=$itemBorderPressed'
webContentStyles:
  - target: '*'
    styles:
      - 'transition: background-color 0.083s ease-in-out !important'
  - target: 'html, body, #root'
    styles:
      - 'background: transparent !important;'
  - target: '[role="listitem"]'
    styles:
      - 'background: transparent !important;'
      - 'border: none !important;'
      - 'box-shadow: none !important;'
  - target: '[role="option"]'
    styles:
      - 'background: transparent !important;'
      - 'border: none !important;'
      - 'box-shadow: none !important;'
  - target: .suggContainer
    styles:
      - 'background: transparent !important;'
      - 'border: 1px solid transparent !important;'
      - 'border-radius: 12px !important;'
      - 'box-sizing: border-box !important;'
      - 'transition: background 0.083s ease, border-color 0.083s ease, transform 0.083s ease !important;'
  - target: '.suggContainer:hover'
    styles:
      - 'background: linear-gradient(135deg, rgba(255, 255, 255, 0.14), rgba(12, 13, 18, 0.42)) !important;'
      - 'border-color: rgba(255, 255, 255, 0.28) !important;'
  - target: '.suggContainer:active'
    styles:
      - 'background: linear-gradient(135deg, rgba(255, 255, 255, 0.22), rgba(16, 18, 24, 0.54)) !important;'
      - 'border-color: rgba(255, 255, 255, 0.42) !important;'
      - 'transform: scale(0.995) !important;'
  - target: '#qfPreviewPane .chip, #qfPreviewPane .scope-tile > div, #qfPreviewPane .quick-link'
    styles:
      - 'background: linear-gradient(135deg, rgba(255, 255, 255, 0.09), rgba(12, 13, 18, 0.26)) !important;'
      - 'border: 1px solid rgba(255, 255, 255, 0.20) !important;'
      - 'border-radius: 14px !important;'
      - 'color: #F7F8FA !important;'
      - 'transition: background 0.083s ease, border-color 0.083s ease, transform 0.083s ease !important;'
  - target: '#qfPreviewPane .chip:hover, #qfPreviewPane .scope-tile > div:hover, #qfPreviewPane .quick-link:hover'
    styles:
      - 'background: linear-gradient(135deg, rgba(255, 255, 255, 0.16), rgba(14, 16, 22, 0.46)) !important;'
      - 'border-color: rgba(255, 255, 255, 0.34) !important;'
  - target: '#qfPreviewPane .chip:active, #qfPreviewPane .quick-link:active'
    styles:
      - 'background: linear-gradient(135deg, rgba(255, 255, 255, 0.24), rgba(18, 20, 28, 0.56)) !important;'
      - 'border-color: rgba(255, 255, 255, 0.48) !important;'
      - 'transform: scale(0.98) !important;'
  - target: '#qfPreviewPane .card, #qfPreviewPane .app-card, #qfPreviewPane .top-app-item, #qfPreviewPane .previewContainer'
    styles:
      - 'background: linear-gradient(135deg, rgba(255, 255, 255, 0.08), rgba(11, 12, 16, 0.28)) !important;'
      - 'border: 1px solid rgba(255, 255, 255, 0.18) !important;'
      - 'border-radius: 14px !important;'
      - 'transition: background 0.083s ease, border-color 0.083s ease !important;'
  - target: '#qfPreviewPane .card:hover, #qfPreviewPane .app-card:hover, #qfPreviewPane .top-app-item:hover'
    styles:
      - 'background: linear-gradient(135deg, rgba(255, 255, 255, 0.14), rgba(14, 16, 22, 0.44)) !important;'
      - 'border-color: rgba(255, 255, 255, 0.32) !important;'
  - target: '#root .dismissButton'
    styles:
      - 'background: transparent !important;'
      - 'border: none !important;'
      - 'border-radius: 50% !important;'
      - 'box-shadow: none !important;'
      - 'transition: background-color 0.083s ease, transform 0.083s ease !important;'
  - target: '#root .dismissButton:hover'
    styles:
      - 'background: rgba(255, 255, 255, 0.16) !important;'
  - target: '#root .dismissButton:active'
    styles:
      - 'background: rgba(255, 255, 255, 0.26) !important;'
      - 'transform: scale(0.92) !important;'
```
</details>