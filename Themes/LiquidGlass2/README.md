# LiquidGlass theme for Windows 11 Start Menu Styler

**Author**: [MohsinHasanPc](https://github.com/mohsinhasanpc)

![Screenshot](screenshot.png)
![Screenshot](screenshotwhite.png)
![Screenshot](searchscreenshot.png)
![Screenshot](searchscreenshotwhite.png)
![Screenshot](searchscreenshotnewer.png)
![Screenshot](searchscreenshotnewerwhite.png)

> [!IMPORTANT]
> Tested on Windows build 26300.10253, the latest version at the time of writing.
> This theme is designed for the [redesigned Windows 11 Start menu](https://microsoft.design/articles/start-fresh-redesigning-windows-start-menu/) that is available on version 24H2 and later.

> [!NOTE]
> This theme might require at least an 8th or 10th generation Intel CPU.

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
  - Glass=<WindhawkBlur BlurAmount="5" TintColor="{ThemeResource HoverGlassTint}" TintOpacity="0.1" />
  - BorderBrush=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource MainBorderEdge}" Offset="0.0" /><GradientStop Color="{ThemeResource MainBorderCore}" Offset="0.25" /><GradientStop Color="{ThemeResource MainBorderCore}" Offset="0.75" /><GradientStop Color="{ThemeResource MainBorderEdge}" Offset="1" /></LinearGradientBrush>
  - BorderThickness=0.3,1,0.3,1
  - CornerRadius=25
  - GlassDark=<WindhawkBlur BlurAmount="5" TintColor="{ThemeResource MainGlassBg}" TintSaturation="1.3" />
  - GlassDark2=<WindhawkBlur BlurAmount="5" TintColor="{ThemeResource FolderFlyoutGlassBg}" TintSaturation="1.3" />
  - GlassDarkBottomTray=<WindhawkBlur BlurAmount="14" TintColor="{ThemeResource BottomTrayGlassBg}" TintSaturation="1.3"/>
  - fluidBorder=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Offset="0" Color="{ThemeResource FluidBorderTop}" /><GradientStop Offset="0.2" Color="{ThemeResource FluidBorderMid1}" /><GradientStop Offset="0.65" Color="{ThemeResource FluidBorderMid2}" /><GradientStop Offset="1" Color="{ThemeResource FluidBorderBottom}" /></LinearGradientBrush>
  - startItemFluidBorder=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Offset="0" Color="{ThemeResource StartItemBorderTop}" /><GradientStop Offset="0.2" Color="{ThemeResource StartItemBorderMid1}" /><GradientStop Offset="0.65" Color="{ThemeResource StartItemBorderMid2}" /><GradientStop Offset="1" Color="{ThemeResource StartItemBorderBottom}" /></LinearGradientBrush>
controlStyles:
  - target: Border#AcrylicOverlay
    styles:
      - Visibility=1
  - target: Border#AcrylicBorder
    styles:
      - Background:=<WindhawkBlur BlurAmount="5" TintColor="{ThemeResource MainGlassBg}" TintSaturation="1.5" />
      - CornerRadius=62,62,58,58
      - BorderThickness=0,1,0,1
      - BorderBrush:=$BorderBrush
      - Padding=0
  - target: Border#MainMenuHighContrastBorder
    styles:
      - Visibility=0
      - IsHitTestVisible=False
      - Background:=Transparent
      - Margin=0
      - CornerRadius=61,61,57,57
      - BorderThickness=1,0.5,1,0.5
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource InnerBevelLightEdge}" Offset="0" /><GradientStop Color="{ThemeResource InnerBevelCore}" Offset="0.2" /><GradientStop Color="{ThemeResource InnerBevelCore}" Offset="0.8" /><GradientStop Color="{ThemeResource InnerBevelLightEdge}" Offset="1" /></LinearGradientBrush>
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root > Border, StartMenu.ExpandedFolderList > Grid#Root > Border
    styles:
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource SpecEdgeFolderTop}" Offset="0.0" /><GradientStop Color="{ThemeResource SpecEdgeGentleTop}" Offset="0.2" /><GradientStop Color="{ThemeResource BorderMid30}" Offset="0.3" /><GradientStop Color="{ThemeResource BorderCore10}" Offset="0.65" /><GradientStop Color="{ThemeResource BorderMid30}" Offset="0.75" /><GradientStop Color="{ThemeResource SpecEdgeSubtleBot}" Offset="1" /></LinearGradientBrush>
      - Background:=$GlassDark2
      - BorderThickness=1
      - CornerRadius=62
      - Shadow:=<ThemeShadow />
      - Translation=0,0,64
      - // App folder flyout in pinned app list
  - target: StartMenu.StartHome > Grid#PageRoot
    styles:
      - Margin=10,0,10,0
      - CornerRadius=50
      - Background:=Transparent
  - target: Border#AppBorder, Border#AccentAppBorder
    styles:
      - Background:=<WindhawkBlur BlurAmount="4" TintColor="{ThemeResource SearchPageGlassBg}" TintSaturation="1.5"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource SpecEdgeGentleTop}" Offset="0.0" /><GradientStop Color="{ThemeResource SpecEdgeGentleTop}" Offset="0.1" /><GradientStop Color="{ThemeResource BorderCore05Faint}" Offset="0.3" /><GradientStop Color="{ThemeResource BorderCore04Faint}" Offset="0.5" /><GradientStop Color="{ThemeResource BorderCore05Faint}" Offset="0.75" /><GradientStop Color="{ThemeResource SpecEdgeGentleBot}" Offset="1" /></LinearGradientBrush>
      - BorderThickness=0.5,1,0.5,1
      - CornerRadius=58
  - target: TextBox#MutableFolderNameTextBox > Grid@CommonStates > Border#BorderElement
    styles:
      - Background:=<WindhawkBlur BlurAmount="15" TintColor="{ThemeResource TextBoxGlassBg}"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource SpecEdgeBright}" Offset="0.0" /><GradientStop Color="{ThemeResource BorderMid69}" Offset="0.5" /><GradientStop Color="{ThemeResource BorderMid3C}" Offset="1" /></LinearGradientBrush>
      - BorderBrush@Focused:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource SpecEdgeBright}" Offset="0.0" /><GradientStop Color="{ThemeResource BorderMid69}" Offset="0.5" /><GradientStop Color="{ThemeResource AccentColor}" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - CornerRadius=20
  - target: Border#BackgroundBorder
    styles:
      - CornerRadius=20
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
  - target: Grid#ContentBorder
    styles:
      - CornerRadius=10
  - target: Border#LayerBorder, Border#AccentLayerBorder
    styles:
      - Visibility=Collapsed
  - target: StartMenu.StartBlendedFlexFrame
    styles:
      - Width=Auto
      - Height=Auto
  - target: Border#BorderUnderline
    styles:
      - Visibility=Visible
      - Background:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.7" />
  - target: Border#StartDropShadow
    styles:
      - CornerRadius=58
      - Margin=0.3,0,0.3,0
      - Visibility=Visible
      - BorderThickness=7.5,9.5,7.5,8
      - Background:=Transparent
      - BorderBrush:=<WindhawkBlur BlurAmount="60" TintColor="{ThemeResource DropShadowTint}"/>
  - target: Border#RootGridDropShadow
    styles:
      - CornerRadius=50
      - Margin=0.3,0,0.3,0
      - Canvas.ZIndex=-1
  - target: Grid#TopLevelHeader > Grid > Button
    styles:
      - Visibility=1
  - target: Grid#NavPanePlaceholder
    styles:
      - Background:=$GlassDarkBottomTray
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource SpecEdgeBright}" Offset="0.0" /><GradientStop Color="{ThemeResource BorderMid40}" Offset="0.15" /><GradientStop Color="{ThemeResource BorderMid40High}" Offset="0.25" /><GradientStop Color="{ThemeResource BorderCore29}" Offset="0.5" /><GradientStop Color="{ThemeResource BorderMid40High}" Offset="0.75" /><GradientStop Color="{ThemeResource BorderMid40}" Offset="0.85" /><GradientStop Color="{ThemeResource SpecEdgeSilver}" Offset="1" /></LinearGradientBrush>
      - CornerRadius=26
      - BorderThickness=0.3,1,0.3,1
      - Height={{MenuHeight * 0.069}}
      - MinHeight=52
      - MaxHeight=54
      - Padding=0
      - Margin:=10,0,0,10
      - Width={{MenuWidth * 0.89}}
      - MinWidth:=200
      - Canvas.ZIndex=10
      - Shadow:=<ThemeShadow />
      - Translation=0,0,32
      - // Bottom tray holding profile, download, power, etc buttons
  - target: StartDocked.NavigationPaneView#UserControl > Grid#RootPanel
    styles:
      - Margin=0
      - Padding=5,0,5,0
      - CornerRadius=26
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource InnerBevelEdge}" Offset="0" /><GradientStop Color="{ThemeResource InnerBevelCore}" Offset="0.2" /><GradientStop Color="{ThemeResource InnerBevelCore}" Offset="0.8" /><GradientStop Color="{ThemeResource InnerBevelEdge}" Offset="1" /></LinearGradientBrush>
      - // Inner dark bevel for bottom tray dual border
  - target: StartDocked.NavigationPaneButton > Grid@CommonStates
    styles:
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.03" ScaleY="1.03" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.97" ScaleY="0.97" />
      - // Tactile hover/press scale bounce for bottom tray Profile & Power button
  - target: StartDocked.NavigationPaneButton > Grid@CommonStates > Border
    styles:
      - CornerRadius=20
      - BorderThickness=1
      - Background@PointerOver:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.38" />
      - Background@Pressed:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.58" />
      - BorderBrush@PointerOver:=$fluidBorder
      - BorderBrush@Pressed:=$fluidBorder
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - // Accent glass hover/press pill for bottom tray Profile & Power button
  - target: StartDocked.AppListViewItem > Grid@CommonStates
    styles:
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.03" ScaleY="1.03" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.97" ScaleY="0.97" />
      - // Tactile hover/press scale bounce for bottom tray folder shortcut buttons
  - target: StartDocked.AppListViewItem > Grid@CommonStates > Border
    styles:
      - CornerRadius=20
      - BorderThickness=1
      - Background@PointerOver:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.38" />
      - Background@Pressed:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.58" />
      - BorderBrush@PointerOver:=$fluidBorder
      - BorderBrush@Pressed:=$fluidBorder
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - // Accent glass hover/press pill for bottom tray folder shortcut buttons
  - target: Microsoft.UI.Xaml.Controls.DropDownButton#ViewSelectionButton
    styles:
      - CornerRadius=15
      - Margin=0,0,{{ 52 - max(50, min(100, MenuHeight * 0.068)) }},0
  - target: Microsoft.UI.Xaml.Controls.DropDownButton > Grid@CommonStates
    styles:
      - CornerRadius=15
      - Background:=<WindhawkBlur BlurAmount="0" TintColor="{ThemeResource DropDownGlassBg}" />
      - BorderBrush:=<LinearGradientBrush StartPoint="0.45,0" EndPoint="0.55,1"><GradientStop Color="{ThemeResource SpecEdgeMidSilver}" Offset="0.0" /><GradientStop Color="{ThemeResource BorderCore05Light}" Offset="0.28" /><GradientStop Color="{ThemeResource BorderCore04Soft}" Offset="0.5" /><GradientStop Color="{ThemeResource BorderCore05Light}" Offset="0.72" /><GradientStop Color="{ThemeResource SpecEdgeMidSoft}" Offset="1" /></LinearGradientBrush>
      - RenderTransformOrigin=0.5,0.8
      - RenderTransform:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.05" ScaleY="1.025" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.95" ScaleY="0.95" />
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - Shadow:=<ThemeShadow />
      - Translation=0,0,8
      - // Dropdown button to select the way you wanna see your apps
  - target: Button#AddButton
    styles:
      - Background:=$Glass
      - BorderBrush:=$BorderBrush
      - BorderThickness=$BorderThickness
      - CornerRadius=15
  - target: StartMenu.CategoryControl > Grid#RootGrid > Border
    styles:
      - BorderThickness=1
      - CornerRadius=40
      - BorderBrush:=<LinearGradientBrush StartPoint="0.01,0" EndPoint="0,1"><GradientStop Color="{ThemeResource SpecEdgeMidAlt}" Offset="0" /><GradientStop Color="{ThemeResource BorderMid30}" Offset="0.28" /><GradientStop Color="{ThemeResource BorderCore04Max}" Offset="0.5" /><GradientStop Color="{ThemeResource BorderMid30}" Offset="0.72" /><GradientStop Color="{ThemeResource SpecEdgeMidSoft}" Offset="1" /></LinearGradientBrush>
      - Background:=<SolidColorBrush Color="{ThemeResource CategoryFlyoutBg}"/>
      - Margin=0
      - // View type change flyout for All Apps
  - target: Button#FolderPlate > Grid@CommonStates
    styles:
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.05" ScaleY="1.05" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.95" ScaleY="0.95" />
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
  - target: Button#FolderPlate > Grid@CommonStates > Border
    styles:
      - Background@Normal:=<WindhawkBlur BlurAmount="15" TintColor="{ThemeResource FolderTileNormalBg}"/>
      - Background@PointerOver:=<WindhawkBlur BlurAmount="15" TintColor="{ThemeResource FolderTileHoverBg}"/>
      - Background@Pressed:=<WindhawkBlur BlurAmount="15" TintColor="#00909090"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0.3,0" EndPoint="0.7,1"><GradientStop Color="{ThemeResource SpecEdgeMidBright}" Offset="0.0" /><GradientStop Color="{ThemeResource BorderCore05Soft}" Offset="0.28" /><GradientStop Color="{ThemeResource BorderCore04Mid}" Offset="0.5" /><GradientStop Color="{ThemeResource BorderCore05Soft}" Offset="0.72" /><GradientStop Color="{ThemeResource SpecEdgeMidSilver}" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - CornerRadius=18
      - Margin=4.5
  - target: StartMenu.PinnedList#StartMenuPinnedList
    styles:
      - Margin=0,-10,0,0
      - Height=Auto
  - target: StartMenu.PinnedList#StartMenuPinnedList > Grid#Root > GridView#PinnedList > Border
    styles:
      - Background:=<SolidColorBrush Color="{ThemeResource PinnedListBg}"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0.28,0" EndPoint="0.72,1"><GradientStop Color="{ThemeResource SpecEdgeGentleTop}" Offset="0.0" /><GradientStop Color="{ThemeResource BorderCore05Subtle}" Offset="0.28" /><GradientStop Color="{ThemeResource BorderCore04Soft}" Offset="0.5" /><GradientStop Color="{ThemeResource BorderCore05Subtle}" Offset="0.72" /><GradientStop Color="{ThemeResource SpecEdgeGentleMid}" Offset="1" /></LinearGradientBrush>
      - CornerRadius=50
      - BorderThickness=1,0.4,1,0.4
      - Padding:=0
      - // Bg of pinned app list
  - target: Windows.UI.Xaml.Controls.Grid#PageRoot
    styles:
      - ActualHeight=>MenuHeight
      - ActualWidth=>MenuWidth
  - target: GridView#PinnedList > Border > ScrollViewer
    styles:
      - ScrollViewer.VerticalScrollMode=2
      - Height=Auto
      - MinHeight=130
      - Width=Auto
      - HorizontalAlignment=Center
      - Margin=0,{{ -1 * max(60, min(120, MenuHeight * 0.08)) }},0,{{ max(15, min(25, MenuHeight * 0.02)) }}
  - target: TextBlock#PinnedListHeaderText
    styles:
      - Visibility=1
  - target: StartMenu.PinnedListTile > Grid#Root > Grid#DisplayNameAndDownloadIconContainer > TextBlock
    styles:
      - FontSize=13
  - target: GridViewHeaderItem > Border > ContentPresenter#ContentPresenter > Button#Header > Border#Border
    styles:
      - CornerRadius=18
      - MinWidth=40
      - Width=Auto
      - HorizontalAlignment=Left
      - Background:=<WindhawkBlur BlurAmount="20" TintColor="{ThemeResource PinnedListBg}"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource SpecEdgeBright}" Offset="0.0" /><GradientStop Color="{ThemeResource BorderMid40Soft}" Offset="0.15" /><GradientStop Color="{ThemeResource BorderMid40Soft}" Offset="0.28" /><GradientStop Color="{ThemeResource BorderCore25}" Offset="0.5" /><GradientStop Color="{ThemeResource BorderMid40Soft}" Offset="0.72" /><GradientStop Color="{ThemeResource BorderMid40Soft}" Offset="0.85" /><GradientStop Color="{ThemeResource SpecEdgeSilver}" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - Padding=14.5,0,0,0
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root
    styles:
      - Height=Auto
      - Width=Auto
  - target: StartMenu.FolderModal#StartFolderModal > Grid#Root > ContentControl#ContentControl > ContentPresenter > StartMenu.UniversalTileContainer#UniversalTileContainer > Grid#GridViewContainer
    styles:
      - Width=Auto
      - Height=Auto
  - target: Windows.UI.Xaml.Controls.Primitives.ToggleButton#ShowHideCompanion
    styles:
      - Visibility=1
  - target: Windows.UI.Xaml.Controls.ContentDialog
    styles:
      - Background:=<WindhawkBlur BlurAmount="8" TintColor="{ThemeResource TitlePillGlassBg}" TintSaturation="1.5"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource SpecEdgeBright}" Offset="0.0" /><GradientStop Color="{ThemeResource BorderMid69}" Offset="0.5" /><GradientStop Color="{ThemeResource BorderMid3C}" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - CornerRadius=35
      - Shadow:=<ThemeShadow />
      - Translation=0,0,48
  - target: Windows.UI.Xaml.Controls.ContentDialog > Border#Container
    styles:
      - Background=Transparent
      
  - target: Grid#CommandSpace
    styles:
      - Background=Transparent
      
  - target: Grid#DialogSpace
    styles:
      - Background=Transparent
      
  - target: ScrollViewer#ContentScrollViewer
    styles:
      - Background=Transparent
  - target: ScrollViewer#ContentScrollViewer > Border
    styles:
      - Background=Transparent
  - target: ScrollViewer#ContentScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > Grid
    styles:
      - Background=Transparent
  - target: ContentControl#Title
    styles:
      - Background=Transparent
  - target: ContentPresenter#Content
    styles:
      - Background=Transparent
  - target: Grid#DialogSpace > Grid#CommandSpace > Button#PrimaryButton > ContentPresenter#ContentPresenter@CommonStates
    styles:
      - Background:=<WindhawkBlur BlurAmount="12" TintColor="{ThemeResource AccentColor}" TintOpacity="0.5" />
      - Background@PointerOver:=<WindhawkBlur BlurAmount="12" TintColor="#D09A1B12" TintOpacity="0.6" />
      - Background@Pressed:=<WindhawkBlur BlurAmount="12" TintColor="#D09A1B12" TintOpacity="0.7" />
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource SpecEdgeBright}" Offset="0.0" /><GradientStop Color="{ThemeResource BorderMid60High}" Offset="0.17" /><GradientStop Color="{ThemeResource BorderMid39}" Offset="0.27" /><GradientStop Color="{ThemeResource BorderCore20High}" Offset="0.5" /><GradientStop Color="{ThemeResource BorderMid39}" Offset="0.71" /><GradientStop Color="{ThemeResource BorderMid60}" Offset="0.83" /><GradientStop Color="{ThemeResource SpecEdgeSilver}" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - CornerRadius=16
      - FontWeight=Medium
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - RenderTransformOrigin=0.5,0.7
      - RenderTransform:=<ScaleTransform ScaleX="1" ScaleY="1" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.03" ScaleY="1.03" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.97" ScaleY="0.97" />
  - target: Button#SecondaryButton
    styles:
      - Background:=<WindhawkBlur BlurAmount="15" TintColor="{ThemeResource SecondaryBtnBg}"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource SpecEdgeBright}" Offset="0.0" /><GradientStop Color="{ThemeResource BorderMid60High}" Offset="0.17" /><GradientStop Color="{ThemeResource BorderMid39}" Offset="0.27" /><GradientStop Color="{ThemeResource BorderCore20High}" Offset="0.5" /><GradientStop Color="{ThemeResource BorderMid39}" Offset="0.71" /><GradientStop Color="{ThemeResource BorderMid60}" Offset="0.83" /><GradientStop Color="{ThemeResource SpecEdgeSilver}" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - CornerRadius=16
      - FontWeight=Medium
  - target: Grid#DialogSpace > Grid#CommandSpace > Button#CloseButton > ContentPresenter#ContentPresenter@CommonStates
    styles:
      - Background:=<WindhawkBlur BlurAmount="12" TintColor="{ThemeResource AccentColor}" TintOpacity="0.5" />
      - Background@PointerOver:=<WindhawkBlur BlurAmount="12" TintColor="{ThemeResource AccentColor}" TintOpacity="0.6" />
      - Background@Pressed:=<WindhawkBlur BlurAmount="12" TintColor="{ThemeResource AccentColor}" TintOpacity="0.7" />
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource SpecEdgeBright}" Offset="0.0" /><GradientStop Color="{ThemeResource BorderMid60High}" Offset="0.17" /><GradientStop Color="{ThemeResource BorderMid39}" Offset="0.27" /><GradientStop Color="{ThemeResource BorderCore20High}" Offset="0.5" /><GradientStop Color="{ThemeResource BorderMid39}" Offset="0.71" /><GradientStop Color="{ThemeResource BorderMid60}" Offset="0.83" /><GradientStop Color="{ThemeResource SpecEdgeSilver}" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - CornerRadius=16
      - FontWeight=Medium
      - Foreground:=<SolidColorBrush Color="{ThemeResource DialogButtonText}" />
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - RenderTransformOrigin=0.5,0.7
      - RenderTransform:=<ScaleTransform ScaleX="1" ScaleY="1" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.03" ScaleY="1.03" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.97" ScaleY="0.97" />
  - target: Grid#RightCompanionContainerGrid
    styles:
      - Height=Auto
  - target: StartMenu.StartMenuCompanion#RightCompanion > Grid#CompanionRoot > Border#AcrylicBorder
    styles:
      - Background:=$GlassDark
      - CornerRadius=58
      - BorderThickness=$BorderThickness
      - BorderBrush:=$BorderBrush
  - target: Grid#CompanionRoot > Grid#MainContent > Border#AcrylicOverlay
    styles:
      - Visibility=0
      - IsHitTestVisible=False
      - Grid.RowSpan=3
      - Background:=Transparent
      - Margin=0.3,1,0.3,1
      - CornerRadius=57
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource InnerBevelEdge}" Offset="0" /><GradientStop Color="{ThemeResource InnerBevelCore}" Offset="0.2" /><GradientStop Color="{ThemeResource InnerBevelCore}" Offset="0.8" /><GradientStop Color="{ThemeResource InnerBevelEdge}" Offset="1" /></LinearGradientBrush>
      - // Inner dark bevel for companion panel dual border
  - target: Border#RightCompanionDropShadow
    styles:
      - CornerRadius=58
      - Visibility=0
      - Background=Transparent
      - BorderBrush:=<WindhawkBlur BlurAmount="60" TintColor="{ThemeResource DropShadowTint}"/>
      - Margin=5,0,0.3,0
      - BorderThickness=7.5,9.5,7.5,8
  - target: Grid#WidgetFrameGrid
    styles:
      - Background:=$GlassDark
      - BorderBrush:=$BorderBrush
      - BorderThickness=$BorderThickness
      - CornerRadius=$CornerRadius
  - target: StartMenu.SearchBoxToggleButton#SearchBoxToggleButton > Grid > Image#SearchIconOn
    styles:
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.4" ScaleY="1.4" />
  - target: StartMenu.SearchBoxToggleButton#SearchBoxToggleButton
    styles:
      - Visibility=Visible
      - HorizontalAlignment=Center
      - Width={{MenuWidth * 0.89}}
      - Height={{MenuHeight * 0.056}}
      - MaxHeight=42
      - MinHeight=39
      - Margin=0,20,0,0
      - VerticalAlignment=Center
  - target: StartMenu.SearchBoxToggleButton#SearchBoxToggleButton > Grid
    styles:
      - Background:=<WindhawkBlur BlurAmount="18" TintColor="{ThemeResource SearchBoxGlassBg}"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource SpecEdgeBright}" Offset="0.0" /><GradientStop Color="{ThemeResource InnerBevelLightEdge}" Offset="0.2" /><GradientStop Color="{ThemeResource InnerBevelLightEdge}" Offset="0.8" /><GradientStop Color="{ThemeResource SpecEdgeSoftSilver}" Offset="1" /></LinearGradientBrush>
      - BorderThickness=0.3,1,0.3,1
      - CornerRadius=21
      - Shadow:=<ThemeShadow />
      - Translation=0,0,32
      - Margin=0
  - target: StartMenu.SearchBoxToggleButton#SearchBoxToggleButton > Grid@CommonStates > Border#BorderElement
    styles:
      - Background:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource SearchCavityTop}" Offset="0.0" /><GradientStop Color="{ThemeResource SearchCavityUpperMid}" Offset="0.3" /><GradientStop Color="{ThemeResource SearchCavityMid}" Offset="0.41" /><GradientStop Color="{ThemeResource SearchCavityLowerMid}" Offset="0.6" /><GradientStop Color="#00000000" Offset="0.8" /><GradientStop Color="#00000000" Offset="1" /></LinearGradientBrush>
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource InnerBevelEdge}" Offset="0" /><GradientStop Color="{ThemeResource InnerBevelDeepCore}" Offset="0.2" /><GradientStop Color="{ThemeResource InnerBevelDeepCore}" Offset="0.8" /><GradientStop Color="{ThemeResource InnerBevelEdge}" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - Margin=0,0,0,-1.2
      - CornerRadius=20
      - // Inner dark bevel for Start search bar dual border
  - target: Cortana.UI.Views.TaskbarSearchPage
    styles:
      - Background:=Transparent
      - Width=Auto
      - ActualWidth=>SearchPageWidth
      - ActualHeight=>SearchPageHeight
  - target: MenuFlyoutPresenter
    styles:
      - CornerRadius={{FlyoutHeight==``?40:MenuHeight==``?40:FlyoutHeight<MenuHeight*0.1067?MenuHeight*0.0373:FlyoutHeight<MenuHeight*0.2667?MenuHeight*0.05:MenuHeight*0.0533}}
      - BorderThickness=0
      - // Layer that control shadows of rightclick / doubletap flyouts
  - target: MenuFlyoutPresenter > Border
    styles:
      - ActualHeight=>FlyoutHeight
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource SpecEdgeBright}" Offset="0.0" /><GradientStop Color="{ThemeResource BorderMid69Soft}" Offset="0.2" /><GradientStop Color="{ThemeResource BorderMid69Soft}" Offset="0.8" /><GradientStop Color="{ThemeResource SpecEdgeFlyoutBot}" Offset="1" /></LinearGradientBrush>
      - Background:=$GlassDark
      - CornerRadius={{FlyoutHeight==``?40:MenuHeight==``?40:FlyoutHeight<MenuHeight*0.1067?MenuHeight*0.0373:FlyoutHeight<MenuHeight*0.2667?MenuHeight*0.05:MenuHeight*0.0533}}
      - BorderThickness=0.5,1,0.5,1
      - Padding=0
      - // Layer holding bg, borders, etc of rightclick / doubletap flyouts
  - target: ScrollViewer#MenuFlyoutPresenterScrollViewer
    styles:
      - Margin=0
      - CornerRadius={{FlyoutHeight==``?40:MenuHeight==``?40:FlyoutHeight<MenuHeight*0.1067?MenuHeight*0.0373:FlyoutHeight<MenuHeight*0.2667?MenuHeight*0.05:MenuHeight*0.0533}}
      - Padding=8,6,8,7
      - BorderThickness:=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource InnerBevelEdge}" Offset="0" /><GradientStop Color="{ThemeResource InnerBevelCore}" Offset="0.2" /><GradientStop Color="{ThemeResource InnerBevelCore}" Offset="0.8" /><GradientStop Color="{ThemeResource InnerBevelEdge}" Offset="1" /></LinearGradientBrush>
      - // Scrollviewer of that Layer holding bg, borders, etc of rightclick / doubletap flyouts, which has extra borders giving macOS dual borders feel
  - target: MenuFlyoutItem
    styles:
      - CornerRadius=11
      - Margin=2,3,2,3
  - target: MenuFlyoutSubItem
    styles:
      - CornerRadius=11
      - Margin=2,3,2,3
  - target: MenuFlyoutItem > Grid#LayoutRoot@CommonStates
    styles:
      - CornerRadius=14
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - Background:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - Background@Normal:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - Background@PointerOver:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.65" />
      - Background@Pressed:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.8" />
      - Background@Disabled:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.015" ScaleY="1.015" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.98" ScaleY="0.98" />
      - // Hover highlight pill for normal right-click options
  - target: MenuFlyoutSubItem > Grid#LayoutRoot@CommonStates
    styles:
      - CornerRadius=14
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - Background:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - Background@Normal:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - Background@PointerOver:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.65" />
      - Background@Pressed:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.8" />
      - Background@SubMenuOpened:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.65" />
      - Background@Disabled:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.015" ScaleY="1.015" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.98" ScaleY="0.98" />
      - // Hover highlight pill for expandable submenu options (e.g. "More >")
  - target: ToggleMenuFlyoutItem > Grid#LayoutRoot@CommonStates
    styles:
      - CornerRadius=14
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - Background:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - Background@Normal:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - Background@PointerOver:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.65" />
      - Background@Pressed:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.8" />
      - Background@Disabled:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.015" ScaleY="1.015" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.98" ScaleY="0.98" />
      - // Hover highlight pill for toggle right-click options
  - target: JumpViewUI.JumpListListViewItem > Grid#LayoutRoot@CommonStates > Border#BackgroundBorder
    styles:
      - CornerRadius=14
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - Background:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - Background@Normal:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - Background@PointerOver:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.65" />
      - Background@Pressed:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.8" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.015" ScaleY="1.015" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.98" ScaleY="0.98" />
      - // Hover highlight pill for Jump List items inside right-click menus
  - target: ToolTip > ContentPresenter#LayoutRoot
    styles:
      - Background:=$GlassDark
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource SpecEdgeBright}" Offset="0.0" /><GradientStop Color="{ThemeResource BorderMid60High}" Offset="0.17" /><GradientStop Color="{ThemeResource BorderMid39}" Offset="0.27" /><GradientStop Color="{ThemeResource BorderCore20High}" Offset="0.5" /><GradientStop Color="{ThemeResource BorderMid39}" Offset="0.71" /><GradientStop Color="{ThemeResource BorderMid60}" Offset="0.83" /><GradientStop Color="{ThemeResource SpecEdgeSilver}" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - Padding={{ max(14, min(18.5, TooltipHeight * 0.25)) }},{{ max(8, min(12, TooltipHeight * 0.2)) }},{{ max(14, min(17, TooltipHeight * 0.25)) }},{{ max(9, min(12, TooltipHeight * 0.22)) }}
      - FontSize=14
      - CornerRadius={{ max(19, min(67, (TooltipHeight / 2.1) * 1)) }}
      - ActualHeight=>TooltipHeight
      - Transitions:=<TransitionCollection><EntranceThemeTransition FromHorizontalOffset="0" FromVerticalOffset="20" /></TransitionCollection>
  - target: Button#ShowMoreSuggestionsButton > Grid@CommonStates
    styles:
      - CornerRadius=16
      - Background:=<WindhawkBlur BlurAmount="18" TintColor="{ThemeResource TitlePillGlassBg}" TintSaturation="1.25"/>
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0.45,0" EndPoint="0.55,1"><GradientStop Color="{ThemeResource SpecEdgePillTop}" Offset="0.0" /><GradientStop Color="{ThemeResource BorderCore05Med}" Offset="0.28" /><GradientStop Color="{ThemeResource BorderCore04High}" Offset="0.5" /><GradientStop Color="{ThemeResource BorderCore05Med}" Offset="0.72" /><GradientStop Color="{ThemeResource SpecEdgePillBot}" Offset="1" /></LinearGradientBrush>
      - RenderTransformOrigin=0.5,0.59
      - RenderTransform:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.05" ScaleY="1.03" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.95" ScaleY="0.95" />
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - Shadow:=<ThemeShadow />
      - Translation=0,0,16
      - // "Show All" button in Recommended section
  - target: Grid#TopLevelSuggestionsListHeader
    styles:
      - CornerRadius=21
      - Background:=<WindhawkBlur BlurAmount="18" TintColor="{ThemeResource TitlePillGlassBg}" TintSaturation="1.25"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0.475,0" EndPoint="0.525,1"><GradientStop Color="{ThemeResource SpecEdgePillTop}" Offset="0.0" /><GradientStop Color="{ThemeResource BorderCore05Deep}" Offset="0.28" /><GradientStop Color="{ThemeResource BorderCore04Deep}" Offset="0.5" /><GradientStop Color="{ThemeResource BorderCore05Deep}" Offset="0.72" /><GradientStop Color="{ThemeResource SpecEdgePillTop}" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - Visibility=>RecVis
      - HorizontalAlignment=Left
      - ActualHeight=>RecmHyt
      - Padding={{ -1 * max(44, min(88, RecmHyt * 1)) }},{{ max(0, min(1000, RecmHyt * 0.08)) }},{{ max(0, min(1000, RecmHyt * 0.09)) }},{{ max(0, min(1000, RecmHyt * 0.09)) }}
      - Margin={{ max(52, min(102, RecmHyt * 1.2)) }},{{ max(22, min(44, RecmHyt * 0.5)) }},0,0
      - Shadow:=<ThemeShadow />
      - Translation=0,0,16
      - // Bg of recommended/recent section header
  - target: Grid#TopLevelSuggestionsRoot > Grid#TopLevelSuggestionsListHeader > TextBlock#TopLevelSuggestionsListHeaderText
    styles:
      - Text=Recent Apps & Files
      - // Header text of recommended/recent section
  - target: GridView#RecommendedList
    styles:
      - ActualWidth=>RecContainerWidth
  - target: GridView#RecommendedList > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid
    styles:
      - ItemWidth={{RecContainerWidth / 2.1}}
  - target: GridView#RecommendedList > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid > GridViewItem
    styles:
      - MinWidth={{max(0, RecContainerWidth / 2.1 - 20)}}
      - Width=Auto
  - target: Grid#AllListHeading
    styles:
      - CornerRadius=23
      - Background:=<WindhawkBlur BlurAmount="18" TintColor="{ThemeResource TitlePillGlassBg}" TintSaturation="1.25"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource SpecEdgeSilver}" Offset="0.0" /><GradientStop Color="{ThemeResource BorderMid40}" Offset="0.1" /><GradientStop Color="{ThemeResource BorderMid39Med}" Offset="0.25" /><GradientStop Color="{ThemeResource BorderCore20}" Offset="0.5" /><GradientStop Color="{ThemeResource BorderMid39Med}" Offset="0.75" /><GradientStop Color="{ThemeResource BorderMid40}" Offset="0.9" /><GradientStop Color="{ThemeResource SpecEdgeSilver}" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1.2,1,1.2,1
      - ActualHeight=>AllAppHyt
      - Padding={{ max(44, min(88, AllAppHyt * 1)) }},{{ max(5, min(1000, AllAppHyt * 0.1)) }},{{ max(44, min(88, AllAppHyt * 1)) }},{{ max(6, min(1000, AllAppHyt * 0.11)) }}
      - Margin={{ max(52, min(102, AllAppHyt * 1.12)) }},{{RecVis * 15}},{{ max(52, min(102, AllAppHyt * 1.12)) }},0
      - Shadow:=<ThemeShadow />
      - Translation=0,0,16
  - target: Button#HideMoreSuggestionsButton
    styles:
      - Margin=0,{{ max(65, min(100, MenuHeight * 0.106)) }},{{ max(48, min(70, MenuWidth * 0.075)) }},0
      - Canvas.ZIndex=10
      - // "Back" button inside expanded recommended section
  - target: Button#HideMoreSuggestionsButton > Grid@CommonStates
    styles:
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.03" ScaleY="1.05" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.95" ScaleY="0.95" />
      - Shadow:=<ThemeShadow />
      - Translation=0,0,16
      - CornerRadius=16
      - // "Back" button inside expanded recommended section
  - target: Button#HideMoreSuggestionsButton > Grid@CommonStates > Border#BackgroundBorder
    styles:
      - CornerRadius=16
      - Background:=<WindhawkBlur BlurAmount="18" TintColor="{ThemeResource TitlePillGlassBg}" TintSaturation="1.25"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0.45,0" EndPoint="0.55,1"><GradientStop Color="{ThemeResource SpecEdgeMidBright}" Offset="0.0" /><GradientStop Color="{ThemeResource BorderCore05Soft}" Offset="0.28" /><GradientStop Color="{ThemeResource BorderCore04Mid}" Offset="0.5" /><GradientStop Color="{ThemeResource BorderCore05Soft}" Offset="0.72" /><GradientStop Color="{ThemeResource SpecEdgeMidSilver}" Offset="1" /></LinearGradientBrush>
      - // "Back" button inside expanded recommended section
  - target: TextBlock#AllListHeadingText
    styles:
      - Text=All Apps & Main Programs
      - VerticalAlignment=Center
      - Margin=0
  - target: Grid#MoreSuggestionsRoot > Grid
    styles:
      - Background=Transparent
      - Margin=0,{{ -1 * max(100, min(180, MenuHeight * 0.165)) }},0,0
  - target: ListView#RecommendedList
    styles:
      - Margin=0,{{ -1 * max(100, min(180, MenuHeight * 0.165)) }},0,0
      - ItemContainerTransitions:=<TransitionCollection><EntranceThemeTransition IsStaggeringEnabled="True" FromHorizontalOffset="0" FromVerticalOffset="30" /><AddDeleteThemeTransition /><RepositionThemeTransition /></TransitionCollection>
      - // Staggered ladder slide-in toward the right for expanded Recommended items
  - target: Grid#MoreSuggestionsRoot > Grid > * > ListView#RecommendedList
    styles:
      - Margin=0
      - // On builds where the list is inside the Grid above, it moves with the Grid
  - target: ListView#RecommendedList > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter
    styles:
      - Margin=0,{{ max(100, min(180, MenuHeight * 0.165)) }},0,{{ max(60, min(100, MenuHeight * 0.1)) }}
      - // List inside expanded Recommended section
  - target: Grid#MoreSuggestionsRoot > Grid[1]
    styles:
      - CornerRadius=21
      - Background:=<WindhawkBlur BlurAmount="18" TintColor="{ThemeResource TitlePillGlassBg}" TintSaturation="1.25"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0.49,0" EndPoint="0.511,1"><GradientStop Color="{ThemeResource SpecEdgePillTop}" Offset="0.0" /><GradientStop Color="{ThemeResource BorderCore05Low}" Offset="0.28" /><GradientStop Color="{ThemeResource BorderCore04Med}" Offset="0.5" /><GradientStop Color="{ThemeResource BorderCore05Low}" Offset="0.72" /><GradientStop Color="{ThemeResource SpecEdgePillTop}" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1.2,1,1.2,1
      - HorizontalAlignment=Left
      - Padding={{ -1 * max(44, min(88, MenuHeight * 0.06)) }},{{ max(3, min(6, MenuWidth * 0.004)) }},{{ max(4, min(8, MenuWidth * 0.0055)) }},{{ max(4, min(8, MenuWidth * 0.0055)) }}
      - Margin={{ max(49, min(85, MenuWidth * 0.075)) }},{{ max(75, min(120, MenuHeight * 0.101)) }},0,0
      - Canvas.ZIndex=10
      - Shadow:=<ThemeShadow />
      - Translation=0,0,16
      - // Recommended heading inside expanded Recommended section
  - target: TextBlock#MoreSuggestionsListHeaderText
    styles:
      - Text=Recent Apps & Files
      - // Header text inside expanded recommended/recent section
  - target: ScrollViewer#MenuFlyoutPresenterScrollViewer > Border > Grid > ScrollContentPresenter > ItemsPresenter > StackPanel
    styles:
      - ChildrenTransitions:=<TransitionCollection><EntranceThemeTransition IsStaggeringEnabled="False" FromHorizontalOffset="-40" FromVerticalOffset="0" /></TransitionCollection>
  - target: Border#ContentBorder@CommonStates > Grid > Border#BackgroundBorder
    styles:
      - BorderThickness=1.5
      - Background@PointerOver:=<SolidColorBrush Color="{ThemeResource StartItemHoverBg}" />
      - Background@Pressed:=<SolidColorBrush Color="{ThemeResource StartItemPressedBg}" />
      - Background@Selected:=<SolidColorBrush Color="{ThemeResource StartItemSelectedBg}" />
      - Background@PointerOverSelected:=<SolidColorBrush Color="{ThemeResource StartItemSelectedBg}" />
      - Background@PressedSelected:=<SolidColorBrush Color="{ThemeResource StartItemPressedBg}" />
      - BorderBrush@PointerOver:=$startItemFluidBorder
      - BorderBrush@Pressed:=$startItemFluidBorder
      - CornerRadius=18
  - target: ListViewItem > Grid@CommonStates > Border#BorderBackground
    styles:
      - BorderThickness=1
      - Background@PointerOver:=<SolidColorBrush Color="{ThemeResource StartItemHoverBg}" />
      - Background@Pressed:=<SolidColorBrush Color="{ThemeResource StartItemPressedBg}" />
      - Background@Selected:=<SolidColorBrush Color="{ThemeResource StartItemSelectedBg}" />
      - Background@PointerOverSelected:=<SolidColorBrush Color="{ThemeResource StartItemSelectedBg}" />
      - Background@PressedSelected:=<SolidColorBrush Color="{ThemeResource StartItemPressedBg}" />
      - BorderBrush@PointerOver:=$startItemFluidBorder
      - BorderBrush@Pressed:=$startItemFluidBorder
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=18
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.12" />
  - target: Border#ContentBorder@CommonStates > Grid#DroppedFlickerWorkaroundWrapper > ContentPresenter#ContentPresenter > ContentControl > Grid#RootGrid > Border#LogoBackgroundPlate > Image#AllAppsItemLogo
    styles:
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.8" ScaleY="0.8" />
      - RenderTransformOrigin=0.5,0.5
  - target: Border#ContentBorder@CommonStates > Grid#DroppedFlickerWorkaroundWrapper > ContentPresenter#ContentPresenter > ContentControl > Grid#RootGrid > Grid#LogoContainer > Image#AllAppsTileLogo
    styles:
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.8" ScaleY="0.8" />
      - RenderTransformOrigin=0.5,0.5
  - target: Border#ContentBorder@CommonStates > Grid#DroppedFlickerWorkaroundWrapper > ContentPresenter > Grid > Grid#LogoContainer > Grid
    styles:
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.8" ScaleY="0.8" />
      - RenderTransformOrigin=0.5,0.5
  - target: Border#dropshadow
    styles:
      - CornerRadius=57
      - Margin=0.3,0,0.3,0
      - Visibility=0
      - BorderThickness=8,9.5,8,8
      - Background:=Transparent
      - Canvas.ZIndex=-1
      - BorderBrush:=<WindhawkBlur BlurAmount="50" TintColor="{ThemeResource DropShadowTint}"/>
  - target: Border#TaskbarSearchBackground
    styles:
      - Visibility=1
      - Background:=Transparent
      - BorderThickness=0
      - CornerRadius=50
  - target: Cortana.UI.Views.CortanaRichSearchBox#SearchTextBox > Grid@CommonStates > Border#BorderElement
    styles:
      - Background:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource SearchCavityTop}" Offset="0.0" /><GradientStop Color="{ThemeResource SearchCavityUpperMid}" Offset="0.3" /><GradientStop Color="{ThemeResource SearchCavityMid}" Offset="0.41" /><GradientStop Color="{ThemeResource SearchCavityLowerMid}" Offset="0.6" /><GradientStop Color="#00000000" Offset="0.8" /><GradientStop Color="#00000000" Offset="1" /></LinearGradientBrush>
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource InnerBevelEdge}" Offset="0" /><GradientStop Color="{ThemeResource InnerBevelCore}" Offset="0.2" /><GradientStop Color="{ThemeResource InnerBevelCore}" Offset="0.8" /><GradientStop Color="{ThemeResource InnerBevelEdge}" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - CornerRadius=19
      - Height={{SearchPageHeight * 0.055}}
      - MaxHeight=42
      - // Inner dark bevel for Search Page search box dual border
  - target: Cortana.UI.Views.RichSearchBoxControl#SearchBoxControl > Grid#RootGrid
    styles:
      - Background:=<WindhawkBlur BlurAmount="18" TintColor="{ThemeResource SearchPageBoxGlassBg}"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource SpecEdgeBright}" Offset="0.0" /><GradientStop Color="{ThemeResource BorderMid69}" Offset="0.5" /><GradientStop Color="{ThemeResource BorderMid3C}" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1.2,1,1.2,1.2
      - CornerRadius=20
      - Height={{SearchPageHeight * 0.055}}
      - MaxHeight=42
      - Shadow:=<ThemeShadow />
      - Translation=0,0,32
  - target: Cortana.UI.Views.RichSearchBoxControl#SearchBoxControl
    styles:
      - HorizontalAlignment=Center
      - Width={{SearchPageWidth * 0.89}}
      - Margin=0,{{SearchPageHeight * 0.03}},0,0
  - target: Grid#InnerContent > Windows.UI.Xaml.Shapes.Rectangle
    styles:
      - Visibility=1
  - target: Grid#TopLevelHeader
    styles:
      - Canvas.ZIndex=10
  - target: Frame#StartFrame
    styles:
      - Grid.Row=0
      - Grid.RowSpan=3
      - Canvas.ZIndex=-1
  - target: GridView#PinnedList > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter
    styles:
      - Margin=0,{{ max(70, min(100, MenuHeight * 0.095)) }},0,0
  - target: ContentPresenter#ZoomedInPresenter > GridView#AllAppsGrid > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter
    styles:
      - Margin=0,{{ max(70, min(100, MenuHeight * 0.095)) }},0,{{ max(70, min(100, MenuHeight * 0.095)) }}
  - target: GridView#RecommendedList > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter
    styles:
      - Margin=0
  - target: Grid#MoreSuggestionsRoot > GridView#RecommendedList > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter, Grid#MoreSuggestionsRoot > Grid > GridView#RecommendedList > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter, Grid#MoreSuggestionsRoot > Grid > * > GridView#RecommendedList > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter
    styles:
      - Margin=0,{{ max(100, min(180, MenuHeight * 0.165)) }},0,{{ max(60, min(100, MenuHeight * 0.1)) }}
      - // Overrides Margin=0 above strictly for the brief 2-column GridView inside MoreSuggestionsRoot to avoid that 0.5 flicker
  - target: GridView#PinnedList > Border > ScrollViewer > Border > Grid > ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid > GridViewItem
    styles:
      - Width=Auto
      - Height=Auto
  - target: StartMenu.PinnedListTile
    styles:
      - Width=Auto
      - Height=Auto
  - target: StartMenu.PinnedListTile > Grid#Root > Grid#LogoContainer
    styles:
      - ActualHeight=>PinAppHyt
      - ActualWidth=>PinAppWid
      - MinHeight=39
      - MinWidth=39
      - MaxHeight=60
      - MaxWidth=60
  - target: StartMenu.PinnedListTile > Grid#Root > Grid#LogoContainer > Image#Logo
    styles:
      - Width=Auto
      - Height=Auto
  - target: Windows.UI.Xaml.Controls.Primitives.ScrollBar
    styles:
      - Visibility=1
  - target: Border#FolderPlate
    styles:
      - Background:=<WindhawkBlur BlurAmount="15" TintColor="{ThemeResource FolderPlateBg}" TintSaturation="1.5"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0.3,0" EndPoint="0.7,1"><GradientStop Color="{ThemeResource SpecEdgeMidBright}" Offset="0.0" /><GradientStop Color="{ThemeResource BorderCore05Soft}" Offset="0.28" /><GradientStop Color="{ThemeResource BorderCore04Mid}" Offset="0.5" /><GradientStop Color="{ThemeResource BorderCore05Soft}" Offset="0.72" /><GradientStop Color="{ThemeResource SpecEdgeMidSilver}" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - CornerRadius=15
      - MinHeight=52
      - MinWidth=55
      - Height={{ max(52, min(100, PinAppHyt * 1.22)) }}
      - Width={{ max(55, min(105, PinAppWid * 1.22)) }}
  - target: FlyoutPresenter
    styles:
      - BorderThickness=0
      - CornerRadius=40
      - Shadow:=<ThemeShadow />
      - Translation=0,0,32
      - Background:=Transparent
  - target: Windows.UI.Xaml.Controls.FlyoutPresenter > Windows.UI.Xaml.Controls.Border
    styles:
      - Background:=Transparent
      - BorderThickness=0
      - CornerRadius=40
      - Padding=0
      - // Bottom default windows 11 theme color layer in accounts flyout.
  - target: AccountControl.View.AccountControlFlyout
    styles:
      - Background:=Transparent
  - target: AccountControl.View.AccountControlFlyout > Grid
    styles:
      - Background:=<WindhawkBlur BlurAmount="6" TintColor="{ThemeResource AccountFlyoutGlassBg}" TintSaturation="1.5"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource SpecEdgeMidBright}" Offset="0.0" /><GradientStop Color="{ThemeResource BorderMid30Soft}" Offset="0.2" /><GradientStop Color="{ThemeResource BorderMid30Soft}" Offset="0.5" /><GradientStop Color="{ThemeResource BorderMid30Soft}" Offset="0.8" /><GradientStop Color="{ThemeResource SpecEdgeMidSilver}" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - CornerRadius=40
      - Padding=0
  - target: AccountControl.View.UserProfileView
    styles:
      - Margin=10
      - Shadow:=<ThemeShadow />
      - Translation=0,0,16
      - Transitions:=<TransitionCollection><EntranceThemeTransition FromHorizontalOffset="0" FromVerticalOffset="18" /></TransitionCollection>
      - // Only the "Account" part in whole flyout without the Microsoft 365 / Cloud storage / view my benefit buttons
  - target: AccountControl.View.UserProfileView > Grid
    styles:
      - Background:=<WindhawkBlur BlurAmount="10" TintColor="{ThemeResource SearchBoxGlassBg}" TintSaturation="1.5" />
      - CornerRadius=40
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource SpecEdgePillTop}" Offset="0.0" /><GradientStop Color="{ThemeResource BorderCore05Med}" Offset="0.28" /><GradientStop Color="{ThemeResource BorderCore04High}" Offset="0.5" /><GradientStop Color="{ThemeResource BorderCore05Med}" Offset="0.72" /><GradientStop Color="{ThemeResource SpecEdgePillBot}" Offset="1" /></LinearGradientBrush>
      - BorderThickness:=1
  - target: AccountControl.View.DeviceOpsView > StackPanel@CommonStates
    styles:
      - Background:=<SolidColorBrush Color="{ThemeResource DeviceOpsBg}"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0.45,0" EndPoint="0.55,1"><GradientStop Color="{ThemeResource SpecEdgePillTop}" Offset="0.0" /><GradientStop Color="{ThemeResource BorderCore05Med}" Offset="0.28" /><GradientStop Color="{ThemeResource BorderCore04High}" Offset="0.5" /><GradientStop Color="{ThemeResource BorderCore05Med}" Offset="0.72" /><GradientStop Color="{ThemeResource SpecEdgePillBot}" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - CornerRadius=20
      - Margin=0,10,15,0
      - Shadow:=<ThemeShadow />
      - Translation=0,0,8
      - Transitions:=<TransitionCollection><EntranceThemeTransition FromHorizontalOffset="0" FromVerticalOffset="12" /></TransitionCollection>
  - target: AccountControl.View.DeviceOpsView > StackPanel@CommonStates > Button
    styles:
      - Margin=0
      - Background:=Transparent
      - CornerRadius=20
  - target: RunUX.ResultsListView#ResultsList > * > Grid#SliderContainer
    styles:
      - MinHeight=25
      - Margin=0
      - // Keeps the taller 26px LiquidGlass2 slider thumb and 20px track from clipping
  - target: RunUX.ResultsListView#ResultsList > * > Grid#HorizontalTemplate
    styles:
      - Margin=0,0,0,0
      - // Fits the 20px inset of the track, which would clip the thumb at the maximum.
  - target: RunUX.ResultsListView#ResultsList > * > Grid#HorizontalTemplate > Microsoft.UI.Xaml.Shapes.Rectangle#HorizontalTrackRect
    styles:
      - Height=20
      - RadiusX=10
      - RadiusY=10
      - Fill:=<SolidColorBrush Color="{ThemeResource SystemChromeAltHighColor}" Opacity="0.2" />
      - Stroke:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource SpecEdgeSoft}" Offset="0.0" /><GradientStop Color="{ThemeResource BorderMid40}" Offset="0.2" /><GradientStop Color="{ThemeResource BorderCore19}" Offset="0.5" /><GradientStop Color="{ThemeResource BorderMid40}" Offset="0.8" /><GradientStop Color="{ThemeResource SpecEdgeSoft}" Offset="1" /></LinearGradientBrush>
      - StrokeThickness=1
      - Margin:=28,0,23,0
      - // Thick frosted glass track matching Control Center slider
  - target: RunUX.ResultsListView#ResultsList > * > Grid#HorizontalTemplate > Microsoft.UI.Xaml.Shapes.Rectangle#HorizontalDecreaseRect
    styles:
      - Height=18
      - RadiusX=10
      - RadiusY=10
      - Margin=28,0,-10,0
      - Fill:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="1" />
      - // Accent progress fill flowing slightly under the translucent pill thumb
  - target: RunUX.ResultsListView#ResultsList > * > Grid#HorizontalTemplate > Microsoft.UI.Xaml.Controls.Primitives.Thumb#HorizontalThumb
    styles:
      - Visibility=Visible
      - Height=26
      - Width=51
      - CornerRadius=12
      - Background:=Transparent
      - // Hides the default inner blue dot and sets the LiquidGlass2 pill size
  - target: RunUX.ResultsListView#ResultsList > * > Grid#HorizontalTemplate > Microsoft.UI.Xaml.Controls.Primitives.Thumb#HorizontalThumb > Border@CommonStates
    styles:
      - CornerRadius=12
      - Background:=<WindhawkBlur BlurAmount="3" TintColor="{ThemeResource SliderThumbBg}" TintSaturation="1.5" />
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource SpecEdgeWhite}" Offset="0.0" /><GradientStop Color="{ThemeResource BorderCore25}" Offset="0.28" /><GradientStop Color="{ThemeResource BorderCore19}" Offset="0.4" /><GradientStop Color="{ThemeResource BorderCore19}" Offset="0.6" /><GradientStop Color="{ThemeResource BorderCore25}" Offset="0.72" /><GradientStop Color="{ThemeResource SpecEdgeWhite}" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - Margin:=-14,0,23,0
      - // 3px narrower than the thumb on each side, which leaves room to grow at the ends of the track.
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1" ScaleY="1" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.08" ScaleY="1.08" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="1.2" ScaleY="0.96" />
      - // LiquidGlass2 pill thumb shell matching Control Center (ScreenBackdrop blur + bright-edge border)
  - target: RunUX.ResultsListView#ResultsList > * > Microsoft.UI.Xaml.IUIElementOverrides#PreviewButton
    styles:
      - CornerRadius=25
      - // Show/Hide preview button (PalettePreviewButton) - full circle radius
  - target: RunUX.ResultsListView#ResultsList > * > Microsoft.UI.Xaml.IUIElementOverrides#PreviewButton > ContentPresenter#ContentPresenter@CommonStates, RunUX.ResultsListView#ResultsList > * > Microsoft.UI.Xaml.IUIElementOverrides#PreviewButton > * > ContentPresenter#ContentPresenter@CommonStates
    styles:
      - CornerRadius=25
      - BorderThickness=1
      - Background:=<SolidColorBrush Color="{ThemeResource CircleBtnNormalBg}" />
      - Background@PointerOver:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.5" />
      - Background@Pressed:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.7" />
      - Background@Checked:=<SolidColorBrush Color="{ThemeResource ComposerSelectedHoverBg}" />
      - Background@CheckedPointerOver:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.55" />
      - Background@CheckedPressed:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.7" />
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Offset="0" Color="{ThemeResource SpecEdgeRowBtn}" /><GradientStop Offset="0.25" Color="{ThemeResource BorderMid39High}" /><GradientStop Offset="0.75" Color="{ThemeResource BorderMid39High}" /><GradientStop Offset="1" Color="{ThemeResource SpecEdgeRowBtn}" /></LinearGradientBrush>
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.1" ScaleY="1.1" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.9" ScaleY="0.9" />
      - RenderTransform@CheckedPointerOver:=<ScaleTransform ScaleX="1.1" ScaleY="1.1" />
      - RenderTransform@CheckedPressed:=<ScaleTransform ScaleX="0.9" ScaleY="0.9" />
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - // Circular glass highlight + accent hover + bounce for Show/Hide preview button
  - target: Microsoft.UI.Xaml.Controls.MenuFlyoutPresenter
    styles:
      - Background:=Transparent
      - SystemBackdrop:=<WindhawkBlur BackgroundSource="ScreenBackdrop" BlurAmount="5" TintColor="{ThemeResource MainGlassBg}" TintSaturation="1.5" FallbackColor="{ThemeResource WinSFallbackBg}" />
      - CornerRadius={{WinSFlyoutHeight==``?33:WinSFlyoutHeight>200?max(45,min(55,WinSFlyoutHeight*0.13)):WinSFlyoutHeight>=80?max(42.5,min(52.5,WinSFlyoutHeight*0.2625)):max(33,min(36,WinSFlyoutHeight*0.45))}}
      - ActualHeight=>WinSFlyoutHeight
      - // WinUI 3 right-click menu popup - true 5px ScreenBackdrop blur matching Start Menu
  - target: Microsoft.UI.Xaml.Controls.MenuFlyoutPresenter > Microsoft.UI.Xaml.Controls.Border
    styles:
      - Background:=Transparent
      - CornerRadius={{WinSFlyoutHeight==``?33:WinSFlyoutHeight>200?max(45,min(55,WinSFlyoutHeight*0.13)):WinSFlyoutHeight>=80?max(42.5,min(52.5,WinSFlyoutHeight*0.2625)):max(33,min(36,WinSFlyoutHeight*0.45))}}
      - // WinUI 3 right-click menu inner border - cleared so the old tint does not stack over WindhawkBlur
  - target: Microsoft.UI.Xaml.Controls.MenuFlyoutPresenter > Microsoft.UI.Xaml.Controls.Border > Microsoft.UI.Xaml.Controls.ScrollViewer#MenuFlyoutPresenterScrollViewer
    styles:
      - CornerRadius={{WinSFlyoutHeight==``?33:WinSFlyoutHeight>200?max(45,min(55,WinSFlyoutHeight*0.13)):WinSFlyoutHeight>=80?max(42.5,min(52.5,WinSFlyoutHeight*0.2625)):max(33,min(36,WinSFlyoutHeight*0.45))}}
      - // WinUI 3 right-click menu scrollviewer - matches clamped outer CornerRadius
  - target: Microsoft.UI.Xaml.Controls.ToolTip
    styles:
      - Background:=Transparent
      - SystemBackdrop:=<WindhawkBlur BackgroundSource="ScreenBackdrop" BlurAmount="5" TintColor="{ThemeResource MainGlassBg}" TintSaturation="1.5" FallbackColor="{ThemeResource WinSFallbackBg}" />
      - // WinUI 3 tooltip popup - true 5px ScreenBackdrop blur matching Start Menu
  - target: Microsoft.UI.Xaml.Controls.ToolTip > Microsoft.UI.Xaml.Controls.ContentPresenter#LayoutRoot
    styles:
      - Background:=Transparent
      - // WinUI 3 tooltip inner root - clears the old solid fallback so WindhawkBlur shows cleanly
  - target: RunUX.SystemComposerControl > Grid#RootGrid > Grid#ClippingAnchor > Grid#AcrylicAnchor
    styles:
      - Opacity=0
      - Margin:=-40
      - CornerRadius:=0
      - // Main Win+S panel backdrop layer
  - target: RunUX.SystemComposerControl > Grid#RootGrid > Grid#ClippingAnchor > Microsoft.UI.Xaml.IUIElementOverrides#PaletteComposerInstance > Grid#BackPlate
    styles:
      - Background:=Transparent
      - BorderThickness=0
      - CornerRadius:=0
      - Margin:=-40,0,-40,0
      - // Outer main panel frame
  - target: RunUX.SystemComposerControl > Grid#RootGrid > Grid#ClippingAnchor > Microsoft.UI.Xaml.IUIElementOverrides#PaletteComposerInstance > Grid#BackPlate > Border#HighContrastBackgroundFix
    styles:
      - CornerRadius:=40
      - Visibility=Visible
      - IsHitTestVisible=False
      - Background:=<WindhawkBlur BackgroundSource="ScreenBackdrop" BlurAmount="7" TintColor="{ThemeResource WinSGlassBg}" TintSaturation="1.5" />
      - Margin=-6,-4,-6,-6
      - BorderThickness:=0.5
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource WinSBorderTop}" Offset="0" /><GradientStop Color="{ThemeResource BorderMid30High}" Offset="0.1" /><GradientStop Color="{ThemeResource BorderCore10High}" Offset="0.3" /><GradientStop Color="{ThemeResource BorderCore10High}" Offset="0.7" /><GradientStop Color="{ThemeResource BorderMid30High}" Offset="0.9" /><GradientStop Color="{ThemeResource SpecEdgeSilverAlt}" Offset="1" /></LinearGradientBrush>
      - Shadow:=<ThemeShadow />
      - Translation=0,0,48
      - // Inner dark bevel layer - negative Margin covers the Padding of BackPlate
  - target: RunUX.SystemComposerControl > Grid#RootGrid > Grid#ClippingAnchor > Microsoft.UI.Xaml.IUIElementOverrides#PaletteComposerInstance > Grid#BackPlate > Microsoft.UI.Xaml.IUIElementOverrides#ComposerStatusControl > Grid > Border
    styles:
      - Background:=<WindhawkBlur BackgroundSource="ScreenBackdrop" BlurAmount="7" TintColor="{ThemeResource WinSGlassBg}" TintSaturation="1.5" />
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource WinSBorderTop}" Offset="0" /><GradientStop Color="{ThemeResource BorderMid30High}" Offset="0.1" /><GradientStop Color="{ThemeResource BorderCore10High}" Offset="0.3" /><GradientStop Color="{ThemeResource BorderCore10High}" Offset="0.7" /><GradientStop Color="{ThemeResource BorderMid30High}" Offset="0.9" /><GradientStop Color="{ThemeResource SpecEdgeSilverAlt}" Offset="1" /></LinearGradientBrush>
      - // "Tip" / status banner wrapper - strips the extra dark box behind the tip text above the search bar
  - target: RunUX.SystemComposerControl > Grid#RootGrid > Grid#ClippingAnchor > Microsoft.UI.Xaml.IUIElementOverrides#PaletteComposerInstance > Grid#BackPlate > Grid#Composer
    styles:
      - Background:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource ComposerCavityTop}" Offset="0.0" /><GradientStop Color="{ThemeResource ComposerCavityUpperMid}" Offset="0.27" /><GradientStop Color="{ThemeResource SearchCavityUpperMid}" Offset="0.45" /><GradientStop Color="{ThemeResource ComposerCavityLowerMid}" Offset="0.62" /><GradientStop Color="#00000000" Offset="0.88" /><GradientStop Color="#00000000" Offset="1" /></LinearGradientBrush>
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource SpecEdgeBright}" Offset="0.0" /><GradientStop Color="{ThemeResource BorderMid69}" Offset="0.5" /><GradientStop Color="{ThemeResource BorderMid3C}" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - CornerRadius=28
      - // Bottom search input container - rounder outer frosted dark pill and gradient rim around the search box
  - target: RunUX.SystemComposerControl > Grid#RootGrid > Grid#ClippingAnchor > Microsoft.UI.Xaml.IUIElementOverrides#PaletteComposerInstance > Grid#BackPlate > Grid#Composer > Microsoft.UI.Xaml.IUIElementOverrides#Entry > Grid@CommonStates > Border#BorderElement
    styles:
      - Background:=Transparent
      - // Inner search TextBox recessed cavity
  - target: RunUX.SystemComposerControl > Microsoft.UI.Xaml.Controls.Grid#RootGrid > Microsoft.UI.Xaml.Controls.Grid#ClippingAnchor > Microsoft.UI.Xaml.IUIElementOverrides#PaletteComposerInstance > Microsoft.UI.Xaml.Controls.Grid#BackPlate > Microsoft.UI.Xaml.Controls.Grid#ComposerCommandBar > Microsoft.UI.Xaml.Controls.StackPanel > Microsoft.UI.Xaml.Controls.Button#PrimaryCommandButton > Microsoft.UI.Xaml.Controls.ContentPresenter#ContentPresenter@CommonStates
    styles:
      - Background:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.65" />
      - Background@PointerOver:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.5" />
      - Background@Pressed:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.8" />
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource SpecEdgeBright}" Offset="0.0" /><GradientStop Color="{ThemeResource BorderMid60High}" Offset="0.17" /><GradientStop Color="{ThemeResource BorderMid39}" Offset="0.27" /><GradientStop Color="{ThemeResource BorderCore20High}" Offset="0.5" /><GradientStop Color="{ThemeResource BorderMid39}" Offset="0.71" /><GradientStop Color="{ThemeResource BorderMid60}" Offset="0.83" /><GradientStop Color="{ThemeResource SpecEdgeSilver}" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - CornerRadius=16
      - FontWeight=Medium
      - Foreground=White
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.1" ScaleY="1.1" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.9" ScaleY="0.9" />
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - // Bottom-right primary action button ("Open" / "Apply") - accent glass pill with hover/press scale
  - target: RunUX.ResultsListView#ResultsList > * > Grid@CommonStates > ContentPresenter#ContentPresenter
    styles:
      - CornerRadius=20
      - BorderThickness=1
      - BackgroundSizing=InnerBorderEdge
      - BorderBrush@PointerOver:=$fluidBorder
      - BorderBrush@Pressed:=$fluidBorder
      - BorderBrush@Selected:=$fluidBorder
      - BorderBrush@PointerOverSelected:=$fluidBorder
      - BorderBrush@PressedSelected:=$fluidBorder
      - // Search result row container - LiquidGlass2 fluid border highlight on hover, press, and selection
  - target: RunUX.ResultsListView#ResultsList > * > Grid@CommonStates > * > Grid#ItemHeaderGrid
    styles:
      - CornerRadius=20
      - Background@PointerOver:=<SolidColorBrush Color="{ThemeResource RowItemHoverBg}" />
      - Background@Pressed:=<SolidColorBrush Color="{ThemeResource RowItemPressedBg}" />
      - Background@Selected:=<SolidColorBrush Color="{ThemeResource RowItemSelectedBg}" />
      - Background@PointerOverSelected:=<SolidColorBrush Color="{ThemeResource RowItemSelectedHoverBg}" />
      - Background@PressedSelected:=<SolidColorBrush Color="{ThemeResource RowItemSelectedPressedBg}" />
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
      - // Result row header surface - frosted glass highlight fill matching LiquidGlass2 states
  - target: RunUX.ResultsListView#ResultsList > * > Button#PreviewButton, RunUX.ResultsListView#ResultsList > * > Button#MoreActionsButton, RunUX.ResultsListView#ResultsList > * > Button#ActionButton, RunUX.ResultsListView#ResultsList > * > Button#AttachButton
    styles:
      - CornerRadius=25
      - // Right-side inline row buttons (preview chevron, More actions ..., open/action, attach) - full circle radius
  - target: RunUX.ResultsListView#ResultsList > * > Button#PreviewButton > ContentPresenter#ContentPresenter@CommonStates, RunUX.ResultsListView#ResultsList > * > Button#MoreActionsButton > ContentPresenter#ContentPresenter@CommonStates, RunUX.ResultsListView#ResultsList > * > Button#ActionButton > ContentPresenter#ContentPresenter@CommonStates, RunUX.ResultsListView#ResultsList > * > Button#AttachButton > ContentPresenter#ContentPresenter@CommonStates
    styles:
      - CornerRadius=25
      - BorderThickness=1
      - Background:=<SolidColorBrush Color="{ThemeResource CircleBtnNormalBg}"/>
      - Background@PointerOver:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.6"/>
      - Background@Pressed:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.75"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Offset="0" Color="{ThemeResource SpecEdgeRowBtn}" /><GradientStop Offset="0.25" Color="{ThemeResource BorderMid39High}" /><GradientStop Offset="0.75" Color="{ThemeResource BorderMid39High}" /><GradientStop Offset="1" Color="{ThemeResource SpecEdgeRowBtn}" /></LinearGradientBrush>
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.1" ScaleY="1.1" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.9" ScaleY="0.9" />
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - // Circular glass highlight + subtle scale on hover/press for each right-side row icon button
  - target: RunUX.ResultsListView#ResultsList > * > Border#CardSurface
    styles:
      - Background:=<SolidColorBrush Color="{ThemeResource PinnedListBg}" />
      - BorderBrush:=$fluidBorder
      - BorderThickness=1
      - CornerRadius=25
      - // Rich preview / expanded answer card surface inside result items - frosted glass fill with LiquidGlass2 fluid border
  - target: RunUX.SystemComposerControl > Grid#RootGrid > Grid#ClippingAnchor > Microsoft.UI.Xaml.IUIElementOverrides#PaletteComposerInstance > Grid#BackPlate > Border#NavigationBar > Grid > Button#NavigationBackButton
    styles:
      - CornerRadius=16
      - // Win+S top-left navigation back button - full circular radius
  - target: RunUX.SystemComposerControl > Grid#RootGrid > Grid#ClippingAnchor > Microsoft.UI.Xaml.IUIElementOverrides#PaletteComposerInstance > Grid#BackPlate > Border#NavigationBar > Grid > Button#NavigationBackButton > ContentPresenter#ContentPresenter@CommonStates
    styles:
      - CornerRadius=16
      - BorderThickness=1
      - Background:=<SolidColorBrush Color="{ThemeResource RowItemHoverBg}" />
      - Background@PointerOver:=<SolidColorBrush Color="{ThemeResource CircleBtnHoverBg}" />
      - Background@Pressed:=<SolidColorBrush Color="{ThemeResource CircleBtnPressedBg}" />
      - BorderBrush:=$fluidBorder
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.06" ScaleY="1.06" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.94" ScaleY="0.94" />
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - // Frosted circular glass + hover/press bounce for Win+S back button
  - target: RunUX.SystemComposerControl > Grid#RootGrid > Grid#ClippingAnchor > Microsoft.UI.Xaml.IUIElementOverrides#PaletteComposerInstance > Grid#BackPlate > Border#NavigationBar > Grid > Microsoft.UI.Xaml.IUIElementOverrides#CategoryFilterButton
    styles:
      - CornerRadius=16
      - // Win+S top-right category filter dropdown button - pill radius
  - target: RunUX.SystemComposerControl > Grid#RootGrid > Grid#ClippingAnchor > Microsoft.UI.Xaml.IUIElementOverrides#PaletteComposerInstance > Grid#BackPlate > Border#NavigationBar > Grid > Microsoft.UI.Xaml.IUIElementOverrides#CategoryFilterButton > Grid@CommonStates
    styles:
      - CornerRadius=16
      - BorderThickness=1
      - Background:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.32" />
      - Background@PointerOver:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.48" />
      - Background@Pressed:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.62" />
      - BorderBrush:=$fluidBorder
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.04" ScaleY="1.04" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.95" ScaleY="0.95" />
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - // Low-opacity accent glass pill + hover/press bounce for Win+S category filter button
  - target: RunUX.ResultsListView#ResultsList > * > Grid#CardFrame > Canvas > Microsoft.UI.Xaml.Shapes.Path#CardFrameFill
    styles:
      - Visibility=Collapsed
      - // Hides the hardcoded small-radius Path shape behind expanded cards
  - target: RunUX.ResultsListView#ResultsList > * > Grid#CardFrame
    styles:
      - CornerRadius=25
      - Background:=<SolidColorBrush Color="{ThemeResource CardFrameBg}" />
      - // Replaces CardFrameFill with a properly rounded frosted container around expanded cards
  - target: RunUX.ResultsListView#ResultsList > * > Border#FlatCardSurfaceFill
    styles:
      - CornerRadius=25
      - // Ensures the inner flat card fill matches CardSurface corner radius
  - target: Microsoft.UI.Xaml.Controls.MenuFlyoutPresenter > * > Microsoft.UI.Xaml.Controls.StackPanel#ButtonPanel > Microsoft.UI.Xaml.IUIElementOverrides#PositiveFeedbackButton, Microsoft.UI.Xaml.Controls.MenuFlyoutPresenter > * > Microsoft.UI.Xaml.Controls.StackPanel#ButtonPanel > Microsoft.UI.Xaml.IUIElementOverrides#NegativeFeedbackButton, Microsoft.UI.Xaml.Controls.MenuFlyoutPresenter > * > Microsoft.UI.Xaml.Controls.StackPanel#ButtonPanel > Feedback.ThumbToggleButton#PositiveFeedbackButton, Microsoft.UI.Xaml.Controls.MenuFlyoutPresenter > * > Microsoft.UI.Xaml.Controls.StackPanel#ButtonPanel > Feedback.ThumbToggleButton#NegativeFeedbackButton
    styles:
      - CornerRadius=25
      - // Circular radius for Like / Dislike feedback buttons in Win+S menu flyouts
  - target: Microsoft.UI.Xaml.Controls.MenuFlyoutPresenter > * > Microsoft.UI.Xaml.Controls.StackPanel#ButtonPanel > * > Microsoft.UI.Xaml.Controls.ContentPresenter#ContentPresenter@CommonStates
    styles:
      - CornerRadius=25
      - BorderThickness=1
      - Background:=<SolidColorBrush Color="{ThemeResource RowItemHoverBg}" />
      - Background@PointerOver:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.5" />
      - Background@Pressed:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.7" />
      - Background@Checked:=<SolidColorBrush Color="{ThemeResource RowItemHoverBg}" />
      - Background@CheckedPointerOver:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.5" />
      - Background@CheckedPressed:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.7" />
      - BorderBrush:=$fluidBorder
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.08" ScaleY="1.08" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.94" ScaleY="0.94" />
      - RenderTransform@CheckedPointerOver:=<ScaleTransform ScaleX="1.08" ScaleY="1.08" />
      - RenderTransform@CheckedPressed:=<ScaleTransform ScaleX="0.94" ScaleY="0.94" />
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - // Circular neutral glass highlight and hover/press bounce for Like / Dislike feedback buttons
  - target: RunUX.ResultsListView#ResultsList > * > ContentPresenter#RenderedCard > * > Button, RunUX.ResultsListView#ResultsList > * > ContentPresenter#RenderedCardVisual > * > Button
    styles:
      - CornerRadius=14
      - // Clickable path / action button inside expanded Adaptive Cards - pill radius
  - target: RunUX.ResultsListView#ResultsList > * > ContentPresenter#RenderedCard > * > Button[HorizontalAlignment=2], RunUX.ResultsListView#ResultsList > * > ContentPresenter#RenderedCardVisual > * > Button[HorizontalAlignment=2]
    styles:
      - Margin=14,0,0,0
      - // Leaves room for the path button to grow to the left on hover when the path fills the row
  - target: RunUX.ResultsListView#ResultsList > * > ContentPresenter#RenderedCard > * > Button > Grid#RootGrid, RunUX.ResultsListView#ResultsList > * > ContentPresenter#RenderedCardVisual > * > Button > Grid#RootGrid
    styles:
      - CornerRadius=20
      - // Hover fill of the full-width button of web cards ("Learn more") - same radius as its border
  - target: RunUX.ResultsListView#ResultsList > * > ContentPresenter#RenderedCard > * > Button > ContentPresenter#ContentPresenter@CommonStates, RunUX.ResultsListView#ResultsList > * > ContentPresenter#RenderedCardVisual > * > Button > ContentPresenter#ContentPresenter@CommonStates
    styles:
      - CornerRadius=14
      - BorderThickness=1
      - Padding=10,2,10,3.5
      - Background:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.45" />
      - Background@PointerOver:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.6" />
      - Background@Pressed:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.75" />
      - BorderBrush:=$fluidBorder
      - Margin:=0,0,4,0
      - RenderTransformOrigin=0.75,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.05" ScaleY="1.05" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.95" ScaleY="0.95" />
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - // Accent glass pill fill and hover/press bounce for clickable file paths inside expanded Adaptive cards
themeResourceVariables:
  - AccentColor@Dark={ThemeResource SystemAccentColorLight1}
  - AccentColor@Light={ThemeResource SystemAccentColorDark1}
  - HoverGlassTint@Dark={ThemeResource SystemChromeMediumColor}
  - HoverGlassTint@Light=#1C181E26
  - StartItemHoverBg@Dark={ThemeResource ControlFillColorDefault}
  - StartItemHoverBg@Light=#32EEF2F8
  - StartItemPressedBg@Dark={ThemeResource ControlFillColorSecondary}
  - StartItemPressedBg@Light=#22DCE2EC
  - StartItemSelectedBg@Dark={ThemeResource ControlFillColorDefault}
  - StartItemSelectedBg@Light=#3CEEF2F8
  - WinSBorderTop@Dark=#70C1C1C1
  - WinSBorderTop@Light=#D9FFFFFF
  - MainGlassBg@Dark=#1A000000
  - MainGlassBg@Light=#1CEEF2F6
  - FolderFlyoutGlassBg@Dark=#0D000000
  - FolderFlyoutGlassBg@Light=#10EEF2F6
  - TitlePillGlassBg@Dark=#10151515
  - TitlePillGlassBg@Light=#24E4E8EE
  - BottomTrayGlassBg@Dark=#3E4A4A4A
  - BottomTrayGlassBg@Light=#30DCE2EA
  - SearchPageGlassBg@Dark=#1F000000
  - SearchPageGlassBg@Light=#1AEAF0F6
  - DropShadowTint@Dark=#100F0F0F
  - DropShadowTint@Light=#18000000
  - TextBoxGlassBg@Dark=#15151515
  - TextBoxGlassBg@Light=#28E2E6EC
  - DropDownGlassBg@Dark=#20151515
  - DropDownGlassBg@Light=#26DFE4EC
  - CategoryFlyoutBg@Dark=#50202020
  - CategoryFlyoutBg@Light=#4CE8ECF2
  - FolderTileNormalBg@Dark=#10909090
  - FolderTileNormalBg@Light=#20DFE4EC
  - FolderTileHoverBg@Dark=#19FFFFFF
  - FolderTileHoverBg@Light=#38FFFFFF
  - PinnedListBg@Dark=#39151515
  - PinnedListBg@Light=#24D8DEE8
  - DialogButtonText@Dark=#FFFFFFFF
  - DialogButtonText@Light=#E4000000
  - SecondaryBtnBg@Dark=#25FFFFFF
  - SecondaryBtnBg@Light=#2CE4E8EE
  - SearchBoxGlassBg@Dark=#19292929
  - SearchBoxGlassBg@Light=#24DFE4EC
  - SearchPageBoxGlassBg@Dark=#193A3A3A
  - SearchPageBoxGlassBg@Light=#28DCE2EA
  - FolderPlateBg@Dark=#103A3A3A
  - FolderPlateBg@Light=#22DCE2EA
  - AccountFlyoutGlassBg@Dark=#353A3A3A
  - AccountFlyoutGlassBg@Light=#3CE4E8EE
  - DeviceOpsBg@Dark=#49292929
  - DeviceOpsBg@Light=#2CD8DEE8
  - SliderThumbBg@Dark=#30CCCCCC
  - SliderThumbBg@Light=#88F5F7FA
  - WinSGlassBg@Dark=#20202020
  - WinSGlassBg@Light=#6BE8EDF5
  - WinSFallbackBg@Dark=#E6181818
  - WinSFallbackBg@Light=#D8E8ECF2
  - CardFrameBg@Dark=#16B0B0B0
  - CardFrameBg@Light=#1AD8DEE8
  - SearchCavityTop@Dark=#6F000000
  - SearchCavityTop@Light=#24000000
  - SearchCavityUpperMid@Dark=#40000000
  - SearchCavityUpperMid@Light=#14000000
  - SearchCavityMid@Dark=#30000000
  - SearchCavityMid@Light=#0A000000
  - SearchCavityLowerMid@Dark=#10000000
  - SearchCavityLowerMid@Light=#04000000
  - ComposerCavityTop@Dark=#A0000000
  - ComposerCavityTop@Light=#18000000
  - ComposerCavityUpperMid@Dark=#60000000
  - ComposerCavityUpperMid@Light=#0D000000
  - ComposerCavityLowerMid@Dark=#29000000
  - ComposerCavityLowerMid@Light=#04000000
  - RowItemHoverBg@Dark=#24FFFFFF
  - RowItemHoverBg@Light=#14181E26
  - RowItemPressedBg@Dark=#18FFFFFF
  - RowItemPressedBg@Light=#22181E26
  - RowItemSelectedBg@Dark=#1EFFFFFF
  - RowItemSelectedBg@Light=#1C181E26
  - RowItemSelectedHoverBg@Dark=#2CFFFFFF
  - RowItemSelectedHoverBg@Light=#26181E26
  - RowItemSelectedPressedBg@Dark=#1CFFFFFF
  - RowItemSelectedPressedBg@Light=#2E181E26
  - ComposerSelectedHoverBg@Dark=#33FFFFFF
  - ComposerSelectedHoverBg@Light=#26181E26
  - CircleBtnNormalBg@Dark=#28FFFFFF
  - CircleBtnNormalBg@Light=#28E2E6EE
  - CircleBtnHoverBg@Dark=#38FFFFFF
  - CircleBtnHoverBg@Light=#22181E26
  - CircleBtnPressedBg@Dark=#1AFFFFFF
  - CircleBtnPressedBg@Light=#30181E26
  - MainBorderEdge@Dark=#70909090
  - MainBorderEdge@Light=#8CFFFFFF
  - MainBorderCore@Dark=#10404040
  - MainBorderCore@Light=#2620242C
  - FluidBorderTop@Dark=#2FFFFFFF
  - FluidBorderTop@Light=#8CFFFFFF
  - FluidBorderMid1@Dark=#1AFFFFFF
  - FluidBorderMid1@Light=#38FFFFFF
  - FluidBorderMid2@Dark=#1AF0F0F0
  - FluidBorderMid2@Light=#201E242C
  - FluidBorderBottom@Dark=#2F707070
  - FluidBorderBottom@Light=#2C1E242C
  - StartItemBorderTop@Dark=#2FFFFFFF
  - StartItemBorderTop@Light=#50FFFFFF
  - StartItemBorderMid1@Dark=#1AFFFFFF
  - StartItemBorderMid1@Light=#20FFFFFF
  - StartItemBorderMid2@Dark=#1AF0F0F0
  - StartItemBorderMid2@Light=#201E242C
  - StartItemBorderBottom@Dark=#2F707070
  - StartItemBorderBottom@Light=#201E242C
  - InnerBevelLightEdge@Dark=#10101010
  - InnerBevelLightEdge@Light=#16000000
  - InnerBevelEdge@Dark=#19101010
  - InnerBevelEdge@Light=#1C000000
  - InnerBevelCore@Dark=#30101010
  - InnerBevelCore@Light=#2C000000
  - InnerBevelDeepCore@Dark=#60101010
  - InnerBevelDeepCore@Light=#3A000000
  - SpecEdgeBright@Dark=#70D3D3D3
  - SpecEdgeBright@Light=#94FFFFFF
  - SpecEdgeSilver@Dark=#70C1C1C1
  - SpecEdgeSilver@Light=#85FFFFFF
  - SpecEdgeSilverAlt@Dark=#70C3C3C3
  - SpecEdgeSilverAlt@Light=#D9FFFFFF
  - SpecEdgeSoftSilver@Dark=#70B0B0B0
  - SpecEdgeSoftSilver@Light=#7AFFFFFF
  - SpecEdgeWhite@Dark=#90FFFFFF
  - SpecEdgeWhite@Light=#A6FFFFFF
  - SpecEdgeFolderTop@Dark=#69B5B5B5
  - SpecEdgeFolderTop@Light=#8EFFFFFF
  - SpecEdgePillTop@Dark=#5FBFBFBF
  - SpecEdgePillTop@Light=#85FFFFFF
  - SpecEdgePillBot@Dark=#5FB5B5B5
  - SpecEdgePillBot@Light=#78FFFFFF
  - SpecEdgeMidBright@Dark=#58BFBFBF
  - SpecEdgeMidBright@Light=#80FFFFFF
  - SpecEdgeMidSilver@Dark=#58B5B5B5
  - SpecEdgeMidSilver@Light=#78FFFFFF
  - SpecEdgeMidSoft@Dark=#58B1B1B1
  - SpecEdgeMidSoft@Light=#73FFFFFF
  - SpecEdgeMidAlt@Dark=#58AFAFAF
  - SpecEdgeMidAlt@Light=#73FFFFFF
  - SpecEdgeFlyoutBot@Dark=#55C3C3C3
  - SpecEdgeFlyoutBot@Light=#75FFFFFF
  - SpecEdgeSubtleBot@Dark=#50ACACAC
  - SpecEdgeSubtleBot@Light=#6EFFFFFF
  - SpecEdgeSoft@Dark=#49D3D3D3
  - SpecEdgeSoft@Light=#6BFFFFFF
  - SpecEdgeGentleTop@Dark=#40B5B5B5
  - SpecEdgeGentleTop@Light=#6BFFFFFF
  - SpecEdgeGentleMid@Dark=#40B1B1B1
  - SpecEdgeGentleMid@Light=#66FFFFFF
  - SpecEdgeGentleBot@Dark=#40ACACAC
  - SpecEdgeGentleBot@Light=#61FFFFFF
  - SpecEdgeRowBtn@Dark=#60C1C1C1
  - SpecEdgeRowBtn@Light=#82FFFFFF
  - BorderMid69@Dark=#50696969
  - BorderMid69@Light=#2E242A32
  - BorderMid60High@Dark=#59606060
  - BorderMid60High@Light=#32242A32
  - BorderMid60@Dark=#50606060
  - BorderMid60@Light=#2A242A32
  - BorderMid40High@Dark=#69404040
  - BorderMid40High@Light=#341C2026
  - BorderMid40@Dark=#50404040
  - BorderMid40@Light=#281C2026
  - BorderMid40Soft@Dark=#40404040
  - BorderMid40Soft@Light=#221C2026
  - BorderMid3C@Dark=#653C3C3C
  - BorderMid3C@Light=#381C2026
  - BorderMid39High@Dark=#60393939
  - BorderMid39High@Light=#321C2026
  - BorderMid39Med@Dark=#59393939
  - BorderMid39Med@Light=#2E1C2026
  - BorderMid39@Dark=#50393939
  - BorderMid39@Light=#2A1C2026
  - BorderMid30High@Dark=#60303030
  - BorderMid30High@Light=#85D4DCE8
  - BorderMid30@Dark=#50303030
  - BorderMid30@Light=#2A1A1E24
  - BorderMid30Soft@Dark=#10303030
  - BorderMid30Soft@Light=#1C1A1E24
  - BorderMid69Soft@Dark=#10696969
  - BorderMid69Soft@Light=#1E242A32
  - BorderCore29@Dark=#60292929
  - BorderCore29@Light=#36181C22
  - BorderCore25@Dark=#50252525
  - BorderCore25@Light=#2C20262E
  - BorderCore20High@Dark=#60202020
  - BorderCore20High@Light=#36181C22
  - BorderCore20@Dark=#50202020
  - BorderCore20@Light=#30181C22
  - BorderCore19@Dark=#60191919
  - BorderCore19@Light=#34181C22
  - BorderCore10High@Dark=#70101010
  - BorderCore10High@Light=#5CA6B0BE
  - BorderCore10@Dark=#50101010
  - BorderCore10@Light=#3214181E
  - BorderCore05Deep@Dark=#3F050505
  - BorderCore05Deep@Light=#2E14181E
  - BorderCore05Med@Dark=#2F050505
  - BorderCore05Med@Light=#2814181E
  - BorderCore05Low@Dark=#21050505
  - BorderCore05Low@Light=#2414181E
  - BorderCore05Soft@Dark=#1F050505
  - BorderCore05Soft@Light=#2214181E
  - BorderCore05Light@Dark=#1B050505
  - BorderCore05Light@Light=#2014181E
  - BorderCore05Subtle@Dark=#15050505
  - BorderCore05Subtle@Light=#1C14181E
  - BorderCore05Faint@Dark=#10050505
  - BorderCore05Faint@Light=#1814181E
  - BorderCore04Max@Dark=#90040404
  - BorderCore04Max@Light=#4214181E
  - BorderCore04Deep@Dark=#6F040404
  - BorderCore04Deep@Light=#3A14181E
  - BorderCore04High@Dark=#5F040404
  - BorderCore04High@Light=#3414181E
  - BorderCore04Med@Dark=#59040404
  - BorderCore04Med@Light=#3014181E
  - BorderCore04Mid@Dark=#50040404
  - BorderCore04Mid@Light=#2C14181E
  - BorderCore04Soft@Dark=#40040404
  - BorderCore04Soft@Light=#2614181E
  - BorderCore04Faint@Dark=#10040404
  - BorderCore04Faint@Light=#1C14181E
