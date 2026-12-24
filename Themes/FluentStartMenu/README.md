# FluentStartMenu theme for Windows 11 Start Menu Styler

**Author**: [TheGamer1445891](https://github.com/TheGamer1445891)

This theme is part of **Reimagined 11 Themes**. It redesigns The Win 10 Start Menu with an accurate Windows 11 UI Design (inspired by [ModernStartMenu](https://github.com/ramensoftware/windows-11-start-menu-styling-guide/blob/main/Themes/ModernStartMenu/README.md)) along with some extra beatiful & satisfying additions.

This theme includes some UI tweaks, and they are:
* 3D-like WinUI 3 borders and background transitions on elements that could've used them if the Win 10 Start Menu was made in Windows 11, inspired by the [Fluid theme](https://github.com/ramensoftware/windows-11-start-menu-styling-guide/tree/main/Themes/Fluid).
* Animations on context menu items & tooltips.
* Better navigation pane in fullscreen Windows 10 Start Menu.


## Previews

Windows 10 Start Menu Win11-fied (inspired by [ModernStartMenu](https://github.com/ramensoftware/windows-11-start-menu-styling-guide/blob/main/Themes/ModernStartMenu/README.md)):

<a href="FluentStartMenu.png">
  <img src="FluentStartMenu.png" alt="FluentStartMenu" width="50%">
</a>


## Enabling Windows 10 Start menu on Windows 11

If you're already using the Windows 10 Start menu, you can skip this step.

* Install [ExplorerPatcher](https://github.com/valinet/ExplorerPatcher).
* Once installed, open **Properties (ExplorerPatcher)** via the Start menu or right-click the taskbar > **Properties**.
* Go to **Start menu** > **Start menu style** > **Windows 10**, then press **Restart File Explorer** in the bottom left corner of the ExplorerPatcher Properties window.


## Notes

> [!IMPORTANT]
> This theme needs [ExplorerPatcher](https://github.com/valinet/ExplorerPatcher)'s Windows 10 Start Menu to work as intended. If/after installed, Set **Corner preference** to **Not rounded**, as FluentStartMenu rounds the Start Menu by itself instead of ExplorerPatcher.


## Theme selection

The theme is integrated into the mod and can be selected directly from the mod's
settings:

* Open the Windows 11 Start Menu Styler mod in Windhawk.
* Go to the "Settings" tab.
* Select the theme and save the settings.

## Unsupported configurations/settings

* Using FluentStartMenu in Windows 10 (unless using [ExplorerPatcher](https://github.com/valinet/ExplorerPatcher)'s Win 10 Start Menu).
* Setting Start Menu style to anything but **Not rounded**.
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
disableNewStartMenuLayout: ''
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
controlStyles:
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
  - target: ''
    styles:
      - ''
webContentCustomJs: ''
```
</details>

## Credits

Credits for all the people that inspired me & helped me make this theme:
  - [Nimai-HK](https://github.com/Nimai-HK) - helped me improved the theme.
  - [Lockframe](https://github.com/Lockframe) - helped me improved the theme.
  - [PhantomNimbi](https://github.com/PhantomNimbi) - for the fluid animations.
  - [kaoshipaws](https://k4oshi.top/) (classic Start menu) - for helping me get more targets & get winui themeresources.
  - [Tails](https://github.com/milestprower92) - for helping me get more targets
  - [OsamaJT](https://github.com/OsamaHJT) - for helping me get more targets & understand how the mod works.
  - [Sand216](https://github.com/Sand216) - for the fluid animations.
  - [ndrew6075](https://github.com/ndrew6075) - for the inspiration, helping me get more targets, telling me the correct fluent 2 ui design guidelines, & helping me make the win 10 start menu.
  - [Ivirius](https://github.com/IviriusMain) - for the inspiration & concepts.
