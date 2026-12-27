# FlyoutStartMenu theme for Windows 11 Start Menu Styler

**Author**: [TheGamer1445891](https://github.com/TheGamer1445891)

This theme is part of **Reimagined 11 Themes**. It redesigns the Start menu & New Search into a flyout-style Start menu along with an (Optionally) Restyled Lock Screen.

This theme includes some UI tweaks, and they are:
* 3D-like WinUI 3 borders and background transitions on elements that usually lack them, inspired by the [Fluid theme](https://github.com/ramensoftware/windows-11-start-menu-styling-guide/tree/main/Themes/Fluid).
* Animations on context menu items & tooltips.
* Search restyled to match [Fluent 2 UI Design Guidelines](https://www.figma.com/design/u2XrqhNyfN1xvOgnhuIcuC/Windows-UI-kit--Community-?node-id=72491-280391&p=f&t=d2STytHwsq3CWnMD-0).
* Pinned List Show More/Less functionality is turned into a Show/Hide pinned list function.
* Pinned List items are resized to match taskbar icon size for a much more compact look (folder items included).
* All Apps becomes the only one scrollable via SideBySide layout.
* All Copilot UI elements are restyled to match Fluent 2 UI Design Guidelines.
* Lock Screen Restyled to look like it has a status bar & a big clock.


## Previews

Windows 11 Start Menu with SideBySide layout:

<a href="WithSideBySide.png">
  <img src="WithSideBySide.png" alt="With SideBySide Layout (Default for theme)" width="50%">
</a>


Windows 11 Start Menu without SideBySide layout (Windows Default layout):

<a href="WithoutSideBySide.png">
  <img src="WithoutSideBySide.png" alt="With SideBySide Layout (Windows 11 Native Default)" width="50%">
</a>


Windows 11 New Search Native-fied:

<a href="NewSearch.png">
  <img src="NewSearch.png" alt="New Search Native-fied" width="50%">
</a>


Optional Restyled Lockscreen:

<a href="Optional-Lockscreen.png">
  <img src="Optional-Lockscreen.png" alt="Optional Restyled Lock Screen" width="50%">
</a>

## Notes

> [!IMPORTANT]
> This theme's Windows 11 Start Menu is designed for the [new Windows 11 Start menu](https://microsoft.design/articles/start-fresh-redesigning-windows-start-menu/) that is available on version 24H2 and later.

> [!NOTE]
> If you want to change the New Search Menu's position & size, or youre using [Compact Start Menu](https://windhawk.net/mods/compact-start-menu) mod, look at the **Additional steps** below, and if you want to get the Restyled Lock Screen, look at the **Optional configuration** below.


## Additional steps

The **Start Menu Size** mod is required to change the width and height of the search menu. Use these settings:

<details>
<summary>Start Menu Size (click to expand)</summary>

  ```yaml
  width: 448
  height: 648
  searchWidth: 472
  searchHeight: 0
  # DO NOT USE NEW SEARCH WIDTH & HEIGHT BECAUSE
  # THE THEME HAS ALREADY HANDLED IT IN ITS STYLES
  newSearchWidth: 0
  newSearchHeight: 0
  ```
</details>

Style Constants to change the position/size of the new search:

<details>
<summary>Start Menu Size (click to expand)</summary>

  ```yaml
  - //// Config
  - NewSearchHorizontalPlacement=Left
  - NewSearchVerticalPlacement=Bottom
  - NewSearchPositionMargin=0,0,0,0
  - // ^^^ usually to add spacing for top taskbars
  - NewSearchWidth=471
  - // ^^^ Set a number to use a fixed size, set "Auto" to get a cursed sometimes thin search
  ```
</details>

Style Constant to add [Compact Start Menu](https://windhawk.net/mods/compact-start-menu) mod support:

<details>
<summary>Compact Start Menu Support Option Style Constant (click to expand)</summary>

  ```yaml
  - //// Config
  - IsAllAppsCompacted=0
  - // ^^^ all apps fix for "Compact Start Menu" mod
  ```
</details>


## Optional configuration

To enable Restyled Lockscreen, look inside for a tutorial:

<details>
<summary>How to enable Restyled Lockscreen (click to expand)</summary>

  <a href="TutorialToEnableRestyledLockScreen.gif">
    <img src="TutorialToEnableRestyledLockScreen.gif" alt="Tutorial to enable Restyled Lock Screen" width="96%">
  </a>
</details>


A style to make Start Menu appear from the left/right:

<details>
<summary>Start Left Appearing Animation - Bottom Taskbar (click to expand)</summary>

  ```yaml
  - target: StartMenu.StartBlendedFlexFrame
    styles:
      - RenderTransform:=<RotateTransform Angle="90"/>
      - RenderTransformOrigin=0,1
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot
    styles:
      - RenderTransform:=<RotateTransform Angle="-90"/>
      - RenderTransformOrigin=0,1
  ```
</details>
<details>
<summary>Start Right Appearing Animation - Bottom Taskbar (click to expand)</summary>

  ```yaml
  - target: StartMenu.StartBlendedFlexFrame
    styles:
      - RenderTransform:=<RotateTransform Angle="-90"/>
      - RenderTransformOrigin=0,1
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot
    styles:
      - RenderTransform:=<RotateTransform Angle="90"/>
      - RenderTransformOrigin=0,1
  ```
</details>
<details>
<summary>Start Left Appearing Animation - Top Taskbar (click to expand)</summary>

  ```yaml
  - target: StartMenu.StartBlendedFlexFrame
    styles:
      - RenderTransform:=<RotateTransform Angle="-90"/>
      - RenderTransformOrigin=0,0
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot
    styles:
      - RenderTransform:=<RotateTransform Angle="90"/>
      - RenderTransformOrigin=0,0
  ```
</details>
<details>
<summary>Start Right Appearing Animation - Top Taskbar (click to expand)</summary>

  ```yaml
  - target: StartMenu.StartBlendedFlexFrame
    styles:
      - RenderTransform:=<RotateTransform Angle="90"/>
      - RenderTransformOrigin=0,0
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot
    styles:
      - RenderTransform:=<RotateTransform Angle="-90"/>
      - RenderTransformOrigin=0,0
  ```
</details>

## Theme selection

The theme is integrated into the mod and can be selected directly from the mod's
settings:

* Open the Windows 11 Start Menu Styler mod in Windhawk.
* Go to the "Settings" tab.
* Select the theme and save the settings.
* Optionally use "Windows Default" layout for a scrollable full height variant.

## Unsupported configurations/settings

* Category View layout in Win 11 Start Menu (FlyoutStartMenu).
* *"Show accent color on Start and taskbar"* enabled.
* High Contrast mode.

## Manual installation

The theme styles can also be imported manually. To do that, follow these steps:

* Open the Windows 11 Start Menu Styler mod in Windhawk.
* Go to the "Settings" tab and select "Textual mode".
* Copy the content below to the text box and click "Save settings".

<details>
<summary>Content to import (click to expand)</summary>

```yaml
theme: ''
disableNewStartMenuLayout: newLayoutSideBySide
styleConstants:
  - // Backgrounds
  - NativeAcrylic1=<WindhawkBlur BlurAmount="20" BackgroundSource="HostBackdrop" TintColor="{ThemeResource SystemChromeAutoColor}"   TintOpacity="0.5"   TintLuminosityOpacity="0.93"/>
  - NativeAcrylic2=<AcrylicBrush x:Key="AcrylicBackgroundFillColorBaseBrush"   TintColor="{ThemeResource SystemChromeAutoColor}"   TintOpacity="{ThemeResource NativeAcrylicOpacity}"   TintLuminosityOpacity="0.93"   FallbackColor="{ThemeResource SystemChromeMediumColor}"/>
  - NativeAcrylic3=<AcrylicBrush x:Key="AcrylicBackgroundFillColorBaseBrush"   TintColor="{ThemeResource SystemChromeAutoColor}"   TintOpacity="0"   TintLuminosityOpacity="0.93"   FallbackColor="{ThemeResource SystemChromeMediumColor}"/>
  - TaskbarBorderStroke=<AcrylicBrush x:Key="AcrylicBackgroundFillColorBaseBrush"   TintColor="#434343"   TintOpacity="0"   TintLuminosityOpacity="0.5"   FallbackColor="#AA434343"/>
  - TaskbarBorderStrokeAlt=<WindhawkBlur BlurAmount="20" TintColor="#FFFFFF"  TintOpacity="0.15"   TintLuminosityOpacity="0.5" />
  - FloatBorder=<SolidColorBrush Color="{ThemeResource SurfaceStrokeColorDefault}" />
  - FloatBorderAlt=<SolidColorBrush Color="{ThemeResource SystemBaseHighColor}" Opacity="0.15" />
  - FlyoutBorderStroke=<AcrylicBrush x:Key="AcrylicBackgroundFillColorBaseBrush"   TintColor="{ThemeResource FlyoutBorderStroke}"   TintOpacity="{ThemeResource FlyoutBorderStrokeOpacity}"   TintLuminosityOpacity="0.5"   FallbackColor="{ThemeResource FlyoutBorderStrokeFallback}"/>
  - FlyoutBorderStrokeAlt=<WindhawkBlur BlurAmount="20" TintColor="{ThemeResource FlyoutBorderStroke}" TintOpacity="0.5" TintLuminosityOpacity="0.5"/>
  - FlyoutBackground=<AcrylicBrush TintColor="{ThemeResource MFPBackground}" TintOpacity="0" TintLuminosityOpacity="0.87" FallbackColor="{ThemeResource MFPFallbackBackground}" />
  - FlyoutBackgroundAlt=<WindhawkBlur BlurAmount="20" TintColor="{ThemeResource MFPBackground}" TintOpacity="0" TintLuminosityOpacity="0.87" />
  - // Buttons
  - ButtonBorder=<LinearGradientBrush x:Key="ShellTaskbarItemGradientStrokeColorSecondaryBrush" MappingMode="{ThemeResource GradientMappingMode}" StartPoint="0,0" EndPoint="0,3"><LinearGradientBrush.GradientStops><GradientStop Offset="0.33" Color="{ThemeResource ControlFillColorDefault}" /><GradientStop Offset="1" Color="{ThemeResource ControlFillColorTertiary}" /></LinearGradientBrush.GradientStops></LinearGradientBrush>
  - ButtonBorderAlt=<LinearGradientBrush x:Key="ControlElevationBorderBrush" MappingMode="{ThemeResource GradientMappingMode}" StartPoint="0,0" EndPoint="0,3"><GradientStop Offset="{ThemeResource ButtonBorderStopOffset1}" Color="{ThemeResource ControlStrokeColorSecondary}" /><GradientStop Offset="{ThemeResource ButtonBorderStopOffset2}" Color="{ThemeResource ControlStrokeColorDefault}" /></LinearGradientBrush>
  - NormalBtn=<SolidColorBrush Color="{ThemeResource ControlFillColorDefault}" />
  - PointerOverBtn=<SolidColorBrush Color="{ThemeResource ControlFillColorSecondary}" />
  - PressedBtn=<SolidColorBrush Color="{ThemeResource ControlFillColorTertiary}" />
  - NormalBtnAlt=<SolidColorBrush Color="{ThemeResource ControlFillColorDefault}" Opacity="0.75" />
  - PointerOverBtnAlt=<SolidColorBrush Color="{ThemeResource ControlFillColorSecondary}" Opacity="0.75" />
  - PressedBtnAlt=<SolidColorBrush Color="{ThemeResource ControlFillColorTertiary}" Opacity="0.75" />
  - Chrome=<SolidColorBrush Color="{ThemeResource Chrome}" />
  - AccentColor1=<SolidColorBrush Color="{ThemeResource AccentColor1}" />
  - AccentColor2=<SolidColorBrush Color="{ThemeResource AccentColor2}" />
  - AccentColor3=<SolidColorBrush Color="{ThemeResource AccentColor3}" />
  - //// Config
  - IsAllAppsCompacted=0
  - // ^^^ all apps fix for "Compact Start Menu" mod
  - NewSearchHorizontalPlacement=Left
  - NewSearchVerticalPlacement=Bottom
  - NewSearchPositionMargin=0,0,0,0
  - // ^^^ usually to add spacing for top taskbars
  - NewSearchWidth=471
  - // ^^^ Set a number to use a fixed size, set "Auto" to get a cursed sometimes thin search
controlStyles:
  - target: // ------------------------------ Windows 11 Start Menu ------------------------------
    styles:
      - //
  - target: StartMenu.StartBlendedFlexFrame
    styles:
      - IsTaskbarCenteredProperty=0
      - 'IsTooNarrowForCompanion={{StartMaxHeightValue < 580 ? 1 : 0}}'
  - target: //StartMenu.StartBlendedFlexFrame
    styles:
      - RenderTransform:=<RotateTransform Angle="90"/>
      - RenderTransformOrigin=0,1
  - target: //StartMenu.StartBlendedFlexFrame > Grid#FrameRoot
    styles:
      - RenderTransform:=<RotateTransform Angle="-90"/>
      - RenderTransformOrigin=0,1
      - // Left Appearing Animation (Bottom Taskbar)
  - target: //StartMenu.StartBlendedFlexFrame
    styles:
      - RenderTransform:=<RotateTransform Angle="-90"/>
      - RenderTransformOrigin=0,0
  - target: //StartMenu.StartBlendedFlexFrame > Grid#FrameRoot
    styles:
      - RenderTransform:=<RotateTransform Angle="90"/>
      - RenderTransformOrigin=0,0
      - // Left Appearing Animation (Top Taskbar)
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot
    styles:
      - Height=Auto
      - MinHeight=0
      - 'MaxHeight={{{{IsSideBySideLayoutEnabled == `` ? `12` : `0`}} + 30 + 48 + {{PinnedListHeight == `` ? `0` : `(48 + {{PinnedListIsHide == `` ? `0` : PinnedListHeight}})`}} * ((PinnedListVisibility - 1) * -1) + {{WidgetsContainerHeight == `` ? `0` : 12 + WidgetsContainerHeight}} + {{RecommendedSectionVisibility == `` ? `0` : `((12 + RecommendedSectionHeight - (12 * PinnedListVisibility * AllAppsVisibility)) * ((RecommendedSectionVisibility - 1) * -1))`}} + {{AllAppsHeightInSideBySide == `` ? `((12 + AllAppsListHeight - (12 * PinnedListVisibility)) * ((AllAppsVisibility - 1) * -1))` : `((12 + AllAppsHeightInSideBySide - (12 * PinnedListVisibility)) * ((AllAppsVisibility - 1) * -1))`}} + 12 + 48 + {{IsNothingShowed == `` ? `0` : EmptyStartContainerHeight * ((IsNothingShowed - 1) * -1)}}}}'
      - MaxHeight=>StartMaxHeightValue
      - ActualHeight=>StartHeight
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Border#DropShadowDismissTarget
    styles:
      - 'Margin={{IsSideBySideLayoutEnabled == `` ? `0` : `0,0,0,4`}}'
      - Visibility=0
      - Height=Auto
      - VerticalAlignment=3
      - Canvas.ZIndex=0
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Border#StartDropShadow
    styles:
      - 'Margin={{IsSideBySideLayoutEnabled == `` ? `0` : `0,0,0,4`}}'
      - Visibility=1
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > Grid > ScrollViewer#ScrollViewer > ScrollContentPresenter#ScrollContentPresenter > Grid > ContentPresenter#ZoomedInPresenter > GridView#AllAppsGrid > Border > ScrollViewer#ScrollViewer
    styles:
      - 'ScrollViewer.VerticalScrollMode={{StartHeight == StartMaxHeightValue ? `{{AllAppsVisibility == 1 ? 0 : skip()}}` : skip()}}'
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > Grid > ScrollViewer#ScrollViewer > ScrollContentPresenter#ScrollContentPresenter > Grid > ContentPresenter#ZoomedInPresenter > GridView#AllAppsGrid > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > Grid > Windows.UI.Xaml.Controls.Primitives.ScrollBar#VerticalScrollBar
    styles:
      - Visibility=1
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu
    styles:
      - ActualWidth=>StartMenuWidth
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent
    styles:
      - RowDefinitions:=<RowDefinitionCollection><RowDefinition Height="Auto"/><RowDefinition Height="Auto"/><RowDefinition Height="*"/><RowDefinition Height="Auto"/></RowDefinitionCollection>
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Border#AcrylicBorder
    styles:
      - Visibility=1
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid[1]
    styles:
      - 'Margin={{IsSideBySideLayoutEnabled == `` ? `0` : `0,0,0,-48`}}'
      - 'Padding={{IsSideBySideLayoutEnabled == `` ? `8` : `8,8,8,56`}}'
      - Height=Auto
      - Width=Auto
      - VerticalAlignment=1
      - HorizontalAlignment=3
      - Grid.Row=0
      - Grid.RowSpan=1
      - Background:=$NativeAcrylic2
      - BorderBrush:=$TaskbarBorderStroke
      - 'BorderThickness={{IsSideBySideLayoutEnabled == `` ? `1` : `1,1,1,1`}}'
      - 'CornerRadius={{IsSideBySideLayoutEnabled == `` ? `8` : `8,8,8,8`}}'
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Frame#StartFrame
    styles:
      - 'Margin={{IsSideBySideLayoutEnabled == `` ? `0` : `0,0,0,-12`}}'
      - Height=Auto
      - Width=Auto
      - VerticalAlignment=3
      - HorizontalAlignment=3
      - Grid.Row=2
      - Grid.RowSpan=1
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Border#AcrylicOverlay
    styles:
      - Visibility={{IsNothingShowed}}
      - Margin=0,11,0,11
      - Padding=0
      - Height={{EmptyStartContainerHeight - 14 - EmptyStartOpenSettingsButtonHeight}}
      - Width=Auto
      - VerticalAlignment=0
      - HorizontalAlignment=3
      - Grid.Row=2
      - Grid.RowSpan=1
      - BorderThickness=0,0,0,1
      - CornerRadius=8,8,0,0
      - Canvas.ZIndex=99
      - 'Opacity={{WidgetsEditorVisibility == `` ? skip() : WidgetsEditorVisibility}}'
      - IsHitTestVisible=False
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid#NavPanePlaceholder
    styles:
      - ColumnDefinitions:=<ColumnDefinitionCollection><ColumnDefinition Width="*"/><ColumnDefinition Width="Auto"/><ColumnDefinition Width="Auto"/></ColumnDefinitionCollection>
      - 'Margin={{IsSideBySideLayoutEnabled == `` ? `0` : `1,0,1,1`}}'
      - 'Padding={{IsSideBySideLayoutEnabled == `` ? `8` : `7,7,7,7`}}'
      - Height=Auto
      - Width=Auto
      - VerticalAlignment=1
      - HorizontalAlignment=3
      - 'Grid.Row={{IsSideBySideLayoutEnabled == `` ? `3` : `1`}}'
      - Grid.RowSpan=1
      - 'Background:={{IsSideBySideLayoutEnabled == `` ? `$NativeAcrylic2` : `<SolidColorBrush Color="{ThemeResource SystemChromeAutoOverlayColor}" />`}}'
      - 'BorderBrush:={{IsSideBySideLayoutEnabled == `` ? `$TaskbarBorderStroke` : `#19000000`}}'
      - 'BorderThickness={{IsSideBySideLayoutEnabled == `` ? `1` : `0,1,0,0`}}'
      - 'CornerRadius={{IsSideBySideLayoutEnabled == `` ? `8` : `0,0,8,8`}}'
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid#NavPanePlaceholder > StartDocked.NavigationPaneView#UserControl
    styles:
      - Height=Auto
      - Width=Auto
      - VerticalAlignment=1
      - HorizontalAlignment=3
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid#NavPanePlaceholder > StartDocked.NavigationPaneView#UserControl > Grid#RootPanel
    styles:
      - Height=Auto
      - Width=Auto
      - VerticalAlignment=1
      - HorizontalAlignment=3
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid#NavPanePlaceholder > StartDocked.NavigationPaneView#UserControl > Grid#RootPanel > StartDocked.PowerOptionsView#PowerButton
    styles:
      - Visibility=0
      - Margin=0
      - Padding=0
      - Height=Auto
      - Width=Auto
      - VerticalAlignment=1
      - HorizontalAlignment=1
      - Grid.Row=2
      - Grid.RowSpan=1
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid#NavPanePlaceholder > StartDocked.NavigationPaneView#UserControl > Grid#RootPanel > StartDocked.PowerOptionsView#PowerButton > StartDocked.NavigationPaneButton#PowerButton
    styles:
      - Margin=0
      - Padding=0
      - Height=32
      - Width=32
      - VerticalAlignment=1
      - HorizontalAlignment=1
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid#NavPanePlaceholder > StartDocked.NavigationPaneView#UserControl > Grid#RootPanel > StartDocked.PowerOptionsView#PowerButton > StartDocked.NavigationPaneButton#PowerButton > Grid@CommonStates > Border#BackgroundBorder
    styles:
      - Background:=$NormalBtn
      - Background@PointerOver:=$PointerOverBtn
      - Background@Pressed:=$PressedBtn
      - Background@Disabled:=transparent
      - BorderBrush:=$ButtonBorderAlt
      - BorderBrush@Disabled:=transparent
      - BorderThickness=1
      - BackgroundSizing=0
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid#NavPanePlaceholder > StartDocked.NavigationPaneView#UserControl > Grid#RootPanel > StartDocked.AppListView#NavigationPanePlacesListView
    styles:
      - Margin=0,0,0,0
      - Padding=-8,0,0,0
      - Height=Auto
      - Width=Auto
      - VerticalAlignment=1
      - HorizontalAlignment=0
      - Grid.Column=0
      - Grid.ColumnSpan=1
      - Grid.Row=0
      - Grid.RowSpan=1
      - FlowDirection=1
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid#NavPanePlaceholder > StartDocked.NavigationPaneView#UserControl > Grid#RootPanel > StartDocked.AppListView#NavigationPanePlacesListView > * > ListViewItem
    styles:
      - Margin=8,0,0,0
      - Padding=0
      - Height=32
      - Width=32
      - VerticalAlignment=1
      - HorizontalAlignment=1
      - FlowDirection=0
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid#NavPanePlaceholder > StartDocked.NavigationPaneView#UserControl > Grid#RootPanel > StartDocked.AppListView#NavigationPanePlacesListView > * > Grid@CommonStates > Border#BackgroundBorder
    styles:
      - Background:=transparent
      - Background@Normal:=$NormalBtn
      - Background@PointerOver:=$PointerOverBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush:=transparent
      - BorderBrush@Normal:=$ButtonBorderAlt
      - BorderBrush@PointerOver:=$ButtonBorderAlt
      - BorderBrush@Pressed:=$ButtonBorderAlt
      - BorderThickness=1
      - BackgroundSizing=0
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid#NavPanePlaceholder > StartDocked.NavigationPaneView#UserControl > Grid#RootPanel > StackPanel[Tag=WH_SMB_Container]
    styles:
      - Margin=0
      - Padding=0
      - Width=Auto
      - Height=Auto
      - HorizontalAlignment=0
      - VerticalAlignment=1
      - Grid.Column=0
      - Grid.ColumnSpan=1
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid#NavPanePlaceholder > StartDocked.NavigationPaneView#UserControl > Grid#RootPanel > StackPanel[Tag=WH_SMB_Container] > Button
    styles:
      - Margin=0,0,8,0
      - Padding=0
      - Width=32
      - Height=32
      - HorizontalAlignment=1
      - VerticalAlignment=1
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid#NavPanePlaceholder > StartDocked.NavigationPaneView#UserControl > Grid#RootPanel > StackPanel[Tag=WH_SMB_Container] > Button > ContentPresenter@CommonStates
    styles:
      - Background:=$NormalBtn
      - Background@PointerOver:=$PointerOverBtn
      - Background@Pressed:=$PressedBtn
      - Background@Disabled:=transparent
      - BorderBrush:=$ButtonBorderAlt
      - BorderBrush@Disabled:=transparent
      - BorderThickness=1
      - BackgroundSizing=0
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid#NavPanePlaceholder > StartDocked.NavigationPaneView#UserControl > Grid#RootPanel > StartDocked.UserTileView#UserTile
    styles:
      - Margin=-8
      - Padding=0
      - Height=Auto
      - Width=Auto
      - VerticalAlignment=3
      - HorizontalAlignment=3
      - Grid.ColumnSpan=4
      - Grid.Row=0
      - Grid.RowSpan=1
      - Opacity=0
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid#NavPanePlaceholder > StartDocked.NavigationPaneView#UserControl > Grid#RootPanel > StartDocked.UserTileView#UserTile > StartDocked.NavigationPaneButton#UserTileButton
    styles:
      - Margin=0
      - Padding=3,0,4,0
      - Height=Auto
      - Width=Auto
      - VerticalAlignment=3
      - HorizontalAlignment=3
      - ToolTipService.ToolTip=
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid#NavPanePlaceholder > StartDocked.NavigationPaneView#UserControl > Grid#RootPanel > StartDocked.UserTileView#UserTile > StartDocked.NavigationPaneButton#UserTileButton > Grid@CommonStates > Border#BackgroundBorder
    styles:
      - Background:=<SolidColorBrush Color="{ThemeResource SystemChromeAutoOverlayColor}" />
      - Background@PointerOver:=$NormalBtn
      - Background@Pressed:=$PressedBtn
      - Background@Disabled:=transparent
      - BorderBrush:=$ButtonBorderAlt
      - BorderBrush@Normal:=#19000000
      - BorderBrush@Disabled:=transparent
      - BorderThickness=1
      - BackgroundSizing=0
      - Visibility=0
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid#NavPanePlaceholder > StartDocked.NavigationPaneView#UserControl > Grid#RootPanel > StartDocked.UserTileView#UserTile > StartDocked.NavigationPaneButton#UserTileButton > Grid > ContentPresenter#ContentPresenter > Grid > TextBlock#UserTileNameText
    styles:
      - Margin=0
      - Padding=0
      - Height=Auto
      - Width=Auto
      - VerticalAlignment=1
      - HorizontalAlignment=1
      - FontSize=14
      - Margin=0,-1,0,1
      - Visibility=0
      - Grid.Column=1
      - Grid.ColumnSpan=1
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid#NavPanePlaceholder > StartDocked.NavigationPaneView#UserControl > Grid#RootPanel > StartDocked.UserTileView#UserTile > StartDocked.NavigationPaneButton#UserTileButton > Grid > ContentPresenter#ContentPresenter > Grid > Grid#UserTileIcon
    styles:
      - Margin=0,0,4,0
      - Padding=0
      - Height=24
      - Width=24
      - VerticalAlignment=1
      - HorizontalAlignment=1
      - Visibility=0
      - Grid.Column=0
      - Grid.ColumnSpan=1
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid#NavPanePlaceholder > StartDocked.NavigationPaneView#UserControl > Grid#RootPanel > StartDocked.UserTileView#UserTile > StartDocked.NavigationPaneButton#UserTileButton > Grid > ContentPresenter#ContentPresenter > Grid > Grid#UserTileIcon > Windows.UI.Xaml.Shapes.Ellipse
    styles:
      - Margin=0
      - Padding=0
      - Height=Auto
      - Width=Auto
      - VerticalAlignment=3
      - HorizontalAlignment=3
      - Stroke:=transparent
      - StrokeThickness=0
      - Visibility=0
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid > StartMenu.SearchBoxToggleButton#SearchBoxToggleButton
    styles:
      - Margin=0,0,0,0
      - Visibility=0
      - Width=Auto
      - Height=32
      - VerticalAlignment=1
      - HorizontalAlignment=3
      - Grid.Column=0
      - Grid.ColumnSpan=1
      - IsChecked=0
      - ActualWidth=>StartSearchBoxWidth
      - Visibility=>StartSearchBoxVisibility
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid > StartMenu.SearchBoxToggleButton#SearchBoxToggleButton > Grid
    styles:
      - ColumnDefinitions:=<ColumnDefinitionCollection><ColumnDefinition Width="Auto"/><ColumnDefinition Width="*"/></ColumnDefinitionCollection>
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid > StartMenu.SearchBoxToggleButton#SearchBoxToggleButton > Grid@CommonStates > Border#BorderElement
    styles:
      - Width=Auto
      - HorizontalAlignment=3
      - Background:=$NormalBtn
      - Background@PointerOver:=$PointerOverBtn
      - Background@Pressed:=$Chrome
      - BorderBrush:=$ButtonBorderAlt
      - BorderBrush@Disabled:=transparent
      - BorderThickness=1
      - CornerRadius=4
      - BackgroundSizing=0
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - Grid.Column=1
      - Grid.ColumnSpan=4
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid > StartMenu.SearchBoxToggleButton#SearchBoxToggleButton > Grid > Grid
    styles:
      - Visibility=1
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid > StartMenu.SearchBoxToggleButton#SearchBoxToggleButton > Grid > Grid#UnderlineContainer
    styles:
      - Visibility=0
      - CornerRadius=0
      - Margin=0
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid > StartMenu.SearchBoxToggleButton#SearchBoxToggleButton > Grid > Grid#UnderlineContainer > Border#BorderUnderline
    styles:
      - Visibility=0
      - CornerRadius=4
      - BorderBrush:=$AccentColor1
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid > StartMenu.SearchBoxToggleButton#SearchBoxToggleButton > Grid > Grid > Image#PlaceholderIcon
    styles:
      - Visibility=1
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid > StartMenu.SearchBoxToggleButton#SearchBoxToggleButton > Grid > FontIcon#SearchGlyph
    styles:
      - Visibility=0
      - Margin=12,0,0,0
      - Glyph=
      - FontSize=14
      - HorizontalAlignment=0
      - Grid.Column=0
      - Grid.ColumnSpan=2
      - ActualWidth=>SearchIconWidth
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid > StartMenu.SearchBoxToggleButton#SearchBoxToggleButton > Grid > Image#SearchIconOff
    styles:
      - Visibility=1
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid > StartMenu.SearchBoxToggleButton#SearchBoxToggleButton > Grid > Image#SearchIconOn
    styles:
      - Visibility=1
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid > StartMenu.SearchBoxToggleButton#SearchBoxToggleButton > Grid > ContentPresenter#ContentPresenter
    styles:
      - Margin={{SearchIconWidth + 12 + 10}},0,0,0
      - Padding=0
      - Width=Auto
      - HorizontalAlignment=0
      - Grid.Column=0
      - Grid.ColumnSpan=2
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid > StartMenu.SearchBoxToggleButton#SearchBoxToggleButton > Grid@CommonStates > ContentPresenter#ContentPresenter > TextBlock#PlaceholderText
    styles:
      - Margin=0
      - HorizontalAlignment=0
      - Text=Search
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid > StartMenu.SearchBoxToggleButton#SearchBoxToggleButton > Grid@CommonStates > Rectangle#TextCaret
    styles:
      - Visibility=1
      - Visibility@Pressed=0
      - Margin={{SearchIconWidth + 12 + 10}},0,0,0
      - HorizontalAlignment=0
      - Grid.Column=0
      - Grid.ColumnSpan=2
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid > Windows.UI.Xaml.Controls.Primitives.ToggleButton#ShowHideCompanion
    styles:
      - Visibility=>ShowCompanionVisibility
      - Grid.Column=1
      - Grid.ColumnSpan=1
      - Height=Auto
      - Width=Auto
      - HorizontalAlignment=0
      - VerticalAlignment=3
      - Margin=8,0,0,0
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu > Grid#MainContent > Grid > Windows.UI.Xaml.Controls.Primitives.ToggleButton#ShowHideCompanion > Border@CommonStates > ContentPresenter
    styles:
      - Height=32
      - Width=32
      - Margin=0
      - Padding=0
      - Background:=$NormalBtn
      - Background@PointerOver:=$PointerOverBtn
      - Background@Pressed:=$PressedBtn
      - Background@Disabled:=transparent
      - BorderBrush:=$ButtonBorderAlt
      - Background@Checked:=$AccentColor1
      - Background@CheckedPointerOver:=$AccentColor3
      - Background@CheckedPressed:=$AccentColor2
      - Background@CheckedDisabled:=transparent
      - BorderBrush@Checked:=$AccentColor1
      - BorderBrush@CheckedPointerOver:=$AccentColor3
      - BorderBrush@CheckedPressed:=$AccentColor2
      - BorderThickness=1
      - BackgroundSizing=0
      - Foreground@Checked:=<SolidColorBrush Color="{ThemeResource SystemAltHighColor}" />
      - Foreground@CheckedPointerOver:=<SolidColorBrush Color="{ThemeResource SystemAltHighColor}" />
      - Foreground@CheckedPressed:=<SolidColorBrush Color="{ThemeResource SystemAltHighColor}" />
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#RightCompanionContainerGrid > StartMenu.StartMenuCompanion#RightCompanion > Grid#CompanionRoot > Border#AcrylicBorder
    styles:
      - Background:=$NativeAcrylic2
      - BorderBrush:=$TaskbarBorderStroke
      - BorderThickness=1
      - CornerRadius=8
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#RightCompanionContainerGrid > StartMenu.StartMenuCompanion#RightCompanion > Grid#CompanionRoot > Grid#MainContent
    styles:
      - RowDefinitions:=<RowDefinitionCollection><RowDefinition Height="Auto"/><RowDefinition Height="*"/><RowDefinition Height="Auto"/></RowDefinitionCollection>
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#RightCompanionContainerGrid > StartMenu.StartMenuCompanion#RightCompanion > Grid#CompanionRoot > Grid#MainContent > Grid#ActionsBar
    styles:
      - Margin=0
      - Padding=8
      - Height=Auto
      - Width=Auto
      - VerticalAlignment=1
      - HorizontalAlignment=3
      - Grid.Row=0
      - Grid.RowSpan=1
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#RightCompanionContainerGrid > StartMenu.StartMenuCompanion#RightCompanion > Grid#CompanionRoot > Grid#MainContent > Grid#ActionsBar > Button
    styles:
      - Margin=8,0,0,0
      - Padding=0
      - Height=32
      - Width=32
      - VerticalAlignment=1
      - HorizontalAlignment=1
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#RightCompanionContainerGrid > StartMenu.StartMenuCompanion#RightCompanion > Grid#CompanionRoot > Grid#MainContent > Grid#ActionsBar > Button > Grid@CommonStates > Border#BackgroundBorder
    styles:
      - Background:=transparent
      - Background@Normal:=$NormalBtn
      - Background@PointerOver:=$PointerOverBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush:=$ButtonBorderAlt
      - BorderBrush@Disabled:=transparent
      - BorderThickness=1
      - BackgroundSizing=0
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#RightCompanionContainerGrid > StartMenu.StartMenuCompanion#RightCompanion > Grid#CompanionRoot > Grid#MainContent > Grid#ActionsBar > Button#PrimaryActionBarButton
    styles:
      - HorizontalAlignment=2
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#RightCompanionContainerGrid > StartMenu.StartMenuCompanion#RightCompanion > Grid#CompanionRoot > Grid#MainContent > ContentPresenter#PrimaryCardContainer
    styles:
      - Margin=0
      - Padding=0,24,0,0
      - Height=Auto
      - Width=Auto
      - VerticalAlignment=3
      - HorizontalAlignment=3
      - Grid.Row=1
      - Grid.RowSpan=1
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#RightCompanionContainerGrid > StartMenu.StartMenuCompanion#RightCompanion > Grid#CompanionRoot > Grid#MainContent > Border#AcrylicOverlay
    styles:
      - BorderThickness=0,1,0,0
      - CornerRadius=0
      - Grid.Row=1
      - Grid.RowSpan=1
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#RightCompanionContainerGrid > StartMenu.StartMenuCompanion#RightCompanion
    styles:
      - 'Margin={{IsSideBySideLayoutEnabled == `` ? `12,0,0,2` : `12,0,0,4`}}'
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#RightCompanionContainerGrid > Border#RightCompanionDropShadow
    styles:
      - Visibility=1
      - 'Margin={{IsSideBySideLayoutEnabled == `` ? `12,0,0,2` : `12,0,0,4`}}'
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#RightCompanionContainerGrid > Border#RightCompanionDropShadowDismissTarget
    styles:
      - 'Margin={{IsSideBySideLayoutEnabled == `` ? `12,-12,-12,-10` : `12,-12,-12,-8`}}'
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot
    styles:
      - Margin=-12,-12,-12,-12
      - Padding=12,12,12,12
      - Height=Auto
      - Width=Auto
      - VerticalAlignment=3
      - HorizontalAlignment=3
      - ColumnDefinitions:=<ColumnDefinitionCollection><ColumnDefinition Width="Auto"/><ColumnDefinition Width="Auto"/><ColumnDefinition Width="Auto"/></ColumnDefinitionCollection>
      - RowDefinitions:=<RowDefinitionCollection><RowDefinition Height="*"/></RowDefinitionCollection>
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#RightCompanionContainerGrid
    styles:
      - Visibility=>CompanionVisibility
      - Margin=0,0,0,0
      - Width=Auto
      - HorizontalAlignment=3
      - MinWidth=324
      - Height=Auto
      - VerticalAlignment=3
      - Grid.Column=2
      - Grid.ColumnSpan=1
      - Grid.Row=0
      - Grid.RowSpan=1
  - target: StartMenu.StartBlendedFlexFrame > Grid#FrameRoot > Grid#AnimationRoot > Grid#MainMenu
    styles:
      - Margin=0
      - Padding=0
      - Height=Auto
      - VerticalAlignment=3
      - Grid.Column=1
      - Grid.ColumnSpan=1
      - Grid.Row=0
      - Grid.RowSpan=1
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > Grid > ScrollViewer#ScrollViewer > ScrollContentPresenter#ScrollContentPresenter > Grid > ContentPresenter#ZoomedInPresenter > GridView#AllAppsGrid > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ContentControl > ContentPresenter > Grid#TopLevelHeader
    styles:
      - ColumnDefinitions:=<ColumnDefinitionCollection><ColumnDefinition Width="*"/><ColumnDefinition Width="Auto"/><ColumnDefinition Width="Auto"/></ColumnDefinitionCollection>
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Grid#PinnedListHeaderGrid
    styles:
      - Margin=0,12,0,0
      - Padding=8
      - Height=48
      - Background:=$NativeAcrylic2
      - BorderBrush:=$TaskbarBorderStroke
      - 'BorderThickness=1,1,1,{{PinnedListIsHide == `` ? `1` : `0`}}'
      - 'CornerRadius=8,8,{{PinnedListIsHide == `` ? `8` : `0`}},{{PinnedListIsHide == `` ? `8` : `0`}}'
      - Width=Auto
      - HorizontalAlignment=3
      - Grid.Column=0
      - Grid.ColumnSpan=2
      - Visibility=>PinnedListVisibility
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Grid#PinnedListHeaderGrid > TextBlock#PinnedListHeaderText
    styles:
      - Margin=8,0,0,0
      - VerticalAlignment=1
      - FontWeight=Normal
      - FontSize=14
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Grid#ShowMorePinnedGrid
    styles:
      - Margin=0,12,0,0
      - Padding=8
      - Height=48
      - Width=Auto
      - HorizontalAlignment=1
      - Grid.Column=1
      - Grid.ColumnSpan=1
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Grid#ShowMorePinnedGrid > Button
    styles:
      - Visibility=0
      - Width=Auto
      - HorizontalAlignment=1
      - Margin=0
      - Padding=11,5,9,6
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Grid#ShowMorePinnedGrid > Button > Grid@CommonStates > Border#BackgroundBorder
    styles:
      - Background:=transparent
      - Background@Normal:=$NormalBtn
      - Background@PointerOver:=$PointerOverBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush:=$ButtonBorderAlt
      - BorderBrush@Disabled:=transparent
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Grid#ShowMorePinnedGrid > Button > Grid > ContentPresenter#ContentPresenter > StackPanel > TextBlock#ShowMorePinnedButtonText
    styles:
      - 'Text={{PinnedListIsHide == `` ? `Show` : `Hide`}}'
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Grid#ShowMorePinnedGrid > Button > Grid > ContentPresenter#ContentPresenter > StackPanel > FontIcon
    styles:
      - Glyph=>PinnedListIsHide
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > StartMenu.PinnedList#StartMenuPinnedList
    styles:
      - 'Height={{PinnedListIsHide == `` ? `0` : skip()}}'
      - 'MinHeight={{PinnedListIsHide == `` ? `0` : 48}}'
      - 'MaxHeight={{PinnedListIsHide == `` ? skip() : `{{PinnedListHeight == `` ? `Infinity` : PinnedListHeight}}`}}'
      - Margin=0,0,0,0
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > StartMenu.PinnedList#StartMenuPinnedList > Grid#Root
    styles:
      - Margin=0,0,0,0
      - Padding=0,0,-24,0
      - HorizontalAlignment=3
      - Background:=$NativeAcrylic2
      - BorderBrush:=$TaskbarBorderStroke
      - BorderThickness=1,0,1,1
      - CornerRadius=0,0,8,8
  - target: StartMenu.PinnedList#StartMenuPinnedList > Grid#Root > GridView#PinnedList
    styles:
      - Background:=<SolidColorBrush Color="{ThemeResource SystemChromeAutoOverlayColor}" />
      - BorderBrush:=#19000000
      - BorderThickness=0,1,0,0
      - Padding=0,0,0,0
  - target: StartMenu.FolderModal#StartFolderModal
    styles:
      - Margin=0
      - HorizontalAlignment=3
      - VerticalAlignment=3
      - Width=Auto
      - Height=Auto
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root
    styles:
      - Margin=0
      - Padding=0
      - HorizontalAlignment=3
      - VerticalAlignment=3
      - Width=Auto
      - Height=Auto
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root > Rectangle#LightDismissLayer
    styles:
      - Margin=0
      - Padding=0
      - HorizontalAlignment=3
      - VerticalAlignment=3
      - Width=Auto
      - Height=Auto
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root > Border
    styles:
      - Background:=$NativeAcrylic3
      - BorderBrush:=$TaskbarBorderStroke
      - BorderThickness=1
      - CornerRadius=8
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root > ContentControl#ContentControl > ContentPresenter > StartMenu.UniversalTileContainer#UniversalTileContainer > Grid#GridViewContainer > Grid#FolderLabels > TextBlock#FolderNameTextBlock
    styles:
      - FontSize=16
      - FontWeight=Normal
      - FontFamily=Segoe UI Variable
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root > ContentControl#ContentControl > ContentPresenter > StartMenu.UniversalTileContainer#UniversalTileContainer > Grid#GridViewContainer > Grid#FolderLabels > TextBox#MutableFolderNameTextBox
    styles:
      - Margin=6
      - Padding=4
      - FontSize=16
      - FontWeight=Normal
      - FontFamily=Segoe UI Variable
      - HorizontalAlignment=3
      - VerticalAlignment=3
      - Width=Auto
      - Height=32
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root > ContentControl#ContentControl > ContentPresenter > StartMenu.UniversalTileContainer#UniversalTileContainer > Grid#GridViewContainer > Grid#FolderLabels > TextBox#MutableFolderNameTextBox > Grid@CommonStates
    styles:
      - Background@Normal:=transparent
      - Background@PointerOver:=transparent
      - Background@Pressed:=transparent
      - Background@Focused:=transparent
      - BorderBrush@Normal:=transparent
      - BorderBrush@PointerOver:=transparent
      - BorderBrush@Pressed:=transparent
      - BorderBrush@Focused:=$AccentColor1
      - BorderThickness@Normal=0,0,0,1
      - BorderThickness@PointerOver=0,0,0,2
      - BorderThickness@Pressed=0,0,0,2
      - BorderThickness@Focused=0,0,0,2
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
      - Padding@Normal=0,0,0,0,-1
      - Padding@PointerOver=0,0,0,-2
      - Padding@Pressed=0,0,0,-2
      - Padding@Focused=0,0,0,-2
      - Margin=0
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root > ContentControl#ContentControl > ContentPresenter > StartMenu.UniversalTileContainer#UniversalTileContainer > Grid#GridViewContainer > Grid#FolderLabels > TextBox#MutableFolderNameTextBox > Grid@CommonStates > Border#BorderElement
    styles:
      - Visibility=0
      - Background@Normal:=transparent
      - Background@PointerOver:=transparent
      - Background@Pressed:=transparent
      - Background@Focused:=$Chrome
      - BorderBrush@Normal:=transparent
      - BorderBrush@PointerOver:=transparent
      - BorderBrush@Pressed:=transparent
      - BorderBrush@Focused:=$ButtonBorderAlt
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
      - Padding=0
      - Margin=0
      - Margin=0
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root > ContentControl#ContentControl
    styles:
      - Margin=0
      - HorizontalAlignment=3
      - VerticalAlignment=3
      - Width=Auto
      - Height=Auto
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root > ContentControl#ContentControl > ContentPresenter
    styles:
      - Margin=0
      - Padding=0
      - HorizontalAlignment=3
      - VerticalAlignment=3
      - Width=Auto
      - Height=Auto
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root > ContentControl#ContentControl > ContentPresenter > StartMenu.UniversalTileContainer#UniversalTileContainer
    styles:
      - Margin=0
      - HorizontalAlignment=3
      - VerticalAlignment=3
      - Width=Auto
      - Height=Auto
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root > ContentControl#ContentControl > ContentPresenter > StartMenu.UniversalTileContainer#UniversalTileContainer > Grid#GridViewContainer
    styles:
      - Margin=0
      - Padding=4
      - HorizontalAlignment=3
      - VerticalAlignment=3
      - Width=Auto
      - Height=Auto
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root > ContentControl#ContentControl > ContentPresenter > StartMenu.UniversalTileContainer#UniversalTileContainer > Grid#GridViewContainer > Grid
    styles:
      - Margin=0
      - Padding=0
      - HorizontalAlignment=3
      - VerticalAlignment=3
      - Width=Auto
      - Height=Auto
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root > ContentControl#ContentControl > ContentPresenter > StartMenu.UniversalTileContainer#UniversalTileContainer > Grid#GridViewContainer > Grid[2]
    styles:
      - Margin=-4,2,-4,-4
      - Padding=4,3,4,4
      - Background:=<SolidColorBrush Color="{ThemeResource SystemChromeAutoOverlayColor}" />
      - BorderBrush:=#19000000
      - BorderThickness=0,1,0,0
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root > ContentControl#ContentControl > ContentPresenter > StartMenu.UniversalTileContainer#UniversalTileContainer > Grid#GridViewContainer > Grid > GridView
    styles:
      - Margin=0
      - Padding=0
      - HorizontalAlignment=3
      - VerticalAlignment=3
      - Width=Auto
      - Height=Auto
      - Grid.Column=0
      - Grid.ColumnSpan=2
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root > ContentControl#ContentControl > ContentPresenter > StartMenu.UniversalTileContainer#UniversalTileContainer > Grid#GridViewContainer > Grid > GridView > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter
    styles:
      - Margin=0
      - HorizontalAlignment=3
      - VerticalAlignment=3
      - Width=Auto
      - Height=Auto
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root > ContentControl#ContentControl > ContentPresenter > StartMenu.UniversalTileContainer#UniversalTileContainer > Grid#GridViewContainer > Grid > GridView > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid
    styles:
      - Margin=0
      - HorizontalAlignment=3
      - VerticalAlignment=3
      - Width=Auto
      - Height=Auto
      - ItemHeight=44
      - ItemWidth=44
      - MaximumRowsOrColumns=6
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root > ContentControl#ContentControl > ContentPresenter > StartMenu.UniversalTileContainer#UniversalTileContainer > Grid#GridViewContainer > Grid > GridView > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid > GridViewItem
    styles:
      - Margin=2
      - Padding=-2
      - VerticalAlignment=1
      - HorizontalAlignment=1
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root > ContentControl#ContentControl > ContentPresenter > StartMenu.UniversalTileContainer#UniversalTileContainer > Grid#GridViewContainer > Grid > GridView > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid > GridViewItem > Border#ContentBorder > Grid#DroppedFlickerWorkaroundWrapper
    styles:
      - Margin=0
      - Padding=0
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root > ContentControl#ContentControl > ContentPresenter > StartMenu.UniversalTileContainer#UniversalTileContainer > Grid#GridViewContainer > Grid > GridView > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid > GridViewItem > Border#ContentBorder > Grid#DroppedFlickerWorkaroundWrapper > ContentPresenter#ContentPresenter
    styles:
      - HorizontalContentAligment=1
      - VerticalContentAlignment=1
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root > ContentControl#ContentControl > ContentPresenter > StartMenu.UniversalTileContainer#UniversalTileContainer > Grid#GridViewContainer > Grid > GridView > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid > GridViewItem > Border#ContentBorder > Grid#DroppedFlickerWorkaroundWrapper > ContentPresenter#ContentPresenter > Grid
    styles:
      - Height=44
      - Width=44
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root > ContentControl#ContentControl > ContentPresenter > StartMenu.UniversalTileContainer#UniversalTileContainer > Grid#GridViewContainer > Grid > GridView > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid > GridViewItem > Border#ContentBorder > Grid#DroppedFlickerWorkaroundWrapper > ContentPresenter#ContentPresenter > Grid > StartMenu.PinnedListTile > Grid#Root
    styles:
      - Padding=0
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root > ContentControl#ContentControl > ContentPresenter > StartMenu.UniversalTileContainer#UniversalTileContainer > Grid#GridViewContainer > Grid > GridView > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid > GridViewItem > Border#ContentBorder > Grid#DroppedFlickerWorkaroundWrapper > * > Grid#LogoContainer
    styles:
      - MinHeight=0
      - MinWidth=0
      - MaxHeight=Infinity
      - MaxWidth=Infinity
      - Padding=0
      - Margin=0
      - Grid.Row=0
      - Grid.RowSpan=2
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root > ContentControl#ContentControl > ContentPresenter > StartMenu.UniversalTileContainer#UniversalTileContainer > Grid#GridViewContainer > Grid > GridView > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid > GridViewItem > Border#ContentBorder > Grid#DroppedFlickerWorkaroundWrapper > * > Grid#LogoContainer > Image#Logo
    styles:
      - MinHeight=0
      - MinWidth=0
      - MaxHeight=Infinity
      - MaxWidth=Infinity
      - Height=24
      - Width=24
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root > ContentControl#ContentControl > ContentPresenter > StartMenu.UniversalTileContainer#UniversalTileContainer > Grid#GridViewContainer > Grid > GridView > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid > GridViewItem > Border#ContentBorder > Grid#DroppedFlickerWorkaroundWrapper > * > Grid#DisplayNameAndDownloadIconContainer
    styles:
      - Visibility=0
      - Width=0
      - Height=0
  - target: StartMenu.FolderModal#StartFolderModal > * > Grid#DroppedFlickerWorkaroundWrapper > ContentPresenter#ContentPresenter > Grid > TextBlock
    styles:
      - Visibility=1
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root > ContentControl#ContentControl > ContentPresenter > StartMenu.UniversalTileContainer#UniversalTileContainer > Grid#GridViewContainer > Grid > GridView > ItemsWrapGrid > GridViewItem > Border#ContentBorder > Grid#DroppedFlickerWorkaroundWrapper > ContentPresenter#ContentPresenter
    styles:
      - HorizontalContentAlignment=1
      - VerticalContentAlignment=1
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root > ContentControl#ContentControl > ContentPresenter > StartMenu.UniversalTileContainer#UniversalTileContainer > Grid#GridViewContainer > Grid > GridView > ItemsWrapGrid > GridViewItem > Border#ContentBorder > Grid#DroppedFlickerWorkaroundWrapper > ContentPresenter#ContentPresenter > Grid
    styles:
      - Margin=0
      - Padding=0,0,0,0
      - RowDefinitions:=<ColumnDefinitionCollection><ColumnDefinition Width="*"/></ColumnDefinitionCollection>
      - HorizontalAlignment=3
      - VerticalAlignment=3
      - Width=Auto
      - Height=Auto
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root > ContentControl#ContentControl > ContentPresenter > StartMenu.UniversalTileContainer#UniversalTileContainer > Grid#GridViewContainer > Grid > GridView > * > Grid#LogoContainer
    styles:
      - Margin=0
      - Padding=0
      - HorizontalAlignment=1
      - VerticalAlignment=1
      - Width=24
      - Height=24
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root > ContentControl#ContentControl > ContentPresenter > StartMenu.UniversalTileContainer#UniversalTileContainer > Grid#GridViewContainer > Grid > GridView > * > Grid#LogoContainer > Image#AllAppsTileLogo
    styles:
      - Margin=0
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root > ContentControl#ContentControl > ContentPresenter > StartMenu.UniversalTileContainer#UniversalTileContainer > Grid#GridViewContainer > Grid > Microsoft.UI.Xaml.Controls.PipsPager#PipsPager
    styles:
      - Visibility=0
      - Width=0
      - Height=0
      - Margin=0
  - target: StartMenu.PinnedList#StartMenuPinnedList > Grid#Root > GridView#PinnedList > * > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid
    styles:
      - ItemHeight=44
      - ItemWidth=44
      - MaximumRowsOrColumns=9999
      - Height=Auto
      - VerticalAlignment=0
      - ActualHeight=>PinnedListHeight
      - Margin=2,2,2,4
  - target: StartMenu.PinnedList#StartMenuPinnedList > Grid#Root > GridView#PinnedList > * > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid > GridViewItem
    styles:
      - Margin=2
      - Padding=-2
      - VerticalAlignment=1
      - HorizontalAlignment=1
  - target: StartMenu.PinnedList#StartMenuPinnedList > Grid#Root > GridView#PinnedList > * > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid > GridViewItem > Border#ContentBorder > Grid#DroppedFlickerWorkaroundWrapper
    styles:
      - Margin=0
      - Padding=0
  - target: Border#ContentBorder@CommonStates > Grid#DroppedFlickerWorkaroundWrapper > Border#BackgroundBorder
    styles:
      - Background@Disabled:=transparent
      - Background@Normal:=transparent
      - Background@PointerOver:=$NormalBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush@Disabled:=transparent
      - BorderBrush@Normal:=transparent
      - BorderBrush@PointerOver:=$ButtonBorderAlt
      - BorderBrush@Pressed:=$ButtonBorderAlt
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
  - target: StartMenu.PinnedList#StartMenuPinnedList > Grid#Root > GridView#PinnedList > * > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid > GridViewItem > Border#ContentBorder > Grid#DroppedFlickerWorkaroundWrapper > ContentPresenter#ContentPresenter
    styles:
      - HorizontalContentAligment=1
      - VerticalContentAlignment=1
  - target: StartMenu.PinnedList#StartMenuPinnedList > Grid#Root > GridView#PinnedList > * > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid > GridViewItem > Border#ContentBorder > Grid#DroppedFlickerWorkaroundWrapper > ContentPresenter#ContentPresenter > Grid
    styles:
      - Height=44
      - Width=44
  - target: StartMenu.PinnedList#StartMenuPinnedList > Grid#Root > GridView#PinnedList > * > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid > GridViewItem > Border#ContentBorder > Grid#DroppedFlickerWorkaroundWrapper > ContentPresenter#ContentPresenter > Grid > StartMenu.PinnedListTile > Grid#Root
    styles:
      - Padding=0
  - target: StartMenu.PinnedList#StartMenuPinnedList > Grid#Root > GridView#PinnedList > * > Grid#LogoContainer
    styles:
      - MinHeight=0
      - MinWidth=0
      - MaxHeight=Infinity
      - MaxWidth=Infinity
      - Padding=0
      - Margin=0
      - Grid.Row=0
      - Grid.RowSpan=2
  - target: StartMenu.PinnedList#StartMenuPinnedList > Grid#Root > GridView#PinnedList > * > Grid#LogoContainer > Image#Logo
    styles:
      - MinHeight=0
      - MinWidth=0
      - MaxHeight=Infinity
      - MaxWidth=Infinity
      - Height=24
      - Width=24
  - target: StartMenu.PinnedList#StartMenuPinnedList > Grid#Root > GridView#PinnedList > * > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid > GridViewItem > Border#ContentBorder > Grid#DroppedFlickerWorkaroundWrapper > ContentPresenter#ContentPresenter > Grid > StartMenu.PinnedListTile > Grid#Root > Grid#DisplayNameAndDownloadIconContainer
    styles:
      - Visibility=0
      - Width=0
      - Height=0
  - target: StartMenu.PinnedList#StartMenuPinnedList > Grid#Root > GridView#PinnedList > * > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid > GridViewItem > Border#ContentBorder > Grid#DroppedFlickerWorkaroundWrapper > ContentPresenter#ContentPresenter > Grid > StartMenu.PinnedListCollapsedFolder > Grid#Root > TextBlock#DisplayName
    styles:
      - Visibility=0
      - Width=0
      - Height=0
  - target: StartMenu.PinnedList#StartMenuPinnedList > Grid#Root > GridView#PinnedList > * > Grid#DroppedFlickerWorkaroundWrapper > * > StartMenu.PinnedListCollapsedFolder > * > Grid#LogosContainer > ItemsControl#LogosItemsControl
    styles:
      - Height=24
      - Width=24
      - Padding=0
      - Margin=0
      - Grid.Row=0
      - Grid.RowSpan=2
      - RenderTransform:=<TranslateTransform X="0" Y="2" />
      - RenderTransformOrigin=0.5,0.5
  - target: StartMenu.PinnedList#StartMenuPinnedList > Grid#Root > GridView#PinnedList > * > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid > GridViewItem > Border#ContentBorder > Grid#DroppedFlickerWorkaroundWrapper > ContentPresenter#ContentPresenter > Grid > StartMenu.PinnedListCollapsedFolder > Grid#Root > Grid#LogosContainer > ItemsControl#LogosItemsControl > ItemsPresenter > ItemsWrapGrid > ContentPresenter > Grid
    styles:
      - Height=10
      - Width=10
      - Margin=1
  - target: StartMenu.PinnedList#StartMenuPinnedList > Grid#Root > GridView#PinnedList > * > Grid#DroppedFlickerWorkaroundWrapper > * > StartMenu.PinnedListCollapsedFolder > * > Grid#LogosContainer > Border#FolderPlate
    styles:
      - Height=24
      - Width=24
      - Padding=0
      - Margin=0
      - Grid.Row=0
      - Grid.RowSpan=2
      - RenderTransform:=<TranslateTransform X="0" Y="2" />
      - RenderTransformOrigin=0.5,0.5
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > StackPanel#WH_WidgetSection
    styles:
      - Margin=0,0,0,0
      - Spacing=0
      - Height=Auto
      - Width=Auto
      - VerticalAlignment=3
      - HorizontalAlignment=3
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > StackPanel#WH_WidgetSection > Grid
    styles:
      - 'Margin={{-8 + {{RecommendedSectionVisibility == 0 ? -9 : {{IsSideBySideLayoutEnabled == `` ? {{AllAppsVisibility == 0 ? -9 : 0}} : 0}}}}}},{{12 + {{IsNothingShowed == `` ? `0` : (12 + EmptyStartContainerHeight) * ((IsNothingShowed - 1) * -1)}}}},{{-8 + {{RecommendedSectionVisibility == 0 ? -9 : {{IsSideBySideLayoutEnabled == `` ? {{AllAppsVisibility == 0 ? -9 : 0}} : 0}}}}}},{{-20 - WidgetsScrollViewerHeight}}'
      - Padding=8,8,8,{{8 + WidgetsScrollViewerHeight}}
      - Background:=$NativeAcrylic2
      - BorderBrush:=$TaskbarBorderStroke
      - BorderThickness=1
      - CornerRadius=8
      - HorizontalAlignment=3
      - VerticalAlignment=3
      - Width=Auto
      - Height=Auto
      - ActualHeight=>WidgetsContainerHeight
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > StackPanel#WH_WidgetSection > Grid > TextBlock
    styles:
      - Margin=8,0,0,0
      - HorizontalAlignment=0
      - VerticalAlignment=1
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > StackPanel#WH_WidgetSection > Grid > Button
    styles:
      - Margin=0
      - Height=32
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > StackPanel#WH_WidgetSection > Grid > Button > ContentPresenter#ContentPresenter@CommonStates
    styles:
      - Background:=transparent
      - Background@Normal:=$NormalBtn
      - Background@PointerOver:=$PointerOverBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush:=$ButtonBorderAlt
      - BorderBrush@Disabled:=transparent
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > StackPanel#WH_WidgetSection > ScrollViewer > Border#Root > Grid > Grid > Windows.UI.Xaml.Controls.Primitives.ScrollBar#HorizontalScrollBar > Grid#Root@ConsciousStates > * > Rectangle#ThumbVisual
    styles:
      - Opacity@Collapsed=0
      - Opacity@CollapsedWithoutAnimation=0
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > StackPanel#WH_WidgetSection > ScrollViewer
    styles:
      - 'Margin={{-7 + {{RecommendedSectionVisibility == 0 ? -9 : {{IsSideBySideLayoutEnabled == `` ? {{AllAppsVisibility == 0 ? -9 : 0}} : 0}}}}}},19,{{-7 + {{RecommendedSectionVisibility == 0 ? -9 : {{IsSideBySideLayoutEnabled == `` ? {{AllAppsVisibility == 0 ? -9 : 0}} : 0}}}}}},0'
      - Background:=<SolidColorBrush Color="{ThemeResource SystemChromeAutoOverlayColor}" />
      - BorderBrush:=#19000000
      - BorderThickness=0,1,0,0
      - CornerRadius=0,0,8,8
      - ActualHeight=>WidgetsScrollViewerHeight
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > StackPanel#WH_WidgetSection > ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > Grid#WH_WidgetsRoot
    styles:
      - Margin=0
      - Padding=12
      - ColumnSpacing=12
      - RowSpacing=12
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Canvas#WH_WidgetEditor
    styles:
      - Visibility=>WidgetsEditorVisibility
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Canvas#WH_WidgetEditor > Grid
    styles:
      - Margin=0
      - Padding=0
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Canvas#WH_WidgetEditor > Grid > Grid[2] > TextBlock
    styles:
      - Margin=8,0,0,0
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Canvas#WH_WidgetEditor > Grid > Grid[2]
    styles:
      - Margin=0,12,0,12
      - Padding=8,8,8,6
      - Height=Auto
      - Grid.Row=0
      - Grid.RowSpan=2
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Canvas#WH_WidgetEditor > Grid > Grid[1]
    styles:
      - Margin=0,12,0,12
      - Padding=0,0,0,0
      - Background:=$NativeAcrylic2
      - BorderBrush:=$TaskbarBorderStroke
      - BorderThickness=1
      - CornerRadius=8
      - Grid.Row=0
      - Grid.RowSpan=2
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Canvas#WH_WidgetEditor > Grid > Grid[1] > ScrollViewer
    styles:
      - Margin=0
      - Background:=<SolidColorBrush Color="{ThemeResource SystemChromeAutoOverlayColor}" />
      - BorderBrush:=#19000000
      - BorderThickness=0,1,0,0
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Canvas#WH_WidgetEditor > Grid > Grid[2] > * > StackPanel
    styles:
      - Spacing=8
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Canvas#WH_WidgetEditor > Grid > Grid[2] > * > StackPanel > Button
    styles:
      - Height=32
      - Padding=10,0
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Canvas#WH_WidgetEditor > Grid > Grid[2] > * > StackPanel > Button > ContentPresenter@CommonStates
    styles:
      - Background:=transparent
      - Background@Normal:=$NormalBtn
      - Background@PointerOver:=$PointerOverBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush:=$ButtonBorderAlt
      - BorderBrush@Disabled:=transparent
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Canvas#WH_WidgetEditor > Grid > Grid[2] > * > StackPanel > * > TextBlock
    styles:
      - FontSize=14
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Canvas#WH_WidgetEditor > Grid > Grid[2] > * > StackPanel > Button > ContentPresenter > FontIcon > Grid > TextBlock
    styles:
      - FontSize=16
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Canvas#WH_WidgetEditor > Grid > Grid[1] > * > StackPanel
    styles:
      - Margin=4
      - Spacing=4
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Canvas#WH_WidgetEditor > Grid > Grid[1] > * > StackPanel > Button
    styles:
      - Padding=0
      - Height=24
      - Width=24
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Canvas#WH_WidgetEditor > Grid > Grid[1] > * > StackPanel > Button > ContentPresenter#ContentPresenter@CommonStates
    styles:
      - Background:=transparent
      - Background@Normal:=transparent
      - Background@PointerOver:=$NormalBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush:=$ButtonBorderAlt
      - BorderBrush@Normal:=transparent
      - BorderBrush@Disabled:=transparent
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
      - HorizontalContentAlignment=1
      - VerticalContentAlignment=1
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Canvas#WH_WidgetEditor > Grid > Grid[1] > * > StackPanel > Button > ContentPresenter#ContentPresenter > StackPanel
    styles:
      - HorizontalAlignment=1
      - VerticalAlignment=1
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Canvas#WH_WidgetEditor > Grid > Grid[1] > * > StackPanel > Button > ContentPresenter#ContentPresenter > StackPanel > FontIcon
    styles:
      - FontSize=16
      - HorizontalAlignment=1
      - VerticalAlignment=1
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Button#ZoomOutButton
    styles:
      - Visibility=0
      - Opacity=1
      - IsHitTestVisible=1
      - Canvas.ZIndex=99
      - Width=32
      - Height=32
      - HorizontalAlignment=1
      - VerticalAlignment=1
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Grid#TopLevelSuggestionsRoot
    styles:
      - Margin=0,12,0,0
      - Padding=0,0,0,0
      - Background:=$NativeAcrylic2
      - BorderBrush:=$TaskbarBorderStroke
      - BorderThickness=1
      - CornerRadius=8
      - Height=Auto
      - ActualWidth=>RecommendedSectionWidth
      - ActualHeight=>RecommendedSectionHeight
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Grid#TopLevelSuggestionsRoot > Grid#TopLevelSuggestionsListHeader
    styles:
      - Margin=0
      - Padding=8
      - Height=48
      - Visibility=>RecommendedSectionVisibility
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Grid#TopLevelSuggestionsRoot > Grid#TopLevelSuggestionsListHeader > TextBlock#TopLevelSuggestionsListHeaderText
    styles:
      - Margin=8,0,0,0
      - VerticalAlignment=1
      - FontWeight=Normal
      - FontSize=14
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Grid#TopLevelSuggestionsRoot > Grid#ShowMoreSuggestions
    styles:
      - Margin=0
      - Padding=8
      - Height=Auto
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Grid#TopLevelSuggestionsRoot > Grid#ShowMoreSuggestions > Button#ShowMoreSuggestionsButton
    styles:
      - Margin=0
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Grid#TopLevelSuggestionsRoot > Grid#ShowMoreSuggestions > Button#ShowMoreSuggestionsButton > Grid@CommonStates > Border#BackgroundBorder
    styles:
      - Background:=transparent
      - Background@Normal:=$NormalBtn
      - Background@PointerOver:=$PointerOverBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush:=$ButtonBorderAlt
      - BorderBrush@Disabled:=transparent
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Grid#TopLevelSuggestionsRoot > Grid#ShowMoreSuggestions > Button#ShowMoreSuggestionsButton > Grid > ContentPresenter#ContentPresenter > StackPanel > TextBlock
    styles:
      - Text=More
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Grid#TopLevelSuggestionsRoot > Grid#TopLevelSuggestionsContainerParent
    styles:
      - Margin=0,4
      - Padding=0
      - Height=Auto
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Grid#TopLevelSuggestionsRoot > Grid#TopLevelSuggestionsContainerParent > Grid#TopLevelSuggestionsContainer
    styles:
      - Margin=0
      - Padding=4,0
      - Height=Auto
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Grid#TopLevelSuggestionsRoot > Grid#TopLevelSuggestionsContainerParent > Grid#TopLevelSuggestionsContainer > Border#TopLevelSuggestionsBackground
    styles:
      - Margin=-4
      - Background:=<SolidColorBrush Color="{ThemeResource SystemChromeAutoOverlayColor}" />
      - BorderBrush:=#19000000
      - BorderThickness=0,1,0,0
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Grid#TopLevelSuggestionsRoot > Grid#TopLevelSuggestionsContainerParent > Grid#TopLevelSuggestionsContainer > * > GridView#RecommendedList
    styles:
      - Margin=0
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Grid#TopLevelSuggestionsRoot > Grid#TopLevelSuggestionsContainerParent > Grid#TopLevelSuggestionsContainer > * > GridView#RecommendedList > * > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid
    styles:
      - Margin=0
      - ActualWidth=>RecommendedSectionItemsWrapGridWidth
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Grid#TopLevelSuggestionsRoot > Grid#TopLevelSuggestionsContainerParent > Grid#TopLevelSuggestionsContainer > * > GridView#RecommendedList > * > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid > GridViewItem
    styles:
      - Margin=0
      - Padding=6
      - MinHeight=0
      - MinWidth=0
      - MaxHeight=Infinity
      - MaxWidth=Infinity
      - Height=Auto
      - Width={{RecommendedSectionItemsWrapGridWidth}}
      - VerticalAlignment=3
      - HorizontalAlignment=3
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Grid#TopLevelSuggestionsRoot > Grid#TopLevelSuggestionsContainerParent > Grid#TopLevelSuggestionsContainer > * > GridView#RecommendedList > * > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid > GridViewItem > Border#ContentBorder
    styles:
      - Margin=4
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Grid#AllListHeading
    styles:
      - Margin=0,12,0,{{0 - AllAppsListHeight}}
      - Padding=8,8,8,{{8 + AllAppsListHeight}}
      - Background:=$NativeAcrylic2
      - BorderBrush:=$TaskbarBorderStroke
      - BorderThickness=1
      - CornerRadius=8
      - VerticalAlignment=3
      - Height=Auto
      - Visibility=>AllAppsVisibility
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Grid#AllListHeading > TextBlock#AllListHeadingText
    styles:
      - Margin=8,0,0,0
      - VerticalAlignment=1
      - FontWeight=Normal
      - FontSize=14
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Grid#AllListHeading > Microsoft.UI.Xaml.Controls.DropDownButton#ViewSelectionButton
    styles:
      - Margin=0
      - HorizontalAlignment=2
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Grid#AllListHeading > Microsoft.UI.Xaml.Controls.DropDownButton#ViewSelectionButton > Grid#RootGrid@CommonStates
    styles:
      - Background:=transparent
      - Background@Normal:=$NormalBtn
      - Background@PointerOver:=$PointerOverBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush:=$ButtonBorderAlt
      - BorderBrush@Disabled:=transparent
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > Grid > ScrollViewer#ScrollViewer > ScrollContentPresenter#ScrollContentPresenter > Grid > ContentPresenter#ZoomedInPresenter > GridView#AllAppsGrid > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid
    styles:
      - Margin=1,0,1,1
      - 'GroupPadding=8,{{$IsAllAppsCompacted == 1 ? 0 : 4}},8,{{$IsAllAppsCompacted == 1 ? 8 : 0}}'
      - MaximumRowsOrColumns=9999
      - ActualHeight=>AllAppsListHeight
      - Background:=<SolidColorBrush Color="{ThemeResource SystemChromeAutoOverlayColor}" />
      - BorderBrushProtected:=#19000000
      - BorderThicknessProtected=0,1,0,0
      - CornerRadiusProtected=0,0,8,8
      - Visibility={{AllAppsVisibility}}
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > Grid > ScrollViewer#ScrollViewer > ScrollContentPresenter#ScrollContentPresenter > Grid > ContentPresenter#ZoomedInPresenter > GridView#AllAppsGrid > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid > GridViewHeaderItem
    styles:
      - 'Margin=0,{{$IsAllAppsCompacted == 1 ? 8 : 0}},0,{{$IsAllAppsCompacted == 1 ? 0 : 8}}'
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > Grid > ScrollViewer#ScrollViewer > ScrollContentPresenter#ScrollContentPresenter > Grid > ContentPresenter#ZoomedInPresenter > GridView#AllAppsGrid > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid > GridViewItem
    styles:
      - 'Margin=0,{{$IsAllAppsCompacted == 1 ? 8 : 0}},0,{{$IsAllAppsCompacted == 1 ? 0 : 8}}'
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > GridView#AllAppsGrid > * > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid > GridViewHeaderItem > Border > ContentPresenter#ContentPresenter > Button#Header > Border#Border@CommonStates
    styles:
      - Background@Disabled:=transparent
      - Background@Normal:=transparent
      - Background@PointerOver:=$NormalBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush@Disabled:=transparent
      - BorderBrush@Normal:=transparent
      - BorderBrush@PointerOver:=$ButtonBorderAlt
      - BorderBrush@Pressed:=$ButtonBorderAlt
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > ContentPresenter#ZoomedOutPresenter
    styles:
      - Margin=0,12
      - Padding=0,48,0,0
      - Background:=$NativeAcrylic2
      - BorderBrush:=$TaskbarBorderStroke
      - BorderThickness=1
      - CornerRadius=8
      - Height=Auto
      - VerticalAlignment=3
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > ContentPresenter#ZoomedOutPresenter > ListView#ZoomedOutListView
    styles:
      - Margin=0
      - Padding=4
      - Height=Auto
      - Width=Auto
      - VerticalAlignment=3
      - HorizontalAlignment=3
      - Background:=<SolidColorBrush Color="{ThemeResource SystemChromeAutoOverlayColor}" />
      - BorderBrush:=#19000000
      - BorderThickness=0,1,0,0
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > ContentPresenter#ZoomedOutPresenter > ListView#ZoomedOutListView > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid
    styles:
      - MaximumRowsOrColumns=9999
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > ContentPresenter#ZoomedOutPresenter > ListView#ZoomedOutListView > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid > ListViewItem
    styles:
      - Margin=4
      - Padding=0
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > ContentPresenter#ZoomedOutPresenter > ListView#ZoomedOutListView > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid > ListViewItem > Grid#ContentBorder@CommonStates > Border#BorderBackground
    styles:
      - Background@Disabled:=transparent
      - Background@Normal:=transparent
      - Background@PointerOver:=$NormalBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush@Disabled:=transparent
      - BorderBrush@Normal:=transparent
      - BorderBrush@PointerOver:=$ButtonBorderAlt
      - BorderBrush@Pressed:=$ButtonBorderAlt
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
  - target: StartMenu.StartHome > Grid#PageRoot > TextBlock#ZoomedOutHeading
    styles:
      - Margin=19,27,0,0
      - VerticalAlignment=0
      - HorizontalAlignment=0
      - FontWeight=Normal
      - FontSize=14
  - target: StartMenu.StartHome > Grid#PageRoot > Button#ZoomInButton
    styles:
      - Margin=0,21,9,0
      - VerticalAlignment=0
      - HorizontalAlignment=2
  - target: StartMenu.StartHome > Grid#PageRoot > Button#ZoomInButton > Grid@CommonStates > Border#BackgroundBorder
    styles:
      - Background:=transparent
      - Background@Normal:=$NormalBtn
      - Background@PointerOver:=$PointerOverBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush:=$ButtonBorderAlt
      - BorderBrush@Disabled:=transparent
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
  - target: StartMenu.StartHome > Grid#PageRoot > Grid#MoreSuggestionsRoot
    styles:
      - Margin=0,12,0,12
      - Background:=$NativeAcrylic2
      - BorderBrush:=$TaskbarBorderStroke
      - BorderThickness=1
      - CornerRadius=8
  - target: StartMenu.StartHome > Grid#PageRoot > Grid#MoreSuggestionsRoot > Grid[1]
    styles:
      - Margin=0
      - Padding=8
      - VerticalAlignment=3
      - Height=48
  - target: StartMenu.StartHome > Grid#PageRoot > Grid#MoreSuggestionsRoot > Grid[1] > TextBlock#MoreSuggestionsListHeaderText
    styles:
      - Margin=8,0,0,0
      - VerticalAlignment=1
  - target: StartMenu.StartHome > Grid#PageRoot > Grid#MoreSuggestionsRoot > Button#HideMoreSuggestionsButton
    styles:
      - Margin=0,0,8,0
      - VerticalAlignment=1
  - target: StartMenu.StartHome > Grid#PageRoot > Grid#MoreSuggestionsRoot > Button#HideMoreSuggestionsButton > Grid@CommonStates > Border#BackgroundBorder
    styles:
      - Background:=transparent
      - Background@Normal:=$NormalBtn
      - Background@PointerOver:=$PointerOverBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush:=$ButtonBorderAlt
      - BorderBrush@Disabled:=transparent
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
  - target: StartMenu.StartHome > Grid#PageRoot > Grid#MoreSuggestionsRoot > Grid#MoreSuggestionsContainer
    styles:
      - Margin=0
      - Padding=0
  - target: StartMenu.StartHome > Grid#PageRoot > Grid#MoreSuggestionsRoot > Grid#MoreSuggestionsContainer > Border#MoreSuggestionsBackground
    styles:
      - Margin=0
      - Background:=<SolidColorBrush Color="{ThemeResource SystemChromeAutoOverlayColor}" />
      - BorderBrush:=#19000000
      - BorderThickness=0,1,0,0
  - target: StartMenu.StartHome > Grid#PageRoot > Grid#MoreSuggestionsRoot > Grid#MoreSuggestionsContainer > * > ListView#RecommendedList
    styles:
      - Margin=0
      - Padding=0
  - target: StartMenu.StartHome > Grid#PageRoot > Grid#MoreSuggestionsRoot > Grid#MoreSuggestionsContainer > * > ListView#RecommendedList > * > ItemsStackPanel
    styles:
      - Margin=8,8,8,0
      - ActualWidth=>RecommendedSectionContainerWidth
  - target: StartMenu.StartHome > Grid#PageRoot > Grid#MoreSuggestionsRoot > Grid#MoreSuggestionsContainer > * > ListView#RecommendedList > * > ItemsStackPanel > ListViewItem
    styles:
      - Margin=0,0,0,8
      - MaxWidth=Infinity
      - MaxHeight=Infinity
      - MinWidth=0
      - MinHeight=44
      - Width=Auto
      - Height=Auto
      - HorizontalAlignment=3
      - VerticalAlignment=1
  - target: StartMenu.StartHome > Grid#PageRoot > Grid#MoreSuggestionsRoot > Grid#MoreSuggestionsContainer > * > ListView#RecommendedList > * > ItemsStackPanel > ListViewItem > Grid#ContentBorder@CommonStates > Border#BorderBackground
    styles:
      - Background@Disabled:=transparent
      - Background@Normal:=transparent
      - Background@PointerOver:=$NormalBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush@Disabled:=transparent
      - BorderBrush@Normal:=transparent
      - BorderBrush@PointerOver:=$ButtonBorderAlt
      - BorderBrush@Pressed:=$ButtonBorderAlt
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
  - target: StartMenu.StartHome > Grid#PageRoot > Grid#MoreSuggestionsRoot > Grid#MoreSuggestionsContainer > ContentControl > ContentPresenter > ExperienceExtensions.ReactNativeExperienceViewControl > Grid#RootViewContainer > Microsoft.ReactNative.ReactRootView > Panel > Panel > ListView#RecommendedList > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsStackPanel > ListViewItem > Grid#ContentBorder > ContentPresenter#ContentPresenter > Grid > Grid#ContentContainerL2
    styles:
      - Margin=0
      - Padding=0
  - target: StartMenu.StartHome > Grid#PageRoot > Grid#MoreSuggestionsRoot > Grid#MoreSuggestionsContainer > ContentControl > ContentPresenter > ExperienceExtensions.ReactNativeExperienceViewControl > Grid#RootViewContainer > Microsoft.ReactNative.ReactRootView > Panel > Panel > ListView#RecommendedList > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsStackPanel > ListViewItem > Grid#ContentBorder > ContentPresenter#ContentPresenter > Grid > Grid#ContentContainerL2 > TextBlock#Timestamp
    styles:
      - Margin=8,0,0,0
  - target: StartMenu.StartHome > Grid#PageRoot > Grid#MoreSuggestionsRoot > Grid#MoreSuggestionsContainer > ContentControl > ContentPresenter > ExperienceExtensions.ReactNativeExperienceViewControl > Grid#RootViewContainer > Microsoft.ReactNative.ReactRootView > Panel > Panel > ListView#RecommendedList > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsStackPanel > ListViewItem > Grid#ContentBorder > ContentPresenter#ContentPresenter > Grid > Grid#ContentContainerL2 > StackPanel
    styles:
      - Margin=0,0,8,0
  - target: StartMenu.StartHome > Grid#PageRoot > Grid#MoreSuggestionsRoot > Grid#MoreSuggestionsContainer > ContentControl > ContentPresenter > ExperienceExtensions.ReactNativeExperienceViewControl > Grid#RootViewContainer > Microsoft.ReactNative.ReactRootView > Panel > Panel > ListView#RecommendedList > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsStackPanel > ListViewItem > Grid#ContentBorder > ContentPresenter#ContentPresenter > Grid > Grid#ContentContainerL2 > StackPanel > TextBlock
    styles:
      - Margin=0,0,8,0
  - target: StartMenu.StartHome > Grid#PageRoot > StackPanel#AllSectionsDisabledEmptyState
    styles:
      - Margin=0,12,0,12
      - Padding=8
      - Background:=$NativeAcrylic2
      - BorderBrush:=$TaskbarBorderStroke
      - BorderThickness=1
      - CornerRadius=8
      - 'Opacity={{WidgetsEditorVisibility == `` ? skip() : WidgetsEditorVisibility}}'
      - 'IsHitTestVisible={{WidgetsEditorVisibility == `` ? skip() : WidgetsEditorVisibility}}'
      - Visibility=>IsNothingShowed
      - ActualHeight=>EmptyStartContainerHeight
      - Height=Auto
      - Width=Auto
      - VerticalAlignment=0
      - HorizontalAlignment=3
  - target: StartMenu.StartHome > Grid#PageRoot > StackPanel#AllSectionsDisabledEmptyState > Image#AllSectionsDisabledEmptyStateImage
    styles:
      - ActualHeight=>EmptyStartImageHeight
  - target: StartMenu.StartHome > Grid#PageRoot > StackPanel#AllSectionsDisabledEmptyState > TextBlock#AllSectionsDisabledEmptyStateHeaderText
    styles:
      - ActualHeight=>EmptyStartHeaderTextHeight
  - target: StartMenu.StartHome > Grid#PageRoot > StackPanel#AllSectionsDisabledEmptyState > TextBlock#AllSectionsDisabledEmptyStateUserSubText
    styles:
      - ActualHeight=>EmptyStartUserSubTextHeight
  - target: StartMenu.StartHome > Grid#PageRoot > StackPanel#AllSectionsDisabledEmptyState > TextBlock#AllSectionsDisabledEmptyStateManagedSubText
    styles:
      - ActualHeight=>EmptyStartManagedSubTextHeight
  - target: StartMenu.StartHome > Grid#PageRoot > StackPanel#AllSectionsDisabledEmptyState > Button#OpenSettingsButton
    styles:
      - Margin=8,8,8,0
      - ActualHeight=>EmptyStartOpenSettingsButtonHeight
  - target: AccountControl.View.AccountControlFlyout
    styles:
      - Background:=Transparent
  - target: AccountControl.View.AccountControlFlyout > Grid
    styles:
      - Margin=0
      - Padding=0
      - Background:=$NativeAcrylic3
      - BorderBrush:=$TaskbarBorderStroke
      - BorderThickness=1
      - CornerRadius=8
  - target: AccountControl.View.UserProfileView
    styles:
      - Margin=0
  - target: AccountControl.View.UserProfileView > Grid
    styles:
      - Margin=0
      - Padding=0
      - Background:=<SolidColorBrush Color="{ThemeResource SystemChromeAutoOverlayColor}" />
      - BorderBrush:=#19000000
      - BorderThickness=0,0,0,1
      - CornerRadius=0
  - target: AccountControl.View.DeviceOpsView > StackPanel@CommonStates
    styles:
      - Margin=0
      - Padding=0,8,8,8
      - Background:=transparent
      - BorderBrush:=transparent
      - BorderThickness=0
      - Height=48
      - Spacing=0
  - target: AccountControl.View.DeviceOpsView > StackPanel@CommonStates > Button
    styles:
      - Margin=8,0,0,0
      - Padding=8,0
      - Height=32
      - MinHeight=0
      - MaxHeight=Infinity
      - Width=Auto
      - MinWidth=0
      - MaxWidth=Infinity
      - HorizontalAlignment=1
      - VerticalAlignment=1
  - target: AccountControl.View.DeviceOpsView > StackPanel > Button > ContentPresenter@CommonStates
    styles:
      - Background:=transparent
      - Background@Normal:=$NormalBtn
      - Background@PointerOver:=$PointerOverBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush:=$ButtonBorderAlt
      - BorderBrush@Disabled:=transparent
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
  - target: AccountControl.View.AccountControlFlyout > Grid > StackPanel[4]
    styles:
      - Visibility=1
  - target: AccountControl.View.ViewBenefitsView#ViewBenefitsView > Grid > HyperlinkButton > ContentPresenter@CommonStates
    styles:
      - Background:=transparent
      - Background@Normal:=$NormalBtn
      - Background@PointerOver:=$PointerOverBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush:=$ButtonBorderAlt
      - BorderBrush@Disabled:=transparent
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
      - FontSize=14
      - FontWeight=Normal
      - Foreground:=<SolidColorBrush Color="{ThemeResource SystemBaseHighColor}" />
  - target: // ------------------------------ Windows 11 Start Menu SideBySide Layout ------------------------------
    styles:
      - //
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > Grid > ScrollViewer#ScrollViewer
    styles:
      - 'ScrollViewer.VerticalScrollMode={{IsSideBySideLayoutEnabled == `` ? 0 : {{StartHeight == StartMaxHeightValue ? 0 : 1}}}}'
      - Height=Auto
      - VerticalAlignment=3
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > Grid > ScrollViewer#ScrollViewer > ScrollContentPresenter#ScrollContentPresenter
    styles:
      - Height=Auto
      - VerticalAlignment=3
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > Grid > ScrollViewer#ScrollViewer > ScrollContentPresenter#ScrollContentPresenter > Grid
    styles:
      - Height=Auto
      - VerticalAlignment=3
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > Grid > ScrollViewer#ScrollViewer > ScrollContentPresenter#ScrollContentPresenter > Grid > ContentPresenter#ZoomedInPresenter
    styles:
      - Height=Auto
      - VerticalAlignment=3
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > Grid > ScrollViewer#ScrollViewer > ScrollContentPresenter#ScrollContentPresenter > Grid > ContentPresenter#ZoomedInPresenter > GridView#AllAppsGrid
    styles:
      - Height=Auto
      - VerticalAlignment=3
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > Grid > ScrollViewer#ScrollViewer > ScrollContentPresenter#ScrollContentPresenter > Grid > ContentPresenter#ZoomedInPresenter > GridView#AllAppsGrid > Border
    styles:
      - Height=Auto
      - VerticalAlignment=3
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > Grid > ScrollViewer#ScrollViewer > ScrollContentPresenter#ScrollContentPresenter > Grid > ContentPresenter#ZoomedInPresenter > GridView#AllAppsGrid > Border > Grid#SideBySidePinnedWrapper
    styles:
      - ColumnDefinitions:=<ColumnDefinitionCollection><ColumnDefinition Width="*"/></ColumnDefinitionCollection>
      - RowDefinitions:=<RowDefinitionCollection><RowDefinition Height="Auto"/><RowDefinition Height="Auto"/></RowDefinitionCollection>
      - Tag=1
      - Tag=>IsSideBySideLayoutEnabled
      - Height=Auto
      - VerticalAlignment=3
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > Grid > ScrollViewer#ScrollViewer > ScrollContentPresenter#ScrollContentPresenter > Grid > ContentPresenter#ZoomedInPresenter > GridView#AllAppsGrid > Border > Grid#SideBySidePinnedWrapper > ScrollViewer#SideBySidePinnedScrollViewer
    styles:
      - Padding=0
      - Grid.Row=0
      - Grid.RowSpan=1
      - ScrollViewer.VerticalScrollMode=0
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > Grid > ScrollViewer#ScrollViewer > ScrollContentPresenter#ScrollContentPresenter > Grid > ContentPresenter#ZoomedInPresenter > GridView#AllAppsGrid > Border > Grid#SideBySidePinnedWrapper > ScrollViewer#ScrollViewer
    styles:
      - Margin=0,12,0,0
      - Padding=0
      - MaxHeight=302
      - MinHeight=48
      - Height=Auto
      - VerticalAlignment=3
      - Grid.Row=1
      - Grid.RowSpan=1
      - Grid.Column=0
      - IsVerticalScrollChainingEnabled=False
      - IsHorizontalScrollChainingEnabled=False
      - VerticalOffset=>ValueOfScrolledAllAppsInSideBySide
      - ActualHeight=>AllAppsHeightInSideBySide
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > Grid > ScrollViewer#ScrollViewer > ScrollContentPresenter#ScrollContentPresenter > Grid > ContentPresenter#ZoomedInPresenter > GridView#AllAppsGrid > Border > Grid#SideBySidePinnedWrapper > ScrollViewer#ScrollViewer > Border#Root > Grid > Grid > Windows.UI.Xaml.Controls.Primitives.ScrollBar#VerticalScrollBar
    styles:
      - Visibility=1
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > Grid > ScrollViewer#ScrollViewer > ScrollContentPresenter#ScrollContentPresenter > Grid > ContentPresenter#ZoomedInPresenter > GridView#AllAppsGrid > Border > Grid#SideBySidePinnedWrapper > ScrollViewer#SideBySidePinnedScrollViewer
    styles:
      - Grid.Column=0
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > Grid > ScrollViewer#ScrollViewer > ScrollContentPresenter#ScrollContentPresenter > Grid > ContentPresenter#ZoomedInPresenter > GridView#AllAppsGrid > Border > Grid#SideBySidePinnedWrapper > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter
    styles:
      - Background:=$NativeAcrylic2
      - BorderBrush:=$TaskbarBorderStroke
      - BorderThickness=1
      - CornerRadius=8
      - Visibility={{AllAppsVisibility}}
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Grid#SideBySidePinnedWrapper > * > Grid#AllListHeading
    styles:
      - Margin=0,-192,0,-1
      - Padding=9,202,9,9
      - Background:=<AcrylicBrush x:Key="AcrylicBackgroundFillColorBaseBrush" BackgroundSource="Backdrop" TintColor="{ThemeResource SystemChromeAutoColor}" TintOpacity="0" TintLuminosityOpacity="0.70"   FallbackColor="{ThemeResource SystemChromeMediumColor}"/>
      - BorderBrush:=<AcrylicBrush x:Key="AcrylicBackgroundFillColorBaseBrush" BackgroundSource="Backdrop" TintColor="#000000" TintOpacity="0.15" TintLuminosityOpacity="0.15"   FallbackColor="{ThemeResource SystemChromeMediumColor}"/>
      - BorderThickness=0,0,0,1
      - CornerRadius=0
      - VerticalAlignment=3
      - Height=Auto
      - Visibility=>AllAppsVisibility
      - RenderTransform:=<TranslateTransform X="0" Y="{{ValueOfScrolledAllAppsInSideBySide}}" />
      - RenderTransformOrigin=0.5,0.5
      - Canvas.ZIndex=99
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Grid#SideBySidePinnedWrapper > * > Grid#AllListHeading > TextBlock#AllListHeadingText
    styles:
      - Margin=8,0,0,0
      - VerticalAlignment=1
      - FontWeight=Normal
      - FontSize=14
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Grid#SideBySidePinnedWrapper > * > Grid#AllListHeading > Microsoft.UI.Xaml.Controls.DropDownButton#ViewSelectionButton
    styles:
      - Margin=0
      - HorizontalAlignment=2
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > Grid#SideBySidePinnedWrapper > * > Grid#AllListHeading > Microsoft.UI.Xaml.Controls.DropDownButton#ViewSelectionButton > Grid#RootGrid@CommonStates
    styles:
      - Background:=transparent
      - Background@Normal:=$NormalBtn
      - Background@PointerOver:=$PointerOverBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush:=$ButtonBorderAlt
      - BorderBrush@Disabled:=transparent
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > Grid > ScrollViewer#ScrollViewer > ScrollContentPresenter#ScrollContentPresenter > Grid > ContentPresenter#ZoomedInPresenter > GridView#AllAppsGrid > Border > Grid#SideBySidePinnedWrapper > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid
    styles:
      - Margin=0,0,0,-72
      - 'GroupPadding=8,{{$IsAllAppsCompacted == 1 ? 0 : 4}},8,{{$IsAllAppsCompacted == 1 ? 72 : 64}}'
      - MaximumRowsOrColumns=9999
      - ActualHeight=>AllAppsListHeight
      - Background:=<SolidColorBrush Color="{ThemeResource SystemChromeAutoOverlayColor}" />
      - BorderBrushProtected:=transparent
      - BorderThicknessProtected=0,0,0,0
      - CornerRadiusProtected=0,0,0,0
      - Visibility={{AllAppsVisibility}}
      - Canvas.ZIndex=-99
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > Grid > ScrollViewer#ScrollViewer > ScrollContentPresenter#ScrollContentPresenter > Grid > ContentPresenter#ZoomedInPresenter > GridView#AllAppsGrid > Border > Grid#SideBySidePinnedWrapper > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid > GridViewHeaderItem
    styles:
      - 'Margin=0,{{$IsAllAppsCompacted == 1 ? 8 : 0}},0,{{$IsAllAppsCompacted == 1 ? 0 : 8}}'
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > Grid > ScrollViewer#ScrollViewer > ScrollContentPresenter#ScrollContentPresenter > Grid > ContentPresenter#ZoomedInPresenter > GridView#AllAppsGrid > Border > Grid#SideBySidePinnedWrapper > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid > GridViewItem
    styles:
      - 'Margin=0,{{$IsAllAppsCompacted == 1 ? 8 : 0}},0,{{$IsAllAppsCompacted == 1 ? 0 : 8}}'
  - target: StartMenu.StartHome > Grid#PageRoot > SemanticZoom#TopLevelRoot > * > GridView#AllAppsGrid > * > Grid#SideBySidePinnedWrapper > * > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid > GridViewHeaderItem > Border > ContentPresenter#ContentPresenter > Button#Header > Border#Border@CommonStates
    styles:
      - Background@Disabled:=transparent
      - Background@Normal:=transparent
      - Background@PointerOver:=$NormalBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush@Disabled:=transparent
      - BorderBrush@Normal:=transparent
      - BorderBrush@PointerOver:=$ButtonBorderAlt
      - BorderBrush@Pressed:=$ButtonBorderAlt
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
  - target: // ------------------------------ Windows 11 Search Menu (xaml part) ------------------------------
    styles:
      - //
  - target: Cortana.UI.Views.TaskbarSearchPage > Grid#RootGrid@SearchBoxLocationStates > Grid#OuterBorderGrid > Grid#BorderGrid > Border#LayerBorder
    styles:
      - Margin=0,48,0,0
      - BorderBrush:=#19000000
      - BorderThickness=0,1,0,0
      - CornerRadius=0
      - Visibility@SearchBoxOnBottomWithoutQFMargin=1
      - Visibility@SearchBoxOnTopForTaskbarOnTop=1
  - target: Cortana.UI.Views.TaskbarSearchPage > Grid#RootGrid@SearchBoxLocationStates > Grid#OuterBorderGrid > Grid#BorderGrid > Border#AppBorder
    styles:
      - Background:=$NativeAcrylic2
      - BorderBrush:=$TaskbarBorderStroke
      - Background@SearchBoxOnBottomWithoutQFMargin:=$FlyoutBackground
      - Background@SearchBoxOnTopForTaskbarOnTop:=$FlyoutBackground
      - BorderBrush@SearchBoxOnBottomWithoutQFMargin:=$FlyoutBorderStroke
      - BorderBrush@SearchBoxOnTopForTaskbarOnTop:=$FlyoutBorderStroke
  - target: Cortana.UI.Views.TaskbarSearchPage > Grid#RootGrid > Grid#OuterBorderGrid > Grid#BorderGrid > Border#dropshadow
    styles:
      - Canvas.ZIndex=-99
      - Visibility=1
  - target: Cortana.UI.Views.TaskbarSearchPage > Grid#RootGrid
    styles:
      - Padding=13,13,13,0
  - target: Cortana.UI.Views.TaskbarSearchPage > Grid#RootGrid > Border#TaskbarMargin
    styles:
      - Height=13
  - target: Cortana.UI.Views.TaskbarSearchPage > Grid#RootGrid@SearchBoxLocationStates > Border#TaskbarSearchBackground
    styles:
      - Visibility=1
  - target: Cortana.UI.Views.TaskbarSearchPage > Grid#RootGrid@SearchBoxLocationStates > Cortana.UI.Views.RichSearchBoxControl#SearchBoxControl
    styles:
      - Height=32
      - Margin=9
      - Margin@SearchBoxOnBottomWithoutQFMargin=0,8
      - Width@SearchBoxOnBottomWithoutQFMargin=220
      - HorizontalAlignment@SearchBoxOnBottomWithoutQFMargin=0
      - Margin@SearchBoxOnTopForTaskbarOnTop=0,8
      - Width@SearchBoxOnTopForTaskbarOnTop=220
      - HorizontalAlignment@SearchBoxOnTopForTaskbarOnTop=0
  - target: Cortana.UI.Views.TaskbarSearchPage > Grid#RootGrid@SearchBoxInputStates > Cortana.UI.Views.RichSearchBoxControl#SearchBoxControl > Grid#RootGrid > Cortana.UI.Views.CortanaRichSearchBox#SearchTextBox > Grid
    styles:
      - Background:=transparent
      - //
      - BorderBrush:=$AccentColor1
      - BorderBrush@NoFocus:=transparent
      - BorderBrush@SearchBoxHover:=transparent
      - BorderBrush@NoFocus_SearchBoxCustomTheme:=transparent
      - BorderBrush@SearchBoxHover_SearchBoxCustomTheme:=transparent
      - BorderBrush@FindInStartNoFocus:=transparent
      - BorderBrush@FindInStartSearchBoxHover:=transparent
      - BorderBrush@FindInStartNoFocus_SearchBoxCustomTheme:=transparent
      - BorderBrush@FindInStartSearchBoxHover_SearchBoxCustomTheme:=transparent
      - BorderBrush@SearchBoxOnTaskbarNoFocus_SearchBoxCustomTheme:=transparent
      - BorderBrush@SearchBoxOnTaskbarHover_SearchBoxCustomTheme:=transparent
      - BorderBrush@SearchBoxOnTaskbarNoFocusWave2:=transparent
      - BorderBrush@SearchBoxOnTaskbarHoverWave2:=transparent
      - //
      - BorderThickness=0,0,0,2
      - CornerRadius=4
      - BackgroundSizing=0
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - Visibility=0
      - Opacity=1
      - Canvas.ZIndex=99
      - Padding=0,0,0,-2
  - target: Cortana.UI.Views.TaskbarSearchPage > Grid#RootGrid@SearchBoxInputStates > Cortana.UI.Views.RichSearchBoxControl#SearchBoxControl > Grid#RootGrid > Cortana.UI.Views.CortanaRichSearchBox#SearchTextBox > Grid > Border#BorderElement
    styles:
      - Background@ActiveInput:=$Chrome
      - Background@NoFocus:=$NormalBtn
      - Background@SearchBoxHover:=$PointerOverBtn
      - Background@ActiveInput_SearchBoxCustomTheme:=$Chrome
      - Background@NoFocus_SearchBoxCustomTheme:=$NormalBtn
      - Background@SearchBoxHover_SearchBoxCustomTheme:=$PointerOverBtn
      - Background@FindInStartNoFocus:=$NormalBtn
      - Background@FindInStartSearchBoxHover:=$PointerOverBtn
      - Background@FindInStartNoFocus_SearchBoxCustomTheme:=$NormalBtn
      - Background@FindInStartSearchBoxHover_SearchBoxCustomTheme:=$PointerOverBtn
      - Background@SearchBoxOnTaskbarNoFocus_SearchBoxCustomTheme:=$NormalBtn
      - Background@SearchBoxOnTaskbarHover_SearchBoxCustomTheme:=$PointerOverBtn
      - Background@SearchBoxOnTaskbarFocused_SearchBoxCustomTheme:=$Chrome
      - Background@SearchBoxOnTaskbarNoFocusWave2:=$NormalBtn
      - Background@SearchBoxOnTaskbarHoverWave2:=$PointerOverBtn
      - Background@SearchBoxOnTaskbarFocusedWave2:=$Chrome
      - //
      - BorderBrush:=$ButtonBorderAlt
      - BorderThickness=1
      - CornerRadius=4
      - BackgroundSizing=0
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
  - target: Cortana.UI.Views.TaskbarSearchPage > Grid#RootGrid > Cortana.UI.Views.RichSearchBoxControl#SearchBoxControl > Grid#RootGrid > Cortana.UI.Views.CortanaRichSearchBox#SearchTextBox > Grid > TextBlock#PlaceholderTextContentPresenter
    styles:
      - Text=Search
      - Margin=-8,0,0,0
  - target: Cortana.UI.Views.TaskbarSearchPage > Grid#RootGrid > Cortana.UI.Views.RichSearchBoxControl#SearchBoxControl > Grid#RootGrid > FontIcon#SearchBoxOnTaskbarSearchGlyph
    styles:
      - Visibility=0
      - Margin=12,0,0,0
      - Glyph=
      - FontSize=14
  - target: Cortana.UI.Views.TaskbarSearchPage > Grid#RootGrid > Cortana.UI.Views.RichSearchBoxControl#SearchBoxControl > Grid#RootGrid > Microsoft.UI.Xaml.Controls.AnimatedIcon#SearchIconPlayer
    styles:
      - Visibility=1
  - target: Cortana.UI.Views.TaskbarSearchPage > Grid#RootGrid > Cortana.UI.Views.RichSearchBoxControl#SearchBoxControl > Grid#RootGrid > Cortana.UI.Views.CortanaRichSearchBox#SearchTextBox > Grid > ScrollViewer#ContentElement > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter
    styles:
      - Margin=36,1,0,-1
  - target: Cortana.UI.Views.TaskbarSearchPage > Grid#RootGrid > Cortana.UI.Views.RichSearchBoxControl#SearchBoxControl > Grid#RootGrid > Cortana.UI.Views.CortanaRichSearchBox#SearchTextBox > Grid > ScrollViewer#ContentElement > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > Windows.UI.Xaml.Internal.TextBoxView > Rectangle
    styles:
      - Visibility=>SearchTypingAvailability
  - target: // ------------------------------ Windows 11 New Search Menu ------------------------------
    styles:
      - //
  - target: RunUX.SystemComposerControl > * > ContentPresenter, RunUX.SystemComposerControl > * > Grid, RunUX.SystemComposerControl > * > Border
    styles:
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
  - target: ScrollViewer > ScrollContentPresenter > Border > RunUX.SystemComposerControl > Microsoft.UI.Xaml.Controls.Grid#RootGrid > Microsoft.UI.Xaml.Controls.Grid#ClippingAnchor
    styles:
      - Padding=12
      - Margin=$NewSearchPositionMargin
      - Width=$NewSearchWidth
      - Height=Auto
      - HorizontalAlignment=$NewSearchHorizontalPlacement
      - VerticalAlignment=$NewSearchVerticalPlacement
      - CornerRadius=0
  - target: Microsoft.UI.Xaml.Controls.Border#SearchStylerOutline
    styles:
      - BorderBrush:=$TaskbarBorderStrokeAlt
      - BorderThickness=1
      - CornerRadius=8
      - BackgroundSizing=1
      - Width=Auto
      - Height=Auto
      - HorizontalAlignment=3
      - VerticalAlignment=3
  - target: Microsoft.UI.Xaml.Controls.Grid#AcrylicAnchor
    styles:
      - CornerRadius=8
      - Margin=1
      - Background:=$NativeAcrylic1
  - target: RunUX.PaletteComposer#PaletteComposerInstance
    styles:
      - MaxHeight=Infinity
      - MinHeight=0
      - MaxWidth=Infinity
      - MinWidth=0
      - Width=Auto
      - Height=Auto
      - HorizontalAlignment=3
      - VerticalAlignment=3
  - target: Microsoft.UI.Xaml.Controls.Grid#BackPlate
    styles:
      - MaxHeight=Infinity
      - MinHeight=0
      - MaxWidth=Infinity
      - MinWidth=0
      - Width=Auto
      - Height=Auto
      - HorizontalAlignment=3
      - VerticalAlignment=3
      - Padding=8
      - Margin=0
      - Background:=transparent
      - RowDefinitions:=<RowDefinitionCollection><RowDefinition Height="Auto"/><RowDefinition Height="Auto"/><RowDefinition Height="Auto"/><RowDefinition Height="Auto"/><RowDefinition Height="Auto"/></RowDefinitionCollection>
      - CornerRadius=8
  - target: Microsoft.UI.Xaml.Controls.Grid#Composer
    styles:
      - Height=Auto
      - Width=Auto
      - VerticalAlignment=1
      - HorizontalAlignment=3
      - Background:=transparent
      - BorderBrush:=transparent
      - BorderThickness=0
      - CornerRadius=0
      - MinHeight=0
      - Padding=0
      - Margin=0,0,0,-50
      - Grid.Row=1
      - Grid.RowSpan=1
  - target: RunUX.ContainingTextBox#Entry > * > Microsoft.UI.Xaml.Controls.TextBlock#PlaceholderTextContentPresenter
    styles:
      - Margin=0
  - target: RunUX.ContainingTextBox#Entry
    styles:
      - Height=Auto
      - Width=Auto
      - VerticalAlignment=1
      - HorizontalAlignment=3
      - MinHeight=32
      - Padding=34,4,38,4
      - Margin=0
      - VerticalContentAlignment=1
  - target: Microsoft.UI.Xaml.Controls.FontIcon#CompactSearchGlyph
    styles:
      - Visibility=0
      - Opacity=1
      - FontSize=14
      - Foreground:=<SolidColorBrush Color="{ThemeResource SystemBaseHighColor}" />
      - Glyph=
      - Margin=12,0,8,0
  - target: RunUX.RichTitlePresenter#ActiveRichTitlePresenter
    styles:
      - Height=Auto
      - Width=Auto
      - VerticalAlignment=1
      - HorizontalAlignment=3
      - MinHeight=32
      - Padding=0
      - Margin=0
      - Height=Auto
      - Width=Auto
  - target: Microsoft.UI.Xaml.Controls.Grid#Composer > * > Microsoft.UI.Xaml.Controls.Grid@CommonStates
    styles:
      - Background@Normal:=transparent
      - Background@PointerOver:=transparent
      - Background@Pressed:=transparent
      - Background@Focused:=transparent
      - BorderBrush@Normal:=transparent
      - BorderBrush@PointerOver:=<SolidColorBrush Color="#FFFFFF" Opacity="0.2" />
      - BorderBrush@Pressed:=<SolidColorBrush Color="#FFFFFF" Opacity="0.1" />
      - BorderBrush@Focused:=$AccentColor1
      - BorderThickness@Normal=0,0,0,0
      - BorderThickness@PointerOver=0,0,0,0
      - BorderThickness@Pressed=0,0,0,1
      - BorderThickness@Focused=0,0,0,2
      - CornerRadius=4
      - Padding@Normal=0,0,0,0
      - Padding@PointerOver=0,0,0,0
      - Padding@Pressed=0,0,0,-1
      - Padding@Focused=0,0,0,-2
      - Margin=0
  - target: Microsoft.UI.Xaml.Controls.Grid#Composer > * > Microsoft.UI.Xaml.Controls.Grid@CommonStates > Microsoft.UI.Xaml.Controls.Border#BorderElement
    styles:
      - Visibility=0
      - Background@Normal:=$NormalBtn
      - Background@PointerOver:=$PointerOverBtn
      - Background@Pressed:=$PressedBtn
      - Background@Focused:=$Chrome
      - BorderBrush@Normal:=$ButtonBorderAlt
      - BorderBrush@PointerOver:=$ButtonBorderAlt
      - BorderBrush@Pressed:=$ButtonBorderAlt
      - BorderBrush@Focused:=$ButtonBorderAlt
      - BorderThickness=1
      - CornerRadius=4
      - Padding=0
      - Margin=0
  - target: Microsoft.UI.Xaml.Controls.Grid#ComposerCommandBar
    styles:
      - Margin=0
      - Padding=0
      - Height=Auto
      - Width=Auto
      - VerticalAlignment=1
      - HorizontalAlignment=3
      - Grid.Row=1
      - Grid.RowSpan=1
  - target: Microsoft.UI.Xaml.Controls.Grid#ComposerCommandBar > StackPanel
    styles:
      - Margin=0
      - Padding=0
      - Spacing=0
  - target: Microsoft.UI.Xaml.Controls.Grid#ComposerCommandBar > * > Microsoft.UI.Xaml.Controls.Button#PrimaryCommandButton
    styles:
      - Margin=19,0,-19,0
      - Padding=0
      - Height=Auto
      - Width=Auto
      - VerticalAlignment=1
      - HorizontalAlignment=1
      - Foreground:=<SolidColorBrush Color="{ThemeResource SystemBaseHighColor}" />
  - target: Microsoft.UI.Xaml.Controls.Grid#ComposerCommandBar > * > Microsoft.UI.Xaml.Controls.Button#PrimaryCommandButton > Microsoft.UI.Xaml.Controls.ContentPresenter#ContentPresenter@CommonStates
    styles:
      - Margin=0
      - Padding=0
      - Height=24
      - Width=26
      - VerticalAlignment=1
      - HorizontalAlignment=1
      - Background@Normal:=transparent
      - Background@PointerOver:=$NormalBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush@Normal:=$ButtonBorderAlt
      - BorderBrush@PointerOver:=$ButtonBorderAlt
      - BorderBrush@Pressed:=$ButtonBorderAlt
      - BorderThickness=0
      - CornerRadius=4
      - Foreground:=<SolidColorBrush Color="{ThemeResource SystemBaseHighColor}" />
      - Content:=<FontIcon FontFamily="Segoe Fluent Icons" FontSize="14" Glyph="&#xE8A7;" />
  - target: Microsoft.UI.Xaml.Controls.Border#NavigationBar
    styles:
      - Margin=-8,9,-8,-8
      - Padding=8,8,8,8
      - BorderBrush:=#19000000
      - BorderThickness=0,1,0,0
      - Height=Auto
      - Width=Auto
      - VerticalAlignment=1
      - HorizontalAlignment=3
      - Grid.Row=3
      - Grid.RowSpan=1
  - target: Microsoft.UI.Xaml.Controls.Border#NavigationBar > Microsoft.UI.Xaml.Controls.Grid > Microsoft.UI.Xaml.Controls.Button#NavigationBackButton > Microsoft.UI.Xaml.Controls.ContentPresenter#ContentPresenter@CommonStates
    styles:
      - Background@Normal:=transparent
      - Background@PointerOver:=$NormalBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush@Normal:=transparent
      - BorderBrush@PointerOver:=$ButtonBorderAlt
      - BorderBrush@Pressed:=$ButtonBorderAlt
      - BorderThickness=1
      - CornerRadius=4
      - BackgroundSizing=0
  - target: Microsoft.UI.Xaml.Controls.Border#NavigationBar > Microsoft.UI.Xaml.Controls.Grid > Microsoft.UI.Xaml.Controls.StackPanel
    styles:
      - Margin=0
      - Padding=0
      - Grid.Column=0
      - Grid.ColumnSpan=4
      - Height=Auto
      - Width=Auto
      - VerticalAlignment=1
      - HorizontalAlignment=1
  - target: Microsoft.UI.Xaml.Controls.Border#NavigationBar > Microsoft.UI.Xaml.Controls.Grid > Microsoft.UI.Xaml.Controls.StackPanel > Microsoft.UI.Xaml.Controls.TextBlock#NavigationTitleText
    styles:
      - VerticalAlignment=1
      - HorizontalAlignment=1
      - FontWeight=Normal
  - target: Microsoft.UI.Xaml.Controls.Border#NavigationBar > Microsoft.UI.Xaml.Controls.Grid > Microsoft.UI.Xaml.Controls.StackPanel > Microsoft.UI.Xaml.Controls.TextBlock#NavigationSubtitleText
    styles:
      - VerticalAlignment=1
      - HorizontalAlignment=1
      - FontWeight=Normal
  - target: Microsoft.UI.Xaml.Controls.Grid#CategoryEmptyState
    styles:
      - Margin=-8,8,-8,-9
      - Padding=16,15,16,15
      - Background:=<SolidColorBrush Color="{ThemeResource SystemChromeAutoOverlayColor}" />
      - BorderBrush:=#19000000
      - BorderThickness=0,1,0,0
      - BackgroundSizing=0
      - Grid.Row=2
      - Grid.RowSpan=1
  - target: Microsoft.UI.Xaml.Controls.Grid#CategoryEmptyState > Microsoft.UI.Xaml.Controls.TextBlock#CategoryEmptyStateMessage
    styles:
      - HorizontalAlignment=1
      - VerticalAlignment=1
  - target: RunUX.ResultsHeightPresenter#ResultsHeightPresenter > RunUX.ResultsListView#ResultsList > Microsoft.UI.Xaml.Controls.Border
    styles:
      - Background:=<SolidColorBrush Color="{ThemeResource SystemChromeAutoOverlayColor}" />
      - BorderBrush:=#19000000
      - BorderThickness=0,1,0,0
      - CornerRadius=0
      - Margin=-8,8,-7,-16
      - Padding=0,1,-1,8
  - target: RunUX.ResultsHeightPresenter#ResultsHeightPresenter
    styles:
      - Grid.Row=2
      - Grid.RowSpan=1
  - target: RunUX.ResultsHeightPresenter#ResultsHeightPresenter > RunUX.ResultsListView#ResultsList > * > Microsoft.UI.Xaml.Controls.ItemsPresenter > Microsoft.UI.Xaml.Controls.StackPanel
    styles:
      - Padding=8,0,15,10
      - Spacing=0
  - target: RunUX.ResultsHeightPresenter#ResultsHeightPresenter > RunUX.ResultsListView#ResultsList > * > Microsoft.UI.Xaml.Controls.ItemsPresenter > Microsoft.UI.Xaml.Controls.StackPanel > Microsoft.UI.Xaml.Controls.ListViewItem
    styles:
      - Margin=0,8,0,0
      - CornerRadius=4
  - target: RunUX.ResultsHeightPresenter#ResultsHeightPresenter > RunUX.ResultsListView#ResultsList > * > Microsoft.UI.Xaml.Controls.Grid@CommonStates > Microsoft.UI.Xaml.Controls.Grid#ItemHeaderGrid
    styles:
      - Background@Normal:=transparent
      - Background@PointerOver:=$NormalBtn
      - Background@Pressed:=$PressedBtn
      - Background@Selected:=$NormalBtn
      - Background@PointerOverSelected:=$PointerOverBtn
      - Background@PressedSelected:=$PressedBtn
      - BorderBrush:=$ButtonBorderAlt
      - BorderBrush@Normal:=transparent
      - BorderThickness=1
      - CornerRadius=4
      - BackgroundSizing=0
      - Padding=12,2,12,2
  - target: RunUX.ResultsHeightPresenter#ResultsHeightPresenter > RunUX.ResultsListView#ResultsList > * > Microsoft.UI.Xaml.Controls.Grid#ItemHeaderGrid > Microsoft.UI.Xaml.Controls.StackPanel > * > Microsoft.UI.Xaml.Controls.ContentPresenter#ContentPresenter@CommonStates
    styles:
      - Background@Normal:=transparent
      - Background@PointerOver:=$NormalBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush@Normal:=transparent
      - BorderBrush@PointerOver:=$ButtonBorderAlt
      - BorderBrush@Pressed:=$ButtonBorderAlt
      - BorderThickness=1
      - CornerRadius=4
      - BackgroundSizing=0
  - target: RunUX.ComposerStatusControl#ComposerStatusControl
    styles:
      - Height=Auto
      - Width=Auto
      - VerticalAlignment=3
      - HorizontalAlignment=3
      - Background:=transparent
      - BorderBrush:=transparent
      - BorderThickness=0
      - CornerRadius=0
      - Padding=0
      - Margin=0
      - Grid.Row=3
      - Grid.RowSpan=2
      - Visibility=1
  - target: Grid#ItemHeaderGrid
    styles:
      - CornerRadius=4
  - target: Grid#Composer
    styles:
      - CornerRadius=4
  - target: RunUX.ContainingTextBox#Entry
    styles:
      - CornerRadius=4
  - target: Grid#BackPlate
    styles:
      - CornerRadius=8
  - target: Border#HighContrastBackgroundFix
    styles:
      - CornerRadius=8
  - target: Grid#AcrylicAnchor
    styles:
      - CornerRadius=8
  - target: // ------------------------------ Windows 10 Start Menu ------------------------------
    styles:
      - //
  - target: ScrollViewer#MenuFlyoutPresenterScrollViewer > Border > Grid > ScrollContentPresenter > ItemsPresenter > StackPanel
    styles:
      - FlowDirection=0
      - ChildrenTransitions:=<TransitionCollection><EntranceThemeTransition IsStaggeringEnabled="True" FromHorizontalOffset="0" FromVerticalOffset="-50" /></TransitionCollection>
  - target: JumpViewUI.SystemItemListView#SystemItemList > StackPanel
    styles:
      - ChildrenTransitions:=<TransitionCollection><EntranceThemeTransition IsStaggeringEnabled="True" FromHorizontalOffset="0" FromVerticalOffset="-50" /></TransitionCollection>
  - target: Canvas
    styles:
      - ActualHeight=>CanvasHeight
      - ActualWidth=>CanvasWidth
  - target: Canvas > StartUI.StartSizingFrame > StartUI.StartSizingFramePanel > ContentPresenter > Frame > ContentPresenter > StartUI.SplitViewFrame > Grid#RootGrid > Border#FallbackFullBleedBackground
    styles:
      - Visibility=1
  - target: Canvas > StartUI.StartSizingFrame > StartUI.StartSizingFramePanel > ContentPresenter > Frame > ContentPresenter > StartUI.SplitViewFrame > Grid#RootGrid > Border#FullBleedBackground
    styles:
      - Visibility=1
  - target: Canvas > StartUI.StartSizingFrame > StartUI.StartSizingFramePanel > ContentPresenter > Frame > ContentPresenter > StartUI.SplitViewFrame > Grid#RootGrid > Border#BackgroundColorOverlay
    styles:
      - Visibility=1
  - target: Canvas > StartUI.StartSizingFrame > StartUI.StartSizingFramePanel@DropShadowStates > ContentPresenter > Frame > ContentPresenter > StartUI.SplitViewFrame > Grid#RootGrid > Border#AcrylicBorder
    styles:
      - Visibility=0
      - Background:=$NativeAcrylic2
      - BorderBrush:=$TaskbarBorderStroke
      - BorderThickness=1
      - BorderThickness@DropShadowCollapsed=0
      - CornerRadius=8
      - CornerRadius@DropShadowCollapsed=0
  - target: Canvas > StartUI.StartSizingFrame > StartUI.StartSizingFramePanel@DropShadowStates > Image#DropShadow
    styles:
      - Margin=-12
      - NineGrid=12
      - Canvas.ZIndex=-99
      - Visibility=0
      - Visibility@DropShadowCollapsed=1
  - target: Canvas > StartUI.StartSizingFrame > StartUI.StartSizingFramePanel@DropShadowStates
    styles:
      - Margin=12
      - Margin@DropShadowCollapsed=0
  - target: Canvas > StartUI.StartSizingFrame > StartUI.StartSizingFramePanel > ContentPresenter > Frame > ContentPresenter > StartUI.SplitViewFrame > Grid#RootGrid > SplitView#RootContent > Grid > Grid#ContentRoot > Border > Grid#ContentPaneGrid > StartUI.AllAppsPane#AllAppsPanel > SemanticZoom#ZoomControl > Grid > ScrollViewer#ScrollViewer > ScrollContentPresenter#ScrollContentPresenter > Grid > ContentPresenter#ZoomedInPresenter > StartUI.AllAppsGridListView#AppsList
    styles:
      - Padding=0,0,0,0
  - target: Windows.UI.Xaml.Controls.Primitives.ListViewItemPresenter#contentPresenter@CommonStates > StartUI.TileViewControl > Grid#MainGrid
    styles:
      - CornerRadius=4
  - target: Windows.UI.Xaml.Controls.Primitives.ListViewItemPresenter#contentPresenter@CommonStates > StartUI.TileViewControl > Grid#MainGrid > Border#Background
    styles:
      - Background@Normal:=$NormalBtn
      - Background@PointerOver:=$PointerOverBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush:=$ButtonBorderAlt
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
  - target: Windows.UI.Xaml.Controls.Primitives.ListViewItemPresenter
    styles:
      - PointerOverBackground:=transparent
      - PressedBackground:=transparent
      - RevealBorderBrush:=Transparent
      - RevealBackground:=transparent
      - RevealBackgroundShowsAboveContent=False
      - RevealBorderThickness=0
  - target: Grid
    styles:
      - PointerOverBackground:=transparent
      - PressedBackground:=transparent
      - RevealBorderBrush:=Transparent
      - RevealBackground:=transparent
      - RevealBackgroundShowsAboveContent=False
      - RevealBorderThickness=0
  - target: Button
    styles:
      - PointerOverBackground:=transparent
      - PressedBackground:=transparent
      - RevealBorderBrush:=Transparent
      - RevealBackground:=transparent
      - RevealBackgroundShowsAboveContent=False
      - RevealBorderThickness=0
  - target: StartUI.AllAppsGridListViewItem > Windows.UI.Xaml.Controls.Primitives.ListViewItemPresenter
    styles:
      - Width=Auto
      - MinWidth=0
      - HorizontalAlignment=3
  - target: StartUI.AllAppsGridListView#AppsList > * > Button#Header > Border#Border@CommonStates
    styles:
      - Background@Normal:=transparent
      - Background@PointerOver:=$NormalBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush@PointerOver:=$ButtonBorderAlt
      - BorderBrush@Pressed:=$ButtonBorderAlt
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
      - Padding=12,8
  - target: StartUI.AllAppsGridListView#AppsList > * > Button#Header
    styles:
      - Margin=0,0,0,0
  - target: StartUI.AllAppsGridListView#AppsList > * > Button#Header > Border#Border@CommonStates > TextBlock
    styles:
      - HorizontalAlignment=Left
      - VerticalAlignment=1
      - FontSize=14
  - target: StartUI.AllAppsGridListView#AppsList > * > Windows.UI.Xaml.Controls.Primitives.ListViewItemPresenter@CommonStates > Grid
    styles:
      - Background@Normal:=transparent
      - Background@PointerOver:=$NormalBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush@PointerOver:=$ButtonBorderAlt
      - BorderBrush@Pressed:=$ButtonBorderAlt
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
      - Padding=3,-1
      - Margin=0
  - target: StartUI.NavigationPaneBadgeView > Grid
    styles:
      - Margin=0,-16,0,16
  - target: StartUI.NavigationPaneBadgeView > Grid > Rectangle
    styles:
      - Fill:=$AccentColor1
      - Stroke:=transparent
      - StrokeThickness=0
  - target: StartUI.NavigationPaneBadgeView#Badge > Grid > TextBlock
    styles:
      - Foreground:=<SolidColorBrush Color="{ThemeResource SystemAltHighColor}" />
      - FontFamily=Segoe UI Variable
  - target: StartUI.AllAppsPane#AllAppsPanel > SemanticZoom#ZoomControl > Grid > ScrollViewer#ScrollViewer > ScrollContentPresenter#ScrollContentPresenter > Grid > ContentPresenter#ZoomedOutPresenter
    styles:
      - Background:=transparent
      - BorderBrush:=transparent
      - BorderThickness=0
      - CornerRadius=0
  - target: StartUI.AllAppsPane#AllAppsPanel > * > ListView#ZoomAppsList > * > Windows.UI.Xaml.Controls.Primitives.ListViewItemPresenter@CommonStates > Border
    styles:
      - Background@Normal:=transparent
      - Background@PointerOver:=$NormalBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush@PointerOver:=$ButtonBorderAlt
      - BorderBrush@Pressed:=$ButtonBorderAlt
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
  - target: StartUI.AllAppsPane#AllAppsPanel > * > ListView#ZoomAppsList > * > Windows.UI.Xaml.Controls.Primitives.ListViewItemPresenter@CommonStates > Viewbox
    styles:
      - HorizontalAlignment=3
      - VerticalAlignment=3
      - Width=48
      - Height=48
  - target: StartUI.AllAppsPane#AllAppsPanel > * > ListView#ZoomAppsList > * > Windows.UI.Xaml.Controls.Primitives.ListViewItemPresenter@CommonStates > Viewbox > Border
    styles:
      - Background@Normal:=transparent
      - Background@PointerOver:=$NormalBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush@PointerOver:=$ButtonBorderAlt
      - BorderBrush@Pressed:=$ButtonBorderAlt
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
      - HorizontalAlignment=3
      - VerticalAlignment=3
      - Width=48
      - Height=48
  - target: StartUI.AllAppsPane#AllAppsPanel > * > ListView#ZoomAppsList > * > Windows.UI.Xaml.Controls.Primitives.ListViewItemPresenter@CommonStates > Viewbox > Border > TextBlock
    styles:
      - HorizontalAlignment=1
      - VerticalAlignment=1
      - Margin=0
  - target: StartUI.NavigationPaneButton
    styles:
      - Height=40
  - target: StartUI.NavigationPaneButton > ContentPresenter@CommonStates
    styles:
      - Background@Normal:=transparent
      - Background@PointerOver:=$NormalBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush:=$ButtonBorderAlt
      - BorderBrush@Normal:=transparent
      - BorderBrush@Disabled:=transparent
      - BorderThickness=0
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
      - Height=Auto
      - Margin=4,0,4,4
      - Padding=-4,0
  - target: StartUI.ExpandCollapseButton
    styles:
      - Margin=0
      - Height=44
      - AccessKey=C
      - IsAccessKeyScope=True
  - target: StartUI.ExpandCollapseButton > ContentPresenter@CommonStates
    styles:
      - Background@Normal:=transparent
      - Background@PointerOver:=$NormalBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush:=$ButtonBorderAlt
      - BorderBrush@Normal:=transparent
      - BorderBrush@Disabled:=transparent
      - BorderThickness=0
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
      - Height=Auto
      - Margin=4,4,4,4
      - Padding=-4,0
      - HorizontalAlignment=Left
      - Width=40
  - target: StartUI.ExpandCollapseButton#NavigationPaneHamburgerButton > ContentPresenter#LayoutRoot > StartUI.NavigationPaneItemPanel > TextBlock
    styles:
      - FontWeight=Normal
      - Text=Start Menu
      - Visibility=1
  - target: FontIcon#Glyph[Glyph=]
    styles:
      - Glyph=
  - target: StartUI.ViewSelectionListView#NavigationPaneViewSelectionListView > * > StartUI.NavigationPaneItemPanel > FontIcon#Glyph
    styles:
      - Foreground:=<SolidColorBrush Color="{ThemeResource SystemBaseHighColor}" />
  - target: StartUI.ViewSelectionListView#NavigationPaneViewSelectionListView > * > StartUI.NavigationPaneItemPanel > TextBlock
    styles:
      - Foreground:=<SolidColorBrush Color="{ThemeResource SystemBaseHighColor}" />
  - target: StartUI.ViewSelectionListView#NavigationPaneViewSelectionListView > * > ListViewItem
    styles:
      - Height=40
  - target: StartUI.ViewSelectionListView#NavigationPaneViewSelectionListView > * > Grid#RootPanel
    styles:
      - Margin=0,0,0,0
  - target: StartUI.ViewSelectionListView#NavigationPaneViewSelectionListView > * > Grid#RootPanel@CommonStates > ContentPresenter
    styles:
      - Background@Normal:=transparent
      - Background@PointerOver:=$NormalBtn
      - Background@Pressed:=$PressedBtn
      - Background@Selected:=$NormalBtn
      - Background@PointerOverSelected:=$PointerOverBtn
      - Background@PressedSelected:=$PressedBtn
      - BorderBrush:=$ButtonBorderAlt
      - BorderBrush@Normal:=transparent
      - BorderBrush@Disabled:=transparent
      - BorderThickness=0
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
      - Height=Auto
      - Margin=4,0,4,4
      - Padding=-4,0
  - target: StartUI.ViewSelectionListView#NavigationPaneViewSelectionListView > * > Grid#RootPanel@CommonStates > Rectangle#SelectionRectangle
    styles:
      - Fill:=$AccentColor1
      - RadiusX=1.5
      - RadiusY=1.5
      - Height=16
      - Width=3
      - VerticalAlignment=1
      - Margin=4,-2,-4,2
      - Visibility=1
      - Visibility@Selected=0
      - Visibility@PointerOverSelected=0
      - Visibility@PressedSelected=0
      - Opacity=1
      - Canvas.ZIndex=99
  - target: StartUI.AppListView#NavigationPanePlacesListView > * > ListViewItem
    styles:
      - Height=40
  - target: StartUI.AppListView#NavigationPanePlacesListView > * > Grid@CommonStates > ContentPresenter
    styles:
      - Background@Normal:=transparent
      - Background@PointerOver:=$NormalBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush:=$ButtonBorderAlt
      - BorderBrush@Normal:=transparent
      - BorderBrush@Disabled:=transparent
      - BorderThickness=0
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
      - Height=Auto
      - Margin=4,0,4,4
      - Padding=-4,0
  - target: ProgressBar#ProgressBar > Grid > Border#DeterminateRoot
    styles:
      - CornerRadius=2
      - Margin=0,1
  - target: ProgressBar#ProgressBar > Grid > Border#DeterminateRoot > Rectangle#ProgressBarIndicator
    styles:
      - Fill:=$AccentColor1
      - RadiusX=3
      - RadiusY=3
      - Margin=0,-1
  - target: FontIcon
    styles:
      - FontFamily=Segoe Fluent Icons
  - target: StartUI.StartSizingFrame > StartUI.StartSizingFramePanel@DropShadowStates > * > SplitView#RootContent
    styles:
      - DisplayMode=2
      - DisplayMode@DropShadowCollapsed=3
      - LightDismissOverlayMode=0
      - CompactPaneLength=48
      - OpenPaneLength=200
  - target: StartUI.StartSizingFrame > StartUI.StartSizingFramePanel@DropShadowStates > * > SplitView#RootContent > Grid > Grid#PaneRoot > * > StartUI.NavigationPaneGrid#RootPanel > Border#BackgroundElement
    styles:
      - Background:=$FlyoutBackground
      - BorderBrush:=$FlyoutBorderStroke
      - Background@DropShadowCollapsed:=transparent
      - BorderBrush@DropShadowCollapsed:=transparent
      - BorderThickness=1
      - BorderThickness@DropShadowCollapsed=0,1,1,1
      - CornerRadius=8
      - CornerRadius@DropShadowCollapsed=0,8,8,0
      - BackgroundSizing=1
      - Visibility=0
  - target: StartUI.NavigationPaneGrid#RootPanel > Image#DropShadow
    styles:
      - Margin=-12
      - NineGrid=12,12,12,12
      - Canvas.ZIndex=-99
      - Visibility=1
  - target: SplitView#RootContent > Grid > Grid#PaneRoot
    styles:
      - Margin=0
      - Padding=0
  - target: SplitView#RootContent > Grid > Grid#ContentRoot > Border > Grid#ContentPaneGrid
    styles:
      - Margin=0
  - target: StartUI.SplitViewFrame > Grid#RootGrid > SplitView#RootContent > Grid > Grid#ContentRoot
    styles:
      - Background:=<SolidColorBrush Color="{ThemeResource SystemChromeAutoOverlayColor}" />
      - BorderBrush:=#19000000
      - BorderThickness=1,0,0,0
      - Margin=-1,0,0,0
      - Padding=0,0,0,0
  - target: StartUI.AllAppsPane#AllAppsPanel
    styles:
      - MinWidth=260
  - target: Canvas > StartUI.StartSizingFrame > StartUI.StartSizingFramePanel@ScreenPosition > * > SplitView#RootContent
    styles:
      - FlowDirection=0
      - FlowDirection@TopRight=1
  - target: Canvas > StartUI.StartSizingFrame > StartUI.StartSizingFramePanel@ScreenPosition > * > StartUI.AllAppsPane#AllAppsPanel
    styles:
      - FlowDirection@TopRight=0
      - Margin=12,0,0,0
      - Margin@TopRight=0,0,12,0
  - target: Canvas > StartUI.StartSizingFrame > StartUI.StartSizingFramePanel@ScreenPosition > * > Border#GridPane
    styles:
      - ActualWidth=>TilesPaneWidth
      - 'Margin={{TilesPaneWidth > 0 ? 10 : 0 }},0,0,0'
      - FlowDirection@TopRight=0
      - 'Margin@TopRight=0,0,{{TilesPaneWidth > 0 ? 10 : 0 }},0'
  - target: StartUI.NavigationPaneView#NavigationPane
    styles:
      - UserAccountPictureWidthAndHeight=24
  - target: StartUI.UserTileView#UserTile > StartUI.NavigationPaneButton#UserTileButton > ContentPresenter#LayoutRoot > StartUI.NavigationPaneItemPanel > TextBlock#UserTileNameText
    styles:
      - Visibility=0
      - FontFamily=Segoe UI Variable
      - HorizontalAlignment=Left
      - Width=Auto
  - target: StartUI.GroupHeaderControl#header > Grid#MainGrid > Rectangle#BackgroundElement
    styles:
      - Visibility=1
  - target: StartUI.GroupHeaderControl#header > Grid#MainGrid@InteractionStates > Grid#ContentFrame
    styles:
      - Background@InteractionState_Edit:=$NormalBtn
      - Background@InteractionState_FullscreenEdit:=$NormalBtn
      - Background@InteractionState_Rest:=transparent
      - Background@InteractionState_ManageMode:=$NormalBtn
      - Background@InteractionState_Pressed:=$PressedBtn
      - Background@InteractionState_FullscreenPressed:=$PressedBtn
      - Background@InteractionState_Drag:=$NormalBtn
      - Background@InteractionState_FullscreenDrag:=$NormalBtn
      - CornerRadius=4
      - BorderBrush:=#19000000
      - BorderBrush@InteractionState_Rest:=transparent
      - BorderThickness=1
      - Padding=-1
  - target: StartUI.GroupHeaderControl#header > Grid#MainGrid > Grid#ContentFrame > Border#NameTextBlockHost > TextBlock#NameTextBlock
    styles:
      - FontFamily=Segoe UI Variable
      - FontSize=14
      - FontWeight=SemiBold
      - Margin=8,0,0,0
  - target: Canvas > StartUI.StartSizingFrame > StartUI.StartSizingFramePanel@DropShadowStates > * > TextBox > Grid > Border#BackgroundElement
    styles:
      - Background:=transparent
      - BorderThickness=0
      - CornerRadius=0
  - target: Canvas > StartUI.StartSizingFrame > StartUI.StartSizingFramePanel@DropShadowStates > * > TextBox
    styles:
      - FontFamily=Segoe UI Variable
      - FontSize=12
      - FontWeight=Normal
  - target: Canvas > StartUI.StartSizingFrame > StartUI.StartSizingFramePanel@DropShadowStates > * > ScrollViewer#ContentElement
    styles:
      - FontSize=14
      - FontWeight=SemiBold
      - Foreground:=<SolidColorBrush Color="{ThemeResource SystemBaseHighColor}" />
      - Margin=7,0,0,7
      - FontFamily=Segoe UI Variable
      - Margin@DropShadowCollapsed=2,0,0,0
  - target: Windows.UI.Xaml.Controls.Primitives.ListViewItemPresenter@CommonStates > StackPanel
    styles:
      - Background@Normal:=$NormalBtn
      - Background@PointerOver:=$PointerOverBtn
      - Background@Pressed:=$PressedBtn
      - Background@Selected:=$NormalBtn
      - Background@PointerOverSelected:=$PointerOverBtn
      - Background@PressedSelected:=$PressedBtn
      - BorderBrush:=$ButtonBorderAlt
      - BorderBrush@Disabled:=transparent
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
      - Padding=4,4,4,4
      - Width=Auto
      - HorizontalAlignment=Left
      - Height=24
  - target: TextBlock#ExpandCollapseButtonText
    styles:
      - FontSize=12
      - VerticalAlignment=1
  - target: Windows.UI.Xaml.Controls.Primitives.ListViewItemPresenter#Root > Grid > TextBlock#FolderGlyph
    styles:
      - FontSize=12
      - VerticalAlignment=1
      - Margin=0,0,9,0
  - target: Windows.UI.Xaml.Controls.Primitives.ListViewItemPresenter#Root > StackPanel > TextBlock#FolderGlyph
    styles:
      - FontSize=10
      - VerticalAlignment=1
      - Margin=4,0,4,0
  - target: Canvas > StartUI.StartSizingFrame
    styles:
      - Canvas.Top=>SMFullScreen
  - target: TextBlock#Badge
    styles:
      - VerticalAlignment=Top
      - HorizontalAlignment=Right
      - Grid.Column=0
      - Grid.ColumnSpan=3
      - FontSize=12
      - Margin=0,5,1,0
  - target: StartUI.TileViewControl[AutomationProperties.Name=Phone Link] > * > Border#SmallLogo
    styles:
      - Visibility={{(TilesBadgeVisibility - 1) * -1}}
      - Opacity=1
      - Background:=$AccentColor1
      - CornerRadius=8
      - Height=16
      - Width={{TilesBadgeWidth * 1.5}}
      - HorizontalAlignment=Right
      - VerticalAlignment=Top
      - Margin=0,6,-2,0
      - Grid.Column=3
  - target: StartUI.TileViewControl[AutomationProperties.Name=Phone Link] > * > TextBlock#Badge
    styles:
      - Margin=0,5,1,0
      - FontSize=12
      - FontFamily=Segoe UI Variable
      - FontWeight=SemiBold
      - Foreground:=<SolidColorBrush Color="{ThemeResource SystemAltHighColor}" />
      - HorizontalAlignment=Right
      - VerticalAlignment=Top
      - Tag=1
      - Tag=>TilesBadgeVisibility
      - ActualWidth=>TilesBadgeWidth
  - target: ToolTip > ContentPresenter
    styles:
      - 'Transitions:=<TransitionCollection><ContentThemeTransition VerticalOffset="60" /></TransitionCollection> '
      - CornerRadius=4
      - BorderBrush:=$FlyoutBorderStroke
      - BorderThickness=1,1,1,1
      - Background:=$FlyoutBackground
      - BackgroundSizing=0
  - target: MenuFlyoutPresenter
    styles:
      - Width=Auto
      - MinWidth=0
      - Background:=$FlyoutBackgroundAlt
      - BorderBrush:=$FlyoutBorderStrokeAlt
      - BorderThickness=1
      - CornerRadius=8
  - target: MenuFlyoutPresenter > Border
    styles:
      - BorderBrush:=$FlyoutBorderStrokeAlt
      - BorderThickness=1
      - CornerRadius=8
  - target: MenuFlyoutItem > Grid > TextBlock
    styles:
      - FontSize=14
      - FontFamily=Segoe UI Variable
  - target: Grid#GridForContextMenuInvoke_MustHave_No_Columns_Or_Rows > Grid > TextBlock
    styles:
      - FontSize=14
      - FontFamily=Segoe UI Variable
  - target: MenuFlyoutItem
    styles:
      - FontFamily=Segoe UI Variable
      - FontSize=14
  - target: MenuFlyoutSubItem
    styles:
      - FontFamily=Segoe UI Variable
      - FontSize=14
      - MinHeight=30
  - target: ToggleMenuFlyoutItem
    styles:
      - FontFamily=Segoe UI Variable
      - FontSize=14
      - MinHeight=30
  - target: MenuFlyoutItem > Grid@CommonStates
    styles:
      - Padding=12,0,12,0
      - Margin=4,4,4,0
      - MinHeight=28
      - Width=Auto
      - MinWidth=160
      - HorizontalAlignment=3
      - Background:=$NormalBtn
      - Background@Normal:=transparent
      - Background@Disabled:=transparent
      - Background@Pressed:=$PressedBtn
      - BorderBrush:=transparent
      - BorderThickness=0
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
  - target: MenuFlyoutSubItem > Grid@CommonStates
    styles:
      - Padding=12,0,12,0
      - Margin=4,4,4,0
      - MinHeight=28
      - Width=Auto
      - MinWidth=160
      - HorizontalAlignment=3
      - Background:=$NormalBtn
      - Background@Normal:=transparent
      - Background@Disabled:=transparent
      - Background@Pressed:=$PressedBtn
      - BorderBrush:=transparent
      - BorderThickness=0
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
  - target: ToggleMenuFlyoutItem > Grid@CommonStates
    styles:
      - Padding=12,0,12,0
      - Margin=4,4,4,0
      - MinHeight=28
      - Width=Auto
      - MinWidth=160
      - HorizontalAlignment=3
      - Background:=$NormalBtn
      - Background@Normal:=transparent
      - Background@Disabled:=transparent
      - Background@Pressed:=$PressedBtn
      - BorderBrush:=transparent
      - BorderThickness=0
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
  - target: ScrollViewer#MenuFlyoutPresenterScrollViewer > Border > Grid > ScrollContentPresenter > ItemsPresenter > * > ListView > Grid > Border
    styles:
      - Background:=transparent
      - Opacity=1
  - target: ScrollViewer#MenuFlyoutPresenterScrollViewer > Border > Grid > ScrollContentPresenter > ItemsPresenter > * > ListView > Grid
    styles:
      - Background:=transparent
      - Opacity=1
  - target: ScrollViewer#MenuFlyoutPresenterScrollViewer > Border > Grid > ScrollContentPresenter > ItemsPresenter > ItemsStackPanel
    styles:
      - Margin=0
      - Padding=0
  - target: ScrollViewer#MenuFlyoutPresenterScrollViewer > Border > Grid > ScrollContentPresenter > ItemsPresenter
    styles:
      - Margin=2,2,2,6
      - Padding=0
  - target: ScrollViewer#MenuFlyoutPresenterScrollViewer > Border > Grid > ScrollContentPresenter
    styles:
      - Margin=0
      - Padding=0
  - target: ScrollViewer#MenuFlyoutPresenterScrollViewer > Border > Grid
    styles:
      - Margin=0
      - Padding=0
  - target: ScrollViewer#MenuFlyoutPresenterScrollViewer > Border
    styles:
      - Margin=0
      - Padding=0
  - target: ScrollViewer#MenuFlyoutPresenterScrollViewer
    styles:
      - Margin=0
      - Padding=0
  - target: ToggleMenuFlyoutItem > Grid > Grid > FontIcon
    styles:
      - Glyph:=&#xE73E;
  - target: JumpViewUI.ControlHostMenuFlyoutPresenter
    styles:
      - Background:=$FlyoutBackground
      - BorderBrush:=$TaskbarBorderStroke
      - BorderThickness=1
      - CornerRadius=8
  - target: JumpViewUI.JumpListListViewItem
    styles:
      - CornerRadius=4
      - Height=28
      - Margin=4,4,4,0
      - Background:=transparent
  - target: JumpViewUI.JumpListListViewItem > Grid@CommonStates
    styles:
      - Padding=0,0,0,0
      - Margin=0,0
      - MinHeight=28
      - Width=Auto
      - MinWidth=0
      - HorizontalAlignment=3
      - Background:=transparent
      - Background@PointerOver:=$NormalBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush:=transparent
      - BorderThickness=0
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
  - target: JumpViewUI.ItemNotFoundFlyoutControl > StackPanel > TextBlock
    styles:
      - FontFamily=Segoe UI Variable
      - FontSize=14
  - target: JumpViewUI.ItemNotFoundFlyoutControl > * > TextBlock
    styles:
      - FontFamily=$fontFamily
  - target: JumpViewUI.JumpListCategoryHeaderControl > Grid > TextBlock#HeadingTextBlock
    styles:
      - Margin=0,0,0,0
      - FontFamily=Segoe UI Variable
  - target: JumpViewUI.JumpListCategoryHeaderControl > Grid
    styles:
      - Height=Auto
      - Margin=8,6,0,6
  - target: MenuFlyoutSeparator
    styles:
      - Background:=transparent
      - Padding=2,6,2,2
  - target: MenuFlyoutSeparator > Rectangle
    styles:
      - Fill:=$FlyoutBorderStrokeAlt
      - Opacity=1
  - target: TextBlock#HeadingTextBlock
    styles:
      - Margin=8,2,8,2
  - target: Button#PinButton
    styles:
      - Width=48
  - target: Button#PinButton > Grid@CommonStates > Border
    styles:
      - Background:=transparent
      - Background@PointerOver:=$NormalBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush:=<SolidColorBrush Color="{ThemeResource SystemBaseHighColor}" Opacity="0.1" />
      - BorderThickness=1,0,0,0
      - CornerRadius=0,4,4,0
  - target: Button#PinButton > Grid@CommonStates > Rectangle
    styles:
      - Fill:=$FloatBorderAlt
      - Opacity=0
      - HorizontalAlignment=Left
      - VerticalAlignment=3
      - MaxWidth=1
      - MinWidth=1
      - Width=Auto
      - Height=Auto
  - target: Button#ShareButton
    styles:
      - Width=48
  - target: Button#ShareButton > Grid@CommonStates > Border
    styles:
      - Background:=transparent
      - Background@PointerOver:=$NormalBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush:=<SolidColorBrush Color="{ThemeResource SystemBaseHighColor}" Opacity="0.1" />
      - BorderThickness=1,0,0,0
      - CornerRadius=0
  - target: Button#ShareButton > Grid@CommonStates > Rectangle
    styles:
      - Fill:=$FloatBorderAlt
      - Opacity=0
      - HorizontalAlignment=Left
      - VerticalAlignment=3
      - MaxWidth=1
      - MinWidth=1
      - Width=Auto
      - Height=Auto
  - target: FlyoutPresenter
    styles:
      - Background:=$FlyoutBackground
      - BorderBrush:=transparent
      - BorderThickness=0
      - CornerRadius=8
  - target: ComboBoxItem > Grid@CommonStates
    styles:
      - Background:=transparent
      - BorderBrush:=transparent
      - BorderThickness=0
      - CornerRadius=0
      - PointerOverBackground:=transparent
      - PressedBackground:=transparent
      - RevealBorderBrush:=Transparent
      - RevealBackground:=transparent
      - RevealBackgroundShowsAboveContent=False
      - RevealBorderThickness=0
  - target: ComboBox > Grid@CommonStates > Border#Background
    styles:
      - Background@Normal:=$NormalBtn
      - Background@PointerOver:=$PointerOverBtn
      - Background@Pressed:=$PressedBtn
      - Background@Selected:=$NormalBtn
      - Background@PointerOverSelected:=$PointerOverBtn
      - Background@PressedSelected:=$PressedBtn
      - BorderBrush:=$ButtonBorderAlt
      - BorderBrush@Disabled:=transparent
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
  - target: Button#ShutdownReasonButton
    styles:
      - MinWidth=0
      - HorizontalAlignment=Right
      - Width=Auto
      - Height=32
  - target: Button#ShutdownReasonButton > ContentPresenter@CommonStates
    styles:
      - Background@Normal:=$NormalBtn
      - Background@PointerOver:=$PointerOverBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush:=$ButtonBorderAlt
      - BorderBrush@Disabled:=transparent
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
  - target: Canvas > Border#PopupBorder
    styles:
      - Background:=$FlyoutBackground
      - BorderBrush:=$FlyoutBorderStroke
      - BorderThickness=0
      - CornerRadius=8
  - target: Windows.UI.Xaml.Controls.Primitives.CarouselPanel
    styles:
      - Margin=0,-4,0,0
  - target: ComboBoxItem > Grid#LayoutRoot@CommonStates
    styles:
      - Padding=0,0,0,0
      - Margin=4,4,4,0
      - MinHeight=28
      - Width=Auto
      - MinWidth=160
      - HorizontalAlignment=3
      - Background:=transparent
      - Background@PointerOver:=$NormalBtn
      - Background@Pressed:=$PressedBtn
      - Background@Selected:=$NormalBtn
      - Background@SelectedUnfocused:=$NormalBtn
      - Background@SelectedPointerOver:=$PointerOverBtn
      - Background@SelectedPressed:=$PressedBtn
      - BorderBrush:=transparent
      - BorderThickness=0
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
  - target: ComboBoxItem > Grid#LayoutRoot > Rectangle#Pill
    styles:
      - Fill:=$AccentColor1
      - RadiusX=1.5
      - RadiusY=1.5
      - Width=3
  - target: ComboBoxItem > Grid#LayoutRoot > ContentPresenter#ContentPresenter
    styles:
      - Background:=transparent
      - BorderBrush:=transparent
      - BorderThickness=1
      - CornerRadius=0
  - target: Windows.UI.Xaml.Controls.Primitives.ScrollBar
    styles:
      - Margin=1
  - target: Windows.UI.Xaml.Controls.Primitives.ScrollBar > Grid > Grid > Rectangle
    styles:
      - Fill:=<AcrylicBrush TintColor="{ThemeResource SystemChromeMediumColor}" TintOpacity="0.5" />
      - RadiusX=4
      - RadiusY=4
  - target: Windows.UI.Xaml.Controls.Primitives.ScrollBar#VerticalScrollBar > Grid#Root@ConsciousStates > * > Rectangle#ThumbVisual
    styles:
      - Fill:=<SolidColorBrush Color="{ThemeResource SystemBaseHighColor}" Opacity="0.5" />
      - RadiusX=3
      - RadiusY=3
      - Width=6
      - Width@Collapsed=2
      - RadiusX@Collapsed=1
      - RadiusY@Collapsed=1
      - Width@CollapsedWithoutAnimation=2
      - RadiusX@CollapsedWithoutAnimation=1
      - RadiusY@CollapsedWithoutAnimation=1
  - target: Windows.UI.Xaml.Controls.Primitives.RepeatButton > Grid#Root
    styles:
      - Background:=transparent
  - target: Windows.UI.Xaml.Controls.Primitives.RepeatButton > Grid#Root > FontIcon#Arrow[Glyph=]
    styles:
      - Glyph=
      - Foreground:=<SolidColorBrush Color="{ThemeResource SystemBaseHighColor}" Opacity="0.5" />
  - target: Windows.UI.Xaml.Controls.Primitives.RepeatButton > Grid#Root > FontIcon#Arrow[Glyph=]
    styles:
      - Glyph=
      - Foreground:=<SolidColorBrush Color="{ThemeResource SystemBaseHighColor}" Opacity="0.5" />
  - target: Canvas > StartUI.StartSizingFrame > StartUI.StartSizingFramePanel@ScreenPosition > * > TextBox > Grid > Button#DeleteButton > Grid > Border > TextBlock#GlyphElement
    styles:
      - Foreground:=<SolidColorBrush Color="{ThemeResource SystemBaseHighColor}" />
  - target: Canvas > StartUI.StartSizingFrame > StartUI.StartSizingFramePanel@ScreenPosition > * > TextBox > Grid > Button#DeleteButton > Grid@CommonStates > Border
    styles:
      - Background:=transparent
      - Background@PointerOver:=$NormalBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush:=transparent
      - BorderThickness=0
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
  - target: Canvas > StartUI.StartSizingFrame > StartUI.StartSizingFramePanel@ScreenPosition > * > TextBox > Grid > Button#DeleteButton
    styles:
      - MaxHeight=24
      - MaxWidth=24
      - MinHeight=24
      - MinWidth=24
  - target: Border#UninstallFlyoutPresenterBorder
    styles:
      - Background:=$NativeAcrylic3
      - BorderBrush:=$TaskbarBorderStroke
      - BorderThickness=1
      - CornerRadius=8
  - target: StartUI.UninstallFlyoutControl
    styles:
      - Margin=20
  - target: StartUI.UninstallFlyoutControl > StackPanel
    styles:
      - Background:=<SolidColorBrush Color="{ThemeResource SystemChromeAutoOverlayColor}" />
      - BorderBrush:=#19000000
      - BorderThickness=0,0,0,1
      - Margin=-31,-30,-31,34
      - Padding=31,22,31,-20
      - MaxWidth=300
  - target: StartUI.UninstallFlyoutControl > StackPanel > TextBlock
    styles:
      - FontFamily=Segoe UI Variable
      - FontSize=14
      - FontWeight=Normal
      - Text=This app and its related information will be removed
  - target: StartUI.UninstallFlyoutControl > StackPanel > Button#UninstallButton
    styles:
      - Margin=14,28,-14,-28
      - Width=128
      - Height=32
  - target: StartUI.UninstallFlyoutControl > StackPanel > Button#UninstallButton > Grid@CommonStates
    styles:
      - Background:=transparent
      - BorderBrush:=transparent
      - BorderThickness=0
      - CornerRadius=0
  - target: StartUI.UninstallFlyoutControl > StackPanel > Button#UninstallButton > Grid@CommonStates > ContentPresenter
    styles:
      - Background@Normal:=$NormalBtn
      - Background@PointerOver:=$PointerOverBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush:=$ButtonBorderAlt
      - BorderBrush@Disabled:=transparent
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
      - FontFamily=Segoe UI Variable
      - FontSize=14
      - FontWeight=Normal
  - target: JumpViewUI.ItemNotFoundFlyoutControl
    styles:
      - Margin=-2,-2,-2,-6
  - target: JumpViewUI.ItemNotFoundFlyoutControl > StackPanel
    styles:
      - Background:=$NativeAcrylic3
      - BorderBrush:=transparent
      - BorderThickness=1
      - CornerRadius=8
      - Padding=-1
      - Margin=0
  - target: JumpViewUI.ItemNotFoundFlyoutControl > StackPanel > TextBlock
    styles:
      - FontFamily=Segoe UI Variable
      - FontSize=14
      - FontWeight=Normal
  - target: JumpViewUI.ItemNotFoundFlyoutControl > * > StackPanel[2]
    styles:
      - Background:=<SolidColorBrush Color="{ThemeResource SystemChromeAutoOverlayColor}" />
      - BorderBrush:=#19000000
      - BorderThickness=0,0,0,1
      - HorizontalAlignment=3
      - Width=Auto
      - MaxWidth=400
      - Padding=16,100,16,16
      - Margin=0,-100,0,0
  - target: JumpViewUI.ItemNotFoundFlyoutControl > * > StackPanel[2] > Grid
    styles:
      - HorizontalAlignment=1
      - Width=Auto
  - target: JumpViewUI.ItemNotFoundFlyoutControl > * > StackPanel[2] > TextBlock
    styles:
      - HorizontalAlignment=3
      - Width=Auto
      - FontFamily=Segoe UI Variable
      - FontSize=14
      - FontWeight=Normal
  - target: JumpViewUI.ItemNotFoundFlyoutControl > * > StackPanel[3]
    styles:
      - HorizontalAlignment=1
      - Width=Auto
      - Padding=0,12,0,14
      - Margin=0
  - target: Button#DeleteButton
    styles:
      - HorizontalAlignment=1
      - Width=152
      - Height=32
      - Margin=0,0,6,0
  - target: Button#CancelButton
    styles:
      - HorizontalAlignment=1
      - Width=152
      - Height=32
      - Margin=6,0,0,0
  - target: Button#DeleteButton > Grid@CommonStates
    styles:
      - Background:=transparent
      - BorderBrush:=transparent
      - BorderThickness=0
      - CornerRadius=0
  - target: Button#CancelButton > Grid@CommonStates
    styles:
      - Background:=transparent
      - BorderBrush:=transparent
      - BorderThickness=0
      - CornerRadius=0
  - target: Button#DeleteButton > Grid@CommonStates > ContentPresenter
    styles:
      - Background@Normal:=$NormalBtn
      - Background@PointerOver:=$PointerOverBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush:=$ButtonBorderAlt
      - BorderBrush@Disabled:=transparent
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
  - target: Button#CancelButton > Grid@CommonStates > ContentPresenter
    styles:
      - Background:=transparent
      - Background@Normal:=$AccentColor1
      - Background@PointerOver:=$AccentColor3
      - Background@Pressed:=$AccentColor2
      - BorderBrush:=transparent
      - BorderBrush@Normal:=$AccentColor1
      - BorderBrush@PointerOver:=$AccentColor3
      - BorderBrush@Pressed:=$AccentColor2
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
  - target: Button#DeleteButton > Grid@CommonStates > ContentPresenter > TextBlock
    styles:
      - FontFamily=Segoe UI Variable
      - FontSize=14
      - FontWeight=Normal
  - target: Button#CancelButton > Grid@CommonStates > ContentPresenter > TextBlock
    styles:
      - FontFamily=Segoe UI Variable
      - FontSize=14
      - FontWeight=Normal
      - Foreground:=<SolidColorBrush Color="{ThemeResource SystemAltHighColor}" />
  - target: StartUI.TileViewControl > Grid#MainGrid > Grid#BadgeGrid > TextBlock#DisplayName
    styles:
      - MaxLines=1
      - TextTrimming=1
      - TextWrapping=2
      - HorizontalAlignment=1
      - Margin=4,0,4,4
  - target: // ------------------------------ Windows 11 Lock Screen ------------------------------
    styles:
      - //
  - target: LockApp.MainPage > * > StackPanel#TimeAndDatePanel > TextBlock#Date
    styles:
      - Margin=0,32,0,-32
      - FontSize=60
      - FontFamily=Segoe UI
      - FontWeight=SemiBold
      - Foreground:=<WindhawkBlur BlurAmount="20" TintColor="{ThemeResource SystemBaseHighColor}" TintOpacity="0" TintLuminosityOpacity="0.5" />
  - target: LockApp.MainPage > * > StackPanel#TimeAndDatePanel > StackPanel#TimePanel > TextBlock#Time
    styles:
      - Margin=0,32,0,-32
      - FontSize=400
      - FontFamily=Segoe UI
      - FontWeight=SemiBold
      - Foreground:=<WindhawkBlur BlurAmount="20" TintColor="{ThemeResource SystemBaseHighColor}" TintOpacity="0" TintLuminosityOpacity="0.5" />
  - target: LockApp.MainPage > * > TextBlock#SpeedBumpText
    styles:
      - TextAlignment=Left
  - target: LockApp.MainPage > * > TextBlock#SecureGestureIcon
    styles:
      - Visibility=Collapsed
  - target: LockApp.MainPage > * > TextBlock#SecureGestureText
    styles:
      - TextAlignment=Left
  - target: LockApp.MainPage > * > Grid#HotspotContainer
    styles:
      - Visibility=Collapsed
  - target: LockApp.MainPage > * > Grid#LockScreenTextContent > Grid
    styles:
      - VerticalAlignment:=
      - RowDefinitions:=
  - target: LockApp.MainPage > * > Grid#WidgetCanvasPanel
    styles:
      - Margin=36,0,-36,12
      - Padding=0
  - target: LockApp.MainPage > * > StackPanel#WidgetsContainer
    styles:
      - HorizontalAlignment=1
      - VerticalAlignment=2
      - Margin=0
      - Padding=0
  - target: LockApp.MainPage > * > StackPanel#WidgetGroupPanel
    styles:
      - Margin=0
      - Padding=0
  - target: LockApp.MainPage > * > Grid#WidgetFrameGrid
    styles:
      - Background:=$FlyoutBackground
      - BorderBrush:=$FlyoutBorderStroke
      - BorderThickness=1
      - CornerRadius=8
  - target: LockApp.MainPage > * > ContentPresenter#WidgetContent
    styles:
      - Background=Transparent
  - target: LockApp.MainPage > * > Border#WidgetBorder
    styles:
      - BorderBrush=$FlyoutBorderStroke
      - BorderThickness=10
  - target: LockApp.MainPage > * > StackPanel#WidgetGroupPanel > ContentPresenter > LockCanvas.LockCanvasWidgetFrame > Grid > Border
    styles:
      - BorderThickness=0
  - target: LockApp.MainPage > * > Grid#MediaControlsContainer
    styles:
      - Height=Auto
      - Width=Auto
      - HorizontalAlignment=0
      - VerticalAlignment=0
      - Margin=0,0,0,0
      - MaxWidth=Infinity
      - MaxHeight=Infinity
      - MinWidth=0
      - MinHeight=0
      - Canvas.ZIndex=99
  - target: LockApp.MainPage > * > Grid#MediaTransportControls
    styles:
      - Background:=transparent
      - BorderBrush=transparent
      - BorderThickness=0
      - CornerRadius=0
      - MaxWidth=Infinity
      - MaxHeight=Infinity
      - MinWidth=0
      - MinHeight=0
      - HorizontalAlignment=0
      - VerticalAlignment=0
      - Width=Auto
      - Height=32
      - Padding=4,0
  - target: LockApp.MainPage > * > Grid#ThumbnailImageArea
    styles:
      - Width=Auto
      - Height=Auto
      - MinWidth=24
      - MinHeight=24
      - MaxWidth=48
      - MaxHeight=24
      - Margin=0,0,8,0
      - CornerRadius=4
  - target: LockApp.MainPage > * > Grid#ThumbnailImageArea > Border
    styles:
      - CornerRadius=4
  - target: LockApp.MainPage > * > Grid#MediaTransportControls > StackPanel
    styles:
      - VerticalAlignment=1
      - Margin=0,0,4,0
      - Orientation=Horizontal
      - Spacing=0
  - target: LockApp.MainPage > * > Grid#MediaTransportControls > StackPanel > TextBlock
    styles:
      - TextAlignment=Left
      - FontSize=14
      - FontWeight=Normal
      - FontFamily=Segoe UI Variable
  - target: LockApp.MainPage > * > Grid#MediaTransportControls > StackPanel > TextBlock[1]
    styles:
      - Margin=0,0,0,0
      - Foreground=#FFFFFF
      - TextWrapping=2
      - MaxLines=1
  - target: LockApp.MainPage > * > Grid#MediaTransportControls > StackPanel > TextBlock[2]
    styles:
      - Margin=4,0,0,0
      - Foreground=#BBFFFFFF
      - TextWrapping=2
      - MaxLines=1
  - target: LockApp.MainPage > * > Grid#MediaTransportControls > ListView
    styles:
      - HorizontalAlignment=3
      - VerticalAlignment=1
      - Grid.Column=3
      - Height=Auto
      - Width=Auto
      - Margin=0,0,0,0
  - target: LockApp.MainPage > * > Grid#MediaTransportControls > ListView > * > StackPanel
    styles:
      - Margin=0,0,0,0
      - Spacing=4
  - target: LockApp.MainPage > * > Windows.UI.Xaml.Controls.Primitives.RepeatButton#PreviousButton
    styles:
      - Margin=0,0,0,0
  - target: LockApp.MainPage > * > Windows.UI.Xaml.Controls.Primitives.RepeatButton#PreviousButton > ContentPresenter#ContentPresenter@CommonStates > TextBlock
    styles:
      - Foreground@Normal=#FFFFFF
      - Foreground@PointerOver=#FFFFFF
      - Text=
      - FontSize=14
  - target: LockApp.MainPage > * > Button#PlayPauseButton
    styles:
      - Margin=0,0,0,0
  - target: LockApp.MainPage > * > Button#PlayPauseButton > ContentPresenter#ContentPresenter@CommonStates > TextBlock
    styles:
      - Foreground@Normal=#FFFFFF
      - Foreground@PointerOver=#FFFFFF
      - FontSize=14
  - target: LockApp.MainPage > * > Windows.UI.Xaml.Controls.Primitives.RepeatButton#NextButton
    styles:
      - Margin=0,0,0,0
  - target: LockApp.MainPage > * > Windows.UI.Xaml.Controls.Primitives.RepeatButton#NextButton > ContentPresenter#ContentPresenter@CommonStates > TextBlock
    styles:
      - Foreground@Normal=#FFFFFF
      - Foreground@PointerOver=#FFFFFF
      - Text=
      - FontSize=14
  - target: LockApp.MainPage > * > Windows.UI.Xaml.Controls.Primitives.RepeatButton#PreviousButton > ContentPresenter#ContentPresenter@CommonStates
    styles:
      - Background@Disabled:=transparent
      - Background@Normal:=transparent
      - Background@PointerOver:=$NormalBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush@Disabled:=transparent
      - BorderBrush@Normal:=transparent
      - BorderBrush@PointerOver:=$ButtonBorderAlt
      - BorderBrush@Pressed:=$ButtonBorderAlt
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
      - Width=24
      - Height=24
      - Padding=0
  - target: LockApp.MainPage > * > Button#PlayPauseButton > ContentPresenter#ContentPresenter@CommonStates
    styles:
      - Background@Disabled:=transparent
      - Background@Normal:=transparent
      - Background@PointerOver:=$NormalBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush@Disabled:=transparent
      - BorderBrush@Normal:=transparent
      - BorderBrush@PointerOver:=$ButtonBorderAlt
      - BorderBrush@Pressed:=$ButtonBorderAlt
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
      - Width=24
      - Height=24
      - Padding=0
  - target: LockApp.MainPage > * > Windows.UI.Xaml.Controls.Primitives.RepeatButton#NextButton > ContentPresenter#ContentPresenter@CommonStates
    styles:
      - Background@Disabled:=transparent
      - Background@Normal:=transparent
      - Background@PointerOver:=$NormalBtn
      - Background@Pressed:=$PressedBtn
      - BorderBrush@Disabled:=transparent
      - BorderBrush@Normal:=transparent
      - BorderBrush@PointerOver:=$ButtonBorderAlt
      - BorderBrush@Pressed:=$ButtonBorderAlt
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=4
      - Width=24
      - Height=24
      - Padding=0
  - target: LockApp.MainPage > * > Grid#AlarmsIconPanelPadding
    styles:
      - Visibility=Collapsed
  - target: LockApp.MainPage > * > Grid#AlarmsIconPanel
    styles:
      - Visibility=Collapsed
  - target: LockApp.MainPage > * > Grid#NetWorkAndBatteryIcon
    styles:
      - Margin=0,0,0,0
      - Padding=0
      - Height=32
      - Width=Auto
      - HorizontalAlignment=3
      - VerticalAlignment=0
  - target: LockApp.MainPage > * > Border#BackplateBorder
    styles:
      - Margin=0,0,0,0
      - Padding=0,0,0,-1
      - Height=Auto
      - Width=Auto
      - HorizontalAlignment=3
      - VerticalAlignment=0
      - Background:=$NativeAcrylic2
      - BorderBrush:=$TaskbarBorderStroke
      - BorderThickness=0,0,0,1
      - CornerRadius=0
      - BackgroundSizing=0
  - target: LockApp.MainPage > * > Grid#StatusProviderPanelV2
    styles:
      - ColumnDefinitions:=<ColumnDefinitionCollection><ColumnDefinition Width="*"/><ColumnDefinition Width="Auto"/><ColumnDefinition Width="Auto"/></ColumnDefinitionCollection>
  - target: LockApp.MainPage > * > Grid#StatusProviderPanelV2 > Grid[1]
    styles:
      - Margin=0
      - Padding=0
      - Height=Auto
      - Width=Auto
      - HorizontalAlignment=1
      - VerticalAlignment=1
      - Grid.Column=1
  - target: LockApp.MainPage > * > Grid#StatusProviderPanelV2 > Grid[1] > TextBlock
    styles:
      - Margin=0
      - HorizontalAlignment=1
      - VerticalAlignment=1
      - FontSize=16
      - FontWeight=Normal
      - FontFamily=Segoe Fluent Icons
  - target: LockApp.MainPage > * > Grid#StatusProviderPanelV2 > Grid[2]
    styles:
      - Margin=12,0,0,0
      - Padding=0
      - Height=Auto
      - Width=Auto
      - HorizontalAlignment=1
      - VerticalAlignment=1
      - Grid.Column=2
  - target: LockApp.MainPage > * > Grid#StatusProviderPanelV2 > Grid[2] > Grid
    styles:
      - Margin=0
      - Padding=0
      - Height=Auto
      - Width=Auto
      - HorizontalAlignment=1
      - VerticalAlignment=1
  - target: LockApp.MainPage > * > Grid#StatusProviderPanelV2 > Grid[2] > Grid > TextBlock
    styles:
      - Margin=0
      - HorizontalAlignment=1
      - VerticalAlignment=1
      - FontSize=16
      - FontWeight=Normal
  - target: LockApp.MainPage > * > Grid#StatusProviderPanelV2 > Grid[2] > TextBlock#BatteryPercentageTextBlock
    styles:
      - Margin=4,0,0,0
      - HorizontalAlignment=1
      - VerticalAlignment=1
      - FontSize=12
      - FontWeight=Normal
      - FontFamily=Segoe UI Variable
themeResourceVariables:
  - // -#- Actual Windows 11 WinUI3 & Modern UWP ThemeResource Values -#-
  - // ControlFill (Buttons Fill)
  - ControlFillColorDefault@Dark=#0FFFFFFF
  - ControlFillColorDefault@Light=#B3FFFFFF
  - ControlFillColorSecondary@Dark=#15FFFFFF
  - ControlFillColorSecondary@Light=#80F9F9F9
  - ControlFillColorTertiary@Dark=#08FFFFFF
  - ControlFillColorTertiary@Light=#4DF9F9F9
  - ControlFillColorDisabled@Dark=#0BFFFFFF
  - ControlFillColorDisabled@Light=#4DCCCCCC
  - ControlFillColorInputActive@Dark=#1EFFFFFF
  - ControlFillColorInputActive@Light=#FFFFFF
  - // ControlStroke (Buttons Stroke)
  - ControlStrokeColorDefault@Dark=#14FFFFFF
  - ControlStrokeColorDefault@Light=#0F000000
  - ControlStrokeColorSecondary@Dark=#1AFFFFFF
  - ControlStrokeColorSecondary@Light=#29000000
  - ControlStrokeColorOnAccentDefault@Dark=#14000000
  - ControlStrokeColorOnAccentDefault@Light=#14FFFFFF
  - ControlStrokeColorOnAccentSecondary@Dark=#29000000
  - ControlStrokeColorOnAccentSecondary@Light=#66000000
  - ControlStrokeColorDisabled@Dark=#1AFFFFFF
  - ControlStrokeColorDisabled@Light=#33000000
  - ControlStrokeColorForStrongFillWhenOnPresentAccent@Dark=#42000000
  - ControlStrokeColorForStrongFillWhenOnPresentAccent@Light=#59FFFFFF
  - // Context Menu Background
  - MFPBackground@Dark=#EF2C2C2C
  - MFPBackground@Light=#E6FFFFFF
  - MFPFallbackBackground@Dark=#2C2C2C
  - MFPFallbackBackground@Light=#F3F3F3
  - MFPTintLuminosity@Dark=0.92
  - MFPTintLuminosity@Light=0.85
  - // -#- Custom ThemeResources -#-
  - GradientMappingMode@Dark=Absolute
  - GradientMappingMode@Light=RelativeToBoundingBox
  - ButtonBorderStartPoint@Dark=0,0
  - ButtonBorderStartPoint@Light=0,0
  - ButtonBorderEndPoint@Dark=0,3
  - ButtonBorderEndPoint@Light=0,3
  - ButtonBorderStopOffset1@Dark=0.33
  - ButtonBorderStopOffset1@Light=0.33
  - ButtonBorderStopOffset2@Dark=1
  - ButtonBorderStopOffset2@Light=0.3
  - ButtonBorderAltTop@Dark=#1DFFFFFF
  - ButtonBorderAltTop@Light=#13000000
  - ButtonBorderAltBottom@Dark=#13FFFFFF
  - ButtonBorderAltBottom@Light=#8E000000
  - AccentColor1@Dark={ThemeResource SystemAccentColorLight2}
  - AccentColor1@Light={ThemeResource SystemAccentColorDark1}
  - AccentColor2@Dark={ThemeResource SystemAccentColorLight1}
  - AccentColor2@Light={ThemeResource SystemAccentColorDark2}
  - AccentColor3@Dark={ThemeResource SystemAccentColorLight3}
  - AccentColor3@Light={ThemeResource SystemAccentColorDark3}
  - Chrome@Dark={ThemeResource SystemChromeMediumColor}
  - Chrome@Light={ThemeResource SystemChromeLowColor}
  - SystemChromeAutoAcrylicOverlayColor@Dark=#262626
  - SystemChromeAutoAcrylicOverlayColor@Light=#F4F4F4
  - SystemChromeAutoColor@Dark={ThemeResource SystemChromeMediumColor}
  - SystemChromeAutoColor@Light={ThemeResource SystemChromeLowColor}
  - //SystemChromeAutoColor@Light=#EEEEEE
  - SystemChromeAutoOverlayColor@Dark=#09FFFFFF
  - SystemChromeAutoOverlayColor@Light=#40FFFFFF
  - NativeAcrylicOpacity@Dark=0.5
  - NativeAcrylicOpacity@Light=0
  - NativeAcrylicLuminosity@Dark=0.96
  - NativeAcrylicLuminosity@Light=0.9
  - OtherButtonBorder@Dark=#20FFFFFF
  - OtherButtonBorder@Light=#30000000
  - InactiveFontColor@Dark=#9FFFFFFF
  - InactiveFontColor@Light=#9F000000
  - FlyoutBorderStroke@Dark=#434343
  - FlyoutBorderStroke@Light=#FAFAFA
  - FlyoutBorderStrokeFallback@Dark=#AA434343
  - FlyoutBorderStrokeFallback@Light=#AAFAFAFA
  - FlyoutBorderStrokeOpacity@Dark=0
  - FlyoutBorderStrokeOpacity@Light=1
  - FlyoutBorderStrokeLuminosity@Dark=0.5
  - FlyoutBorderStrokeLuminosity@Light=1
webContentStyles:
  - target: // ------------------------------ Windows 11 Search Menu (webview part) ------------------------------
    styles:
      - //
  - target: '#qfPreviewPane, .previewContainer, .openPreviewPaneBtn'
    styles:
      - 'display: none !important'
  - target: '#scopesHeader, .scope-with-background__rightCaret, .scope-with-background__leftCaret'
    styles:
      - 'display: none !important'
  - target: '#temporaryMessage:has(> .indexingMessage)'
    styles:
      - 'display: none !important'
webContentCustomJs: ''
```
</details>

## Credits

Credits for all the people that inspired me & helped me make this theme:
  - [m417z](https://github.com/m417z) - for creating the mod & SideBySide layout.
  - [Nimai-HK](https://github.com/Nimai-HK) - helped me improved the theme.
  - [Lockframe](https://github.com/Lockframe) - helped me improved the theme.
  - [PhantomNimbi](https://github.com/PhantomNimbi) - for the fluid animations.
  - [WasiXGamer](https://github.com/wasixgamer) - helped me improved the theme.
  - [kaoshipaws](https://k4oshi.top/) (classic Start menu) - for helping me get more targets & get winui themeresources.
  - [Tails](https://github.com/milestprower92) - for helping me get more targets
  - [Nathaniel4JC](https://github.com/Nathaniel4JC) - for the inspiration.
  - [OsamaJT](https://github.com/OsamaHJT) - for helping me get more targets & understand how the mod works.
  - [Sand216](https://github.com/Sand216) - for the fluid animations.
  - [ndrew6075](https://github.com/ndrew6075) - telling me the correct fluent 2 ui design guidelines.
  - [MohsinHasanPc](https://github.com/mohsinhasanpc) - for helping me get more targets.
  - [AromaKitsune](https://github.com/AromaKitsune) - for helping me get more targets.
  - [Ivirius](https://github.com/IviriusMain) - for the inspiration & concepts.
  - [Tonie](https://github.com/Tonie312) - for the UI suggestions.