webContentStyles:
  - target: '*'
    styles:
      - 'transition: background-color 0.083s ease-in-out !important'
  - target: .zeroInput19H1 [role="heading"]:not(.groupHeader):not(.groupTitle):not(:has([role="heading"])), .zeroInput19H1 h2, .zeroInput19H1 .headerTitle, .zeroInput19H1 .recentHeader
    styles:
      - 'background-color: rgba(20, 20, 20, 0.4) !important'
      - 'border: 1.5px solid rgba(180, 180, 180, 0.5) !important'
      - 'border-radius: 50px !important'
      - 'padding: 6px 16px !important'
      - 'width: fit-content !important'
      - 'flex: 0 0 auto !important'
      - 'margin-top: 4px !important'
      - 'margin-right: auto !important'
      - 'color: white !important'
      - // Pill styling for "Recent searches" (hugs text without pulling right buttons left)
  - target: li:has(> .suggestion), li:has(> .suggContainer), .suggContainer, .suggDetailsContainer, .suggestion:not(.groupHeader) > *:not(button), .suggestion:not(.groupHeader) > [role="button"]:has(img), .suggestion:not(.groupHeader) > [role="button"]:has(button), .suggestion:not(.groupHeader) > [role="button"]:has([role="button"]), .suggestion::before, .suggestion::after, .suggContainer::before, .suggContainer::after
    styles:
      - 'background-color: transparent !important'
      - 'background: transparent !important'
      - 'border: none !important'
      - 'box-shadow: none !important'
      - // Strips duplicate inner/outer row borders and default square hover layers
  - target: .suggestion:not(.groupHeader)
    styles:
      - 'border-radius: 18px !important'
      - 'border: 1px solid transparent !important'
      - 'overflow: hidden !important'
      - 'transition: background-color 0.083s ease-in-out, border-color 0.083s ease-in-out, box-shadow 0.083s ease-in-out !important'
      - // Single clean rounded layer for search & recent items
  - target: html body .suggestion:not(.groupHeader):hover, html body .suggestion:not(.groupHeader)[aria-selected="true"], html body .suggestion:not(.groupHeader).selected, html body .suggestion:not(.groupHeader).active
    styles:
      - 'box-shadow: inset 0 0 0 100px rgba(255, 255, 255, 0.16) !important'
      - 'border: 1px solid rgba(220, 220, 220, 0.35) !important'
      - 'border-radius: 18px !important'
      - // Frosted whitish Liquid Glass hover & active highlight (bypasses Windows background override)
  - target: .suggestion:not(.groupHeader):hover, .suggestion:not(.groupHeader)[aria-selected="true"], .suggestion:not(.groupHeader).selected, .suggestion:not(.groupHeader).active
    styles:
      - 'background: rgba(255, 255, 255, 0.11) !important'
      - 'background-color: rgba(255, 255, 255, 0.11) !important'
      - 'border: 1px solid rgba(220, 220, 220, 0.30) !important'
      - 'border-radius: 18px !important'
      - // Frosted whitish Liquid Glass hover & active highlight on apps/recent searches
  - target: html body .groupHeader.selectable:hover, html body .groupHeader.selectable[aria-selected="true"]
    styles:
      - 'background: rgba(255, 255, 255, 0.11) !important'
      - 'border-radius: 18px !important'
      - // Same highlight for group headers with a "See more" link
  - target: .suggestion :where(button, [role="button"]):where(:not(:has(img)):not(:has(button)):not(:has([role="button"])):not(:has(.details)):not(:has(.primaryText)))
    styles:
      - 'border-radius: 999px !important'
      - 'border: 1px solid transparent !important'
      - 'background-color: transparent !important'
      - 'overflow: hidden !important'
      - 'transition: background-color 0.083s ease-in-out, border-color 0.083s ease-in-out !important'
      - // Circular shape strictly for leaf inline Run as admin / Pin / Close (X) buttons
  - target: .suggestion :where(button, [role="button"]):where(:not(:has(img)):not(:has(button)):not(:has([role="button"])):not(:has(.details)):not(:has(.primaryText))):hover
    styles:
      - 'background-color: color-mix(in srgb, AccentColor 32%, transparent) !important'
      - 'border-radius: 999px !important'
      - 'border: 1px solid color-mix(in srgb, AccentColor 60%, rgba(210, 210, 210, 0.35)) !important'
      - 'margin-right: 1px !important'
      - // Low-opacity accent circular hover pill for inline Run as admin / Pin buttons
  - target: .suggestion :where(button, [role="button"]):where(:not(:has(img)):not(:has(button)):not(:has([role="button"])):not(:has(.details)):not(:has(.primaryText))):active
    styles:
      - 'background-color: color-mix(in srgb, AccentColor 52%, transparent) !important'
      - 'border-radius: 999px !important'
      - 'border: 1px solid color-mix(in srgb, AccentColor 75%, rgba(255, 255, 255, 0.4)) !important'
      - 'margin-right: 1px !important'
      - // Deeper accent circular click state for inline Run as admin / Pin buttons
  - target: html body .suggestion .removeIcon:hover, html body .suggestion .removeIcon button:hover, html body .suggestion button:has(.removeIcon):hover, html body .suggestion button[aria-label*="Remove" i]:hover, html body .suggestion button[aria-label*="Delete" i]:hover, html body .suggestion button[title*="Remove" i]:hover, html body .suggestion button[title*="Delete" i]:hover, html body .suggestion [role="button"][aria-label*="Remove" i]:hover, html body .suggestion [role="button"][aria-label*="Delete" i]:hover
    styles:
      - 'background-color: rgba(196, 43, 28, 0.45) !important'
      - 'border-radius: 999px !important'
      - 'border: 1px solid rgba(255, 110, 95, 0.60) !important'
      - 'margin-right: 1px !important'
      - // Low-opacity reddish circular hover pill strictly for the Close/Remove (X) button
  - target: html body .suggestion .removeIcon:active, html body .suggestion .removeIcon button:active, html body .suggestion button:has(.removeIcon):active, html body .suggestion button[aria-label*="Remove" i]:active, html body .suggestion button[aria-label*="Delete" i]:active, html body .suggestion button[title*="Remove" i]:active, html body .suggestion button[title*="Delete" i]:active, html body .suggestion [role="button"][aria-label*="Remove" i]:active, html body .suggestion [role="button"][aria-label*="Delete" i]:active
    styles:
      - 'background-color: rgba(154, 27, 18, 0.68) !important'
      - 'border-radius: 999px !important'
      - 'border: 1px solid rgba(255, 130, 115, 0.78) !important'
      - 'margin-right: 1px !important'
      - // Deeper crimson click state strictly for the Close/Remove (X) button
  - target: html body .suggestion :where(button, [role="button"]):where(:not(:has(img)):not(:has(button)):not(:has([role="button"])):not(:has(.details)):not(:has(.primaryText)))::before, html body .suggestion :where(button, [role="button"]):where(:not(:has(img)):not(:has(button)):not(:has([role="button"])):not(:has(.details)):not(:has(.primaryText)))::after, html body .suggestion :where(button, [role="button"]):where(:not(:has(img)):not(:has(button)):not(:has([role="button"])):not(:has(.details)):not(:has(.primaryText))) *, html body .suggestion :where(button, [role="button"]):where(:not(:has(img)):not(:has(button)):not(:has([role="button"])):not(:has(.details)):not(:has(.primaryText))) *:hover, html body .suggestion :where(button, [role="button"]):where(:not(:has(img)):not(:has(button)):not(:has([role="button"])):not(:has(.details)):not(:has(.primaryText))) *:focus, html body .suggestion :where(button, [role="button"]):where(:not(:has(img)):not(:has(button)):not(:has([role="button"])):not(:has(.details)):not(:has(.primaryText))) *::before, html body .suggestion :where(button, [role="button"]):where(:not(:has(img)):not(:has(button)):not(:has([role="button"])):not(:has(.details)):not(:has(.primaryText))) *::after
    styles:
      - 'background-color: transparent !important'
      - 'background: transparent !important'
      - 'border: none !important'
      - 'box-shadow: none !important'
      - 'outline: none !important'
      - 'border-radius: 999px !important'
      - // Clears inner square hover/focus plate & pseudo-elements inside inline action buttons
  - target: li.rightHeaderButtons, li.rightHeaderButtons.itemTooltip
    styles:
      - 'background-color: rgba(20, 20, 20, 0.38) !important'
      - 'border: 1px solid rgba(185, 185, 185, 0.35) !important'
      - 'border-radius: 50% !important'
      - 'margin-top: 6px !important'
      - 'margin-left: 3px !important'
      - 'overflow: hidden !important'
      - 'transition: background-color 0.083s ease-in-out, transform 0.1s ease-in-out !important'
      - // Top-right account/options & search settings gear buttons
  - target: li.rightHeaderButtons:hover, li.rightHeaderButtons.itemTooltip:hover
    styles:
      - 'background-color: rgba(60, 60, 60, 0.5) !important'
      - 'border: 1px solid rgba(220, 220, 220, 0.5) !important'
      - 'transform: scale(1.04) !important'
      - // Hover state for top-right search header buttons
  - target: html body li.rightHeaderButtons > *, html body li.rightHeaderButtons a, html body li.rightHeaderButtons button, html body li.rightHeaderButtons div, html body li.rightHeaderButtons span, html body li.rightHeaderButtons a:hover, html body li.rightHeaderButtons button:hover, html body li.rightHeaderButtons div:hover, html body li.rightHeaderButtons span:hover, html body li.rightHeaderButtons a:focus, html body li.rightHeaderButtons button:focus, html body li.rightHeaderButtons *::before, html body li.rightHeaderButtons *::after, html body li.rightHeaderButtons *:hover::before, html body li.rightHeaderButtons *:hover::after
    styles:
      - 'background-color: transparent !important'
      - 'background: transparent !important'
      - 'border: none !important'
      - 'outline: none !important'
      - 'box-shadow: none !important'
      - 'border-radius: 50% !important'
      - // Clears square inner hover/focus plate inside top-right profile & settings buttons
  - target: '.darkTheme #menuContainer, #menuContainer, #menuContainer > div, #menuContainer::before, #menuContainer::after'
    styles:
      - 'background: transparent !important'
      - 'background-color: transparent !important'
      - 'backdrop-filter: none !important'
      - 'border: none !important'
      - 'padding: 0 !important'
      - 'box-shadow: none !important'
      - // Clears outer menuContainer wrapper so it doesn't double-layer behind context menus
  - target: '.darkTheme .contextMenu, .contextMenu, .darkTheme ul.contextMenu, ul.contextMenu, .darkTheme [role="menu"], [role="menu"], #qfPreviewPane [role="menu"], #localPane [role="menu"]'
    styles:
      - 'background: rgba(20, 20, 20, 0.55) !important'
      - 'background-color: rgba(40, 40, 40, 0.85) !important'
      - 'backdrop-filter: blur(18px) saturate(150%) !important'
      - 'border: 1px solid rgba(190, 190, 190, 0.38) !important'
      - 'border-radius: 22px !important'
      - 'padding: 6px !important'
      - 'box-shadow: 0 10px 30px rgba(0, 0, 0, 0.45) !important'
      - // Translucent neutral Liquid Glass for right-click menus and the Options dropdown (zero accent)
  - target: .contextMenu::before, .contextMenu::after, ul.contextMenu::before, ul.contextMenu::after, [role="menu"]::before, [role="menu"]::after
    styles:
      - 'display: none !important'
      - // Removes default square backdrop pseudo-elements behind rounded menus
  - target: .contextMenu li, ul.contextMenu li, .contextMenu [role="menuitem"], .contextMenu button, [role="menu"] li, [role="menu"] [role="menuitem"], [role="menu"] button
    styles:
      - 'background: transparent !important'
      - 'background-color: transparent !important'
      - 'border-radius: 13px !important'
      - 'margin: 2px 0 !important'
      - 'border: 1px solid transparent !important'
      - 'color: white !important'
      - // Neutral transparent items inside right-click and Options menus (zero accent)
  - target: '[role="menu"] .actionMenu__overflowItem'
    styles:
      - 'width: 100% !important'
      - // Makes up for the side margins removed above, which the default width leaves room for
  - target: .contextMenu li:hover, .contextMenu li.selected, ul.contextMenu li:hover, ul.contextMenu li.selected, .contextMenu [role="menuitem"]:hover, .contextMenu button:hover, [role="menu"] li:hover, [role="menu"] [role="menuitem"]:hover, [role="menu"] button:hover
    styles:
      - 'background: rgba(255, 255, 255, 0.14) !important'
      - 'background-color: rgba(255, 255, 255, 0.14) !important'
      - 'border: 1px solid rgba(210, 210, 210, 0.28) !important'
      - // Neutral whitish hover pill inside right-click and Options menus
  - target: .groupContainer:first-of-type .groupTitle
    styles:
      - 'background-color: rgba(20, 20, 20, 0.4) !important'
      - 'border: 1.5px solid rgba(180, 180, 180, 0.5) !important'
      - 'border-radius: 50px !important'
      - 'height: auto !important'
      - 'line-height: normal !important'
      - 'margin: 0.5px 10px -1px 10px !important'
      - 'padding: 7px 15px 8px 15px !important'
      - 'color: white !important'
      - 'text-transform: none !important'
      - // Controls bg, border, etc of first group header
  - target: .groupContainer:nth-of-type(2) .groupTitle
    styles:
      - 'background-color: rgba(20, 20, 20, 0.4) !important'
      - 'border: 1.5px solid rgba(180, 180, 180, 0.5) !important'
      - 'border-radius: 50px !important'
      - 'height: auto !important'
      - 'line-height: normal !important'
      - 'margin-right: 10px !important'
      - 'margin-left: 5px !important'
      - 'padding: 7px 15px 8px 15px !important'
      - 'color: white !important'
      - 'text-transform: none !important'
      - // Controls bg, border, etc of "Settings" header
  - target: div[data-region="TopApps"] .groupTitle, .groupContainer:nth-of-type(3) .groupTitle
    styles:
      - 'background-color: rgba(20, 20, 20, 0.4) !important'
      - 'border: 1.5px solid rgba(180, 180, 180, 0.5) !important'
      - 'border-radius: 50px !important'
      - 'height: auto !important'
      - 'line-height: normal !important'
      - 'margin: 1px 10px 3px 5px !important'
      - 'padding: 7px 15px 8px 15px !important'
      - 'color: white !important'
      - 'text-transform: none !important'
      - // Controls bg, border, etc of "Folders" header
  - target: .groupContainer:nth-of-type(2) .suggestion
    styles:
      - 'background-color: rgba(50, 50, 50, 0.3) !important'
      - 'border: 1.2px solid rgba(181, 181, 181, 0.25) !important'
      - 'border-radius: 20px !important'
      - 'padding: 3px 5px 0px 5px !important'
      - // Controls bg, border, etc of search results beneath "Settings" section
  - target: div[data-region="TopApps"] .suggestion, .groupContainer:nth-of-type(3) .suggestion
    styles:
      - 'background-color: rgba(45, 45, 45, 0.25) !important'
      - 'border: 1px solid rgba(181, 181, 181, 0.25) !important'
      - 'border-radius: 30px !important'
      - // Controls bg, border, etc of search results beneath "Folders" section
  - target: .groupContainer:nth-of-type(2) .suggsList, div[data-region="QuickActionList"] .suggsList, div[data-region="TrendingWebSearches"] .suggsList
    styles:
      - 'background-color: rgba(45, 45, 45, 0.22) !important'
      - 'border: 1px solid rgba(190, 190, 190, 0.5) !important'
      - 'border-radius: 30px !important'
      - 'padding: 16px 15px 5px 20px !important'
      - 'margin: 0px 10px 15px 5px !important'
      - // Controls bg, border, etc of container holding search results beneath "Settings" section
  - target: '#qfPreviewPane .actionItem__container, #localPane .actionItem__container, #qfPreviewPane .sectionItem, #localPane .sectionItem, #qfPreviewPane li button, #localPane li button, #qfPreviewPane button:has(img):not(.appButton):not([aria-haspopup]):not([aria-expanded]), #localPane button:has(img):not(.appButton):not([aria-haspopup]):not([aria-expanded]), #qfPreviewPane button:has(.iconContainer):not(.appButton):not([role="menuitem"]):not([aria-haspopup]):not([aria-expanded]), #localPane button:has(.iconContainer):not(.appButton):not([role="menuitem"]):not([aria-haspopup]):not([aria-expanded]), #localPane.previewContainer .expanderContainer button'
    styles:
      - 'background-color: rgba(255, 255, 255, 0.08) !important'
      - 'border: 1px solid rgba(220, 220, 220, 0.22) !important'
      - 'border-radius: 14px !important'
      - 'color: white !important'
      - 'transition: background-color 0.083s ease-in-out, border-color 0.083s ease-in-out !important'
      - // Neutral whitish frosted glass for "Actions" / "Pinned" rows and the bottom expander circle (zero accent)
  - target: '#qfPreviewPane .actionItem__container:hover, #localPane .actionItem__container:hover, #qfPreviewPane .sectionItem:hover, #localPane .sectionItem:hover, #qfPreviewPane li button:hover, #localPane li button:hover, #qfPreviewPane button:has(img):not(.appButton):not([aria-haspopup]):not([aria-expanded]):hover, #localPane button:has(img):not(.appButton):not([aria-haspopup]):not([aria-expanded]):hover, #qfPreviewPane button:has(.iconContainer):not(.appButton):not([role="menuitem"]):not([aria-haspopup]):not([aria-expanded]):hover, #localPane button:has(.iconContainer):not(.appButton):not([role="menuitem"]):not([aria-haspopup]):not([aria-expanded]):hover, #localPane.previewContainer .expanderContainer button:hover'
    styles:
      - 'background-color: rgba(255, 255, 255, 0.16) !important'
      - 'border: 1px solid rgba(230, 230, 230, 0.35) !important'
      - // Neutral whitish frosted hover for "Actions" / "Pinned" rows and expander circle
  - target: '#localPane.previewContainer .expanderContainer button, #qfPreviewPane .expanderContainer button'
    styles:
      - 'border-radius: 999px !important'
      - // Keeps the bottom preview expander button fully circular
  - target: 'html body #qfPreviewPane .appButton, html body #localPane .appButton, html body #qfPreviewPane button[aria-haspopup], html body #localPane button[aria-haspopup], html body #qfPreviewPane button[aria-expanded], html body #localPane button[aria-expanded], #qfPreviewPane button:not(.expanderButton):not([role="menuitem"]):not(.menuItem):not(:has(img)):not(:has(.iconContainer)), #localPane button:not(.expanderButton):not([role="menuitem"]):not(.menuItem):not(:has(img)):not(:has(.iconContainer))'
    styles:
      - 'background-color: color-mix(in srgb, AccentColor 28%, transparent) !important'
      - 'border: 1px solid color-mix(in srgb, AccentColor 55%, rgba(220, 220, 220, 0.35)) !important'
      - 'border-radius: 999px !important'
      - 'color: white !important'
      - 'transition: background-color 0.083s ease-in-out, border-color 0.083s ease-in-out !important'
      - // Low-opacity accent glass strictly for "Open" and "Options v" buttons
  - target: 'html body #qfPreviewPane .appButton:hover, html body #localPane .appButton:hover, html body #qfPreviewPane button[aria-haspopup]:hover, html body #localPane button[aria-haspopup]:hover, html body #qfPreviewPane button[aria-expanded]:hover, html body #localPane button[aria-expanded]:hover, #qfPreviewPane button:not(.expanderButton):not([role="menuitem"]):not(.menuItem):not(:has(img)):not(:has(.iconContainer)):hover, #localPane button:not(.expanderButton):not([role="menuitem"]):not(.menuItem):not(:has(img)):not(:has(.iconContainer)):hover'
    styles:
      - 'background-color: color-mix(in srgb, AccentColor 42%, transparent) !important'
      - 'border: 1px solid color-mix(in srgb, AccentColor 70%, rgba(255, 255, 255, 0.45)) !important'
      - // Brighter accent hover state for "Open" and "Options v" buttons
  - target: 'html body #qfPreviewPane .appButton:active, html body #localPane .appButton:active, html body #qfPreviewPane button[aria-haspopup]:active, html body #localPane button[aria-haspopup]:active, html body #qfPreviewPane button[aria-expanded]:active, html body #localPane button[aria-expanded]:active, #qfPreviewPane button:not(.expanderButton):not([role="menuitem"]):not(.menuItem):not(:has(img)):not(:has(.iconContainer)):active, #localPane button:not(.expanderButton):not([role="menuitem"]):not(.menuItem):not(:has(img)):not(:has(.iconContainer)):active'
    styles:
      - 'background-color: color-mix(in srgb, AccentColor 58%, transparent) !important'
      - 'border: 1px solid color-mix(in srgb, AccentColor 85%, rgba(255, 255, 255, 0.55)) !important'
      - // Deeper accent click state for "Open" and "Options v" buttons
  - target: .lightTheme.zeroInput19H1 [role="heading"]:not(.groupHeader):not(.groupTitle):not(:has([role="heading"])), .lightTheme.zeroInput19H1 h2, .lightTheme.zeroInput19H1 .headerTitle, .lightTheme.zeroInput19H1 .recentHeader
    styles:
      - 'background-color: rgba(226, 231, 238, 0.30) !important'
      - 'border: 1.5px solid rgba(20, 24, 32, 0.18) !important'
      - 'color: #16181D !important'
      - // Light mode macOS 27 clear cool-glass pill for "Recent searches"
  - target: html body .lightTheme .suggestion:not(.groupHeader):hover, html body .lightTheme .suggestion:not(.groupHeader)[aria-selected="true"], html body .lightTheme .suggestion:not(.groupHeader).selected, html body .lightTheme .suggestion:not(.groupHeader).active
    styles:
      - 'box-shadow: inset 0 0 0 100px rgba(24, 30, 38, 0.08) !important'
      - 'background: rgba(24, 30, 38, 0.06) !important'
      - 'background-color: rgba(24, 30, 38, 0.06) !important'
      - 'border: 1px solid rgba(24, 30, 38, 0.18) !important'
      - // Light mode macOS 27 translucent cool-slate hover & selection highlight
  - target: html body .lightTheme .groupHeader.selectable:hover, html body .lightTheme .groupHeader.selectable[aria-selected="true"]
    styles:
      - 'background: rgba(24, 30, 38, 0.10) !important'
      - // Light mode highlight for group headers
  - target: .lightTheme li.rightHeaderButtons, .lightTheme li.rightHeaderButtons.itemTooltip
    styles:
      - 'background-color: rgba(226, 231, 238, 0.28) !important'
      - 'border: 1px solid rgba(20, 24, 32, 0.18) !important'
      - // Light mode clear glass top-right account/options & search settings gear buttons
  - target: .lightTheme li.rightHeaderButtons:hover, .lightTheme li.rightHeaderButtons.itemTooltip:hover
    styles:
      - 'background-color: rgba(24, 30, 38, 0.12) !important'
      - 'border: 1px solid rgba(20, 24, 32, 0.26) !important'
      - // Light mode hover state for top-right search header buttons
  - target: '.lightTheme .contextMenu, .lightTheme ul.contextMenu, .lightTheme [role="menu"], .lightTheme #qfPreviewPane [role="menu"], .lightTheme #localPane [role="menu"]'
    styles:
      - 'background: rgba(238, 241, 246, 0.56) !important'
      - 'background-color: rgba(238, 241, 246, 0.62) !important'
      - 'backdrop-filter: blur(18px) saturate(160%) !important'
      - 'border: 1px solid rgba(20, 24, 32, 0.18) !important'
      - 'box-shadow: 0 10px 30px rgba(0, 0, 0, 0.16) !important'
      - // Light mode macOS 27 translucent Liquid Glass for right-click menus and Options dropdown
  - target: .lightTheme .contextMenu li, .lightTheme ul.contextMenu li, .lightTheme .contextMenu [role="menuitem"], .lightTheme .contextMenu button, .lightTheme [role="menu"] li, .lightTheme [role="menu"] [role="menuitem"], .lightTheme [role="menu"] button
    styles:
      - 'color: #16181D !important'
      - // Light mode dark text inside right-click and Options menus
  - target: .lightTheme .contextMenu li:hover, .lightTheme .contextMenu li.selected, .lightTheme ul.contextMenu li:hover, .lightTheme ul.contextMenu li.selected, .lightTheme .contextMenu [role="menuitem"]:hover, .lightTheme .contextMenu button:hover, .lightTheme [role="menu"] li:hover, .lightTheme [role="menu"] [role="menuitem"]:hover, .lightTheme [role="menu"] button:hover
    styles:
      - 'background: rgba(24, 30, 38, 0.10) !important'
      - 'background-color: rgba(24, 30, 38, 0.10) !important'
      - 'border: 1px solid rgba(24, 30, 38, 0.16) !important'
      - // Light mode hover pill inside right-click and Options menus
  - target: .lightTheme .groupContainer:first-of-type .groupTitle, .lightTheme .groupContainer:nth-of-type(2) .groupTitle, .lightTheme div[data-region="TopApps"] .groupTitle, .lightTheme .groupContainer:nth-of-type(3) .groupTitle
    styles:
      - 'background-color: rgba(226, 231, 238, 0.30) !important'
      - 'border: 1.5px solid rgba(20, 24, 32, 0.18) !important'
      - 'color: #16181D !important'
      - // Light mode clear cool-glass group header pills
  - target: .lightTheme .groupContainer:nth-of-type(2) .suggestion
    styles:
      - 'background-color: rgba(220, 226, 234, 0.24) !important'
      - 'border: 1.2px solid rgba(20, 24, 32, 0.16) !important'
      - // Light mode translucent glass search results beneath "Settings" section
  - target: .lightTheme div[data-region="TopApps"] .suggestion, .lightTheme .groupContainer:nth-of-type(3) .suggestion
    styles:
      - 'background-color: rgba(220, 226, 234, 0.22) !important'
      - 'border: 1px solid rgba(20, 24, 32, 0.16) !important'
      - // Light mode translucent glass search results beneath "Folders" section
  - target: .lightTheme .groupContainer:nth-of-type(2) .suggsList, .lightTheme div[data-region="QuickActionList"] .suggsList, .lightTheme div[data-region="TrendingWebSearches"] .suggsList
    styles:
      - 'background-color: rgba(216, 222, 232, 0.22) !important'
      - 'border: 1px solid rgba(20, 24, 32, 0.20) !important'
      - // Light mode clear glass container holding search results beneath "Settings" section
  - target: '.lightTheme #qfPreviewPane .actionItem__container, .lightTheme #localPane .actionItem__container, .lightTheme #qfPreviewPane .sectionItem, .lightTheme #localPane .sectionItem, .lightTheme #qfPreviewPane li button, .lightTheme #localPane li button, .lightTheme #qfPreviewPane button:has(img):not(.appButton):not([aria-haspopup]):not([aria-expanded]), .lightTheme #localPane button:has(img):not(.appButton):not([aria-haspopup]):not([aria-expanded]), .lightTheme #qfPreviewPane button:has(.iconContainer):not(.appButton):not([role="menuitem"]):not([aria-haspopup]):not([aria-expanded]), .lightTheme #localPane button:has(.iconContainer):not(.appButton):not([role="menuitem"]):not([aria-haspopup]):not([aria-expanded]), .lightTheme #localPane.previewContainer .expanderContainer button'
    styles:
      - 'background-color: rgba(222, 228, 236, 0.26) !important'
      - 'border: 1px solid rgba(20, 24, 32, 0.16) !important'
      - 'color: #16181D !important'
      - // Light mode clear glass for "Actions" / "Pinned" rows and expander circle
  - target: '.lightTheme #qfPreviewPane .actionItem__container:hover, .lightTheme #localPane .actionItem__container:hover, .lightTheme #qfPreviewPane .sectionItem:hover, .lightTheme #localPane .sectionItem:hover, .lightTheme #qfPreviewPane li button:hover, .lightTheme #localPane li button:hover, .lightTheme #qfPreviewPane button:has(img):not(.appButton):not([aria-haspopup]):not([aria-expanded]):hover, .lightTheme #localPane button:has(img):not(.appButton):not([aria-haspopup]):not([aria-expanded]):hover, .lightTheme #qfPreviewPane button:has(.iconContainer):not(.appButton):not([role="menuitem"]):not([aria-haspopup]):not([aria-expanded]):hover, .lightTheme #localPane button:has(.iconContainer):not(.appButton):not([role="menuitem"]):not([aria-haspopup]):not([aria-expanded]):hover, .lightTheme #localPane.previewContainer .expanderContainer button:hover'
    styles:
      - 'background-color: rgba(24, 30, 38, 0.10) !important'
      - 'border: 1px solid rgba(20, 24, 32, 0.24) !important'
      - // Light mode hover for "Actions" / "Pinned" rows and expander circle
  - target: 'html body .lightTheme #qfPreviewPane .appButton, html body .lightTheme #localPane .appButton, html body .lightTheme #qfPreviewPane button[aria-haspopup], html body .lightTheme #localPane button[aria-haspopup], html body .lightTheme #qfPreviewPane button[aria-expanded], html body .lightTheme #localPane button[aria-expanded], .lightTheme #qfPreviewPane button:not(.expanderButton):not([role="menuitem"]):not(.menuItem):not(:has(img)):not(:has(.iconContainer)), .lightTheme #localPane button:not(.expanderButton):not([role="menuitem"]):not(.menuItem):not(:has(img)):not(:has(.iconContainer))'
    styles:
      - 'background-color: color-mix(in srgb, AccentColor 24%, rgba(226, 231, 238, 0.28)) !important'
      - 'border: 1px solid color-mix(in srgb, AccentColor 55%, rgba(20, 24, 32, 0.18)) !important'
      - 'color: #16181D !important'
      - // Light mode accent glass for "Open" and "Options v" buttons
  - target: 'html body .lightTheme #qfPreviewPane .appButton:hover, html body .lightTheme #localPane .appButton:hover, html body .lightTheme #qfPreviewPane button[aria-haspopup]:hover, html body .lightTheme #localPane button[aria-haspopup]:hover, html body .lightTheme #qfPreviewPane button[aria-expanded]:hover, html body .lightTheme #localPane button[aria-expanded]:hover, .lightTheme #qfPreviewPane button:not(.expanderButton):not([role="menuitem"]):not(.menuItem):not(:has(img)):not(:has(.iconContainer)):hover, .lightTheme #localPane button:not(.expanderButton):not([role="menuitem"]):not(.menuItem):not(:has(img)):not(:has(.iconContainer)):hover'
    styles:
      - 'background-color: color-mix(in srgb, AccentColor 36%, rgba(226, 231, 238, 0.34)) !important'
      - 'border: 1px solid color-mix(in srgb, AccentColor 70%, rgba(20, 24, 32, 0.22)) !important'
      - // Light mode hover state for "Open" and "Options v" buttons
  - target: 'html body .lightTheme #qfPreviewPane .appButton:active, html body .lightTheme #localPane .appButton:active, html body .lightTheme #qfPreviewPane button[aria-haspopup]:active, html body .lightTheme #localPane button[aria-haspopup]:active, html body .lightTheme #qfPreviewPane button[aria-expanded]:active, html body .lightTheme #localPane button[aria-expanded]:active, .lightTheme #qfPreviewPane button:not(.expanderButton):not([role="menuitem"]):not(.menuItem):not(:has(img)):not(:has(.iconContainer)):active, .lightTheme #localPane button:not(.expanderButton):not([role="menuitem"]):not(.menuItem):not(:has(img)):not(:has(.iconContainer)):active'
    styles:
      - 'background-color: color-mix(in srgb, AccentColor 50%, rgba(226, 231, 238, 0.36)) !important'
      - 'border: 1px solid color-mix(in srgb, AccentColor 85%, rgba(20, 24, 32, 0.26)) !important'
      - // Light mode active state for "Open" and "Options v" buttons
```
</details>
