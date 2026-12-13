# LiquidGlass theme for Windows 11 Start Menu Styler

**Author**: [MohsinHasanPc](https://github.com/mohsinhasanpc)

![Screenshot](screenshot.png)
![Screenshot](searchscreenshot.png)

> [!IMPORTANT]
> Tested on Windows build 26300.10075, the latest version at the time of writing.
> This theme is designed for the [redesigned Windows 11 Start menu](https://microsoft.design/articles/start-fresh-redesigning-windows-start-menu/) that is available on version 24H2 and later.

> [!NOTE]
> This theme is made for dark mode only.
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
  - Glass=<WindhawkBlur BlurAmount="5" TintColor="{ThemeResource SystemChromeMediumColor}" TintOpacity="0.1" />
  - BorderBrush=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70909090" Offset="0.0" /><GradientStop Color="#10404040" Offset="0.25" /><GradientStop Color="#10404040" Offset="0.75" /><GradientStop Color="#70909090" Offset="1" /></LinearGradientBrush>
  - BorderBrush2=<WindhawkBlur BlurAmount="10" TintColor="#909090" TintOpacity="0.3"/>
  - BorderThickness=0.3,1,0.3,1
  - CornerRadius=25
  - GlassDark=<WindhawkBlur BlurAmount="5" TintColor="#1A000000" TintSaturation="1.3"  />
  - GlassDark2=<WindhawkBlur BlurAmount="5" TintColor="#0D000000" TintSaturation="1.3" />
  - GlassDarkTitles=<WindhawkBlur BlurAmount="7" TintColor="#10151515"/>
  - GlassDarkBottomTray=<WindhawkBlur BlurAmount="14" TintColor="#3E4A4A4A"/>
  - fluidBorder=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Offset="0" Color="#2FFFFFFF" /><GradientStop Offset="0.2" Color="#1AFFFFFF" /><GradientStop Offset="0.65" Color="#1AF0F0F0" /><GradientStop Offset="1" Color="#2F707070" /></LinearGradientBrush>
  - fluidNormal=<SolidColorBrush Color="{ThemeResource ControlFillColorDefault}" />
  - fluidHover=<SolidColorBrush Color="{ThemeResource ControlFillColorSecondary}" />
  - fluidPressed=<SolidColorBrush Color="{ThemeResource ControlFillColorTertiary}" />
  - GlassDarkSearchPage=<WindhawkBlur BlurAmount="4" TintColor="#1F000000"/>
controlStyles:
  - target: Border#AcrylicOverlay
    styles:
      - Visibility=1
  - target: Border#AcrylicBorder
    styles:
      - Background:=<WindhawkBlur BlurAmount="5" TintColor="#1A000000" TintSaturation="1.5"  />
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
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#10101010" Offset="0" /><GradientStop Color="#30101010" Offset="0.2" /><GradientStop Color="#30101010" Offset="0.8" /><GradientStop Color="#10101010" Offset="1" /></LinearGradientBrush>
  - target: Grid#Root > Border
    styles:
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#69B5B5B5" Offset="0.0" /><GradientStop Color="#40B5B5B5" Offset="0.2" /><GradientStop Color="#50303030" Offset="0.3" /><GradientStop Color="#50101010" Offset="0.65" /><GradientStop Color="#50303030" Offset="0.75" /><GradientStop Color="#50ACACAC" Offset="1" /></LinearGradientBrush>
      - Background:=$GlassDark2
      - BorderThickness=1
      - CornerRadius=62
      - // App folder flyout in pinned app list
  - target: StartMenu.StartHome > Grid#PageRoot
    styles:
      - Margin=10,0,10,0
      - CornerRadius=50
      - Background:=Transparent
  - target: Border#AppBorder, Border#AccentAppBorder
    styles:
      - Background:=<WindhawkBlur BlurAmount="4" TintColor="#1F000000" TintSaturation="1.5"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#40B5B5B5" Offset="0.0" /><GradientStop Color="#40B5B5B5" Offset="0.1" /><GradientStop Color="#10050505" Offset="0.3" /><GradientStop Color="#10040404" Offset="0.5" /><GradientStop Color="#10050505" Offset="0.75" /><GradientStop Color="#40ACACAC" Offset="1" /></LinearGradientBrush>
      - BorderThickness=0.5,1,0.5,1
      - CornerRadius=58
  - target: TextBox#MutableFolderNameTextBox > Grid@CommonStates > Border#BorderElement
    styles:
      - Background:=<WindhawkBlur BlurAmount="15" TintColor="#15151515"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70D3D3D3" Offset="0.0" /><GradientStop Color="#50696969" Offset="0.5" /><GradientStop Color="#653C3C3C" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1,0.5,1,1
      - CornerRadius=20
  - target: Border#BackgroundBorder
    styles:
      - CornerRadius=20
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
  - target: Grid#DroppedFlickerWorkaroundWrapper > Border#BackgroundBorder
    styles:
      - Background@PointerOver:=$Glass
      - Background@Pressed:=$Glass
      - Background@Selected:=$Glass
  - target: Border#StartDropShadow
    styles:
      - CornerRadius=58
      - Margin=0.3,0,0.3,0
      - Visibility=Visible
      - BorderThickness=7.5,9.5,7.5,8
      - Background:=Transparent
      - BorderBrush:=<WindhawkBlur BlurAmount="60" TintColor="#100F0F0F"/>
  - target: Border#RootGridDropShadow
    styles:
      - CornerRadius=50
      - Margin=0.3,0,0.3,0
      - Canvas.ZIndex=-1
  - target: Grid#TopLevelHeader > Grid > Button
    styles:
      - RenderTransform:=<TranslateTransform X="0" Y="-5" />
  - target: Grid#TopLevelHeader > Grid > Button
    styles:
      - Visibility=1
  - target: Grid#NavPanePlaceholder
    styles:
      - Background:=$GlassDarkBottomTray
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70D3D3D3" Offset="0.0" /><GradientStop Color="#50404040" Offset="0.15" /><GradientStop Color="#69404040" Offset="0.25" /><GradientStop Color="#60292929" Offset="0.5" /><GradientStop Color="#69404040" Offset="0.75" /><GradientStop Color="#50404040" Offset="0.85" /><GradientStop Color="#70C1C1C1" Offset="1" /></LinearGradientBrush>
      - CornerRadius=26
      - BorderThickness=0.3,1,0.3,1
      - Height={{MenuHeight * 0.069}}
      - MinHeight=52
      - MaxHeight=56
      - Padding=0
      - Margin:=10,0,0,10
      - Width={{MenuWidth * 0.89}}
      - MinWidth:=200
      - Canvas.ZIndex=10
      - // Bottom tray holding profile, download, power, etc buttons
  - target: StartDocked.NavigationPaneView#UserControl > Grid#RootPanel
    styles:
      - Margin=0
      - Padding=5,0,5,0
      - CornerRadius=26
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#19101010" Offset="0" /><GradientStop Color="#30101010" Offset="0.2" /><GradientStop Color="#30101010" Offset="0.8" /><GradientStop Color="#19101010" Offset="1" /></LinearGradientBrush>
      - // Inner dark bevel for bottom tray dual border
  - target: Microsoft.UI.Xaml.Controls.DropDownButton > Grid@CommonStates
    styles:
      - CornerRadius=15
      - Margin=0,0,{{ -1 * max(50, min(100, MenuHeight * 0.068)) }},0
      - Background:=<WindhawkBlur BlurAmount="0" TintColor="#20151515" />
      - BorderBrush:=<LinearGradientBrush StartPoint="0.45,0" EndPoint="0.55,1"><GradientStop Color="#58B5B5B5" Offset="0.0" /><GradientStop Color="#1B050505" Offset="0.28" /><GradientStop Color="#40040404" Offset="0.5" /><GradientStop Color="#1B050505" Offset="0.72" /><GradientStop Color="#58B1B1B1" Offset="1" /></LinearGradientBrush>
      - RenderTransformOrigin=0.5,0.8
      - RenderTransform:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.05" ScaleY="1.025" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.95" ScaleY="0.95" />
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
      - BorderBrush:=<LinearGradientBrush StartPoint="0.01,0" EndPoint="0,1"><GradientStop Color="#58AFAFAF" Offset="0" /><GradientStop Color="#50303030" Offset="0.28" /><GradientStop Color="#90040404" Offset="0.5" /><GradientStop Color="#50303030" Offset="0.72" /><GradientStop Color="#58B1B1B1" Offset="1" /></LinearGradientBrush>
      - Background:=<SolidColorBrush Color="#50202020"/>
      - Margin=0
      - // View type change flyout for All Apps
  - target: Button#FolderPlate > Grid@CommonStates
    styles:
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.05" ScaleY="1.05" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.95" ScaleY="0.95" />
  - target: Button#FolderPlate > Grid@CommonStates > Border
    styles:
      - Background@Normal:=<WindhawkBlur BlurAmount="15" TintColor="#10909090"/>
      - Background@PointerOver:=<WindhawkBlur BlurAmount="15" TintColor="#19FFFFFF"/>
      - Background@Pressed:=<WindhawkBlur BlurAmount="15" TintColor="#00909090"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0.3,0" EndPoint="0.7,1"><GradientStop Color="#58BFBFBF" Offset="0.0" /><GradientStop Color="#1F050505" Offset="0.28" /><GradientStop Color="#50040404" Offset="0.5" /><GradientStop Color="#1F050505" Offset="0.72" /><GradientStop Color="#58B5B5B5" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - CornerRadius=18
      - Margin=4.5
  - target: StartMenu.PinnedList#StartMenuPinnedList
    styles:
      - Margin=0,-10,0,0
      - Height=Auto
  - target: StartMenu.PinnedList#StartMenuPinnedList > Grid#Root > GridView#PinnedList > Border
    styles:
      - Background:=<SolidColorBrush Color="#39151515"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0.28,0" EndPoint="0.72,1"><GradientStop Color="#40B5B5B5" Offset="0.0" /><GradientStop Color="#15050505" Offset="0.28" /><GradientStop Color="#40040404" Offset="0.5" /><GradientStop Color="#15050505" Offset="0.72" /><GradientStop Color="#40B1B1B1" Offset="1" /></LinearGradientBrush>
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
      - Background:=<WindhawkBlur BlurAmount="20" TintColor="#39151515"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70D3D3D3" Offset="0.0" /><GradientStop Color="#40404040" Offset="0.15" /><GradientStop Color="#40404040" Offset="0.28" /><GradientStop Color="#50252525" Offset="0.5" /><GradientStop Color="#40404040" Offset="0.72" /><GradientStop Color="#40404040" Offset="0.85" /><GradientStop Color="#70C1C1C1" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - Padding=14.5,0,0,0
  - target: ContentPresenter#ZoomedInPresenter > GridView#AllAppsGrid > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid
    styles:
      - MaximumRowsOrColumns=Auto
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
      - Background:=<WindhawkBlur BlurAmount="8" TintColor="#10151515" TintSaturation="1.5"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70D3D3D3" Offset="0.0" /><GradientStop Color="#50696969" Offset="0.5" /><GradientStop Color="#653C3C3C" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - CornerRadius=30
      - RequestedTheme=Dark
  - target: Windows.UI.Xaml.Controls.ContentDialog > Border#BackgroundElement
    styles:
      - Background=Transparent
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
  - target: ContentControl#Title
    styles:
      - Background=Transparent
  - target: ContentPresenter#Content
    styles:
      - Background=Transparent
  - target: Button#PrimaryButton@CommonStates
    styles:
      - Background:=<WindhawkBlur BlurAmount="15" TintColor="#25FFFFFF"/>
      - Background@PointerOver:=<WindhawkBlur BlurAmount="20" TintColor="#35FFFFFF"/>
      - Background@Pressed:=<WindhawkBlur BlurAmount="10" TintColor="#15FFFFFF"/>
      - BorderBrush:=<SolidColorBrush Color="#35FFFFFF"/>
      - BorderBrush@PointerOver:=<SolidColorBrush Color="#45FFFFFF"/>
      - BorderBrush@Pressed:=<SolidColorBrush Color="#20FFFFFF"/>
      - BorderThickness=1
      - CornerRadius=14
      - FontWeight=Medium
  - target: Button#SecondaryButton
    styles:
      - Background:=<WindhawkBlur BlurAmount="15" TintColor="#25FFFFFF"/>
      - BorderBrush:=<SolidColorBrush Color="#20FFFFFF"/>
      - BorderThickness=1
      - CornerRadius=14
      - FontWeight=Medium
  - target: Button#CloseButton
    styles:
      - Background:=<WindhawkBlur BlurAmount="15" TintColor="#25FFFFFF"/>
      - BorderBrush:=<SolidColorBrush Color="#20FFFFFF"/>
      - BorderThickness=1
      - CornerRadius=14
      - FontWeight=Medium
  - target: Grid#RightCompanionContainerGrid
    styles:
      - Height=Auto
  - target: StartMenu.StartMenuCompanion#RightCompanion > Grid#CompanionRoot > Border#AcrylicBorder
    styles:
      - Background:=$GlassDark
      - CornerRadius=58
      - BorderThickness=$BorderThickness
      - BorderBrush:=$BorderBrush
  - target: Grid#CompanionRoot > Border#AcrylicOverlay
    styles:
      - Background:=Transparent
      - Margin=0.3,1,0.3,1
      - CornerRadius=57
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#19101010" Offset="0" /><GradientStop Color="#30101010" Offset="0.2" /><GradientStop Color="#30101010" Offset="0.8" /><GradientStop Color="#19101010" Offset="1" /></LinearGradientBrush>
      - // Inner dark bevel for companion panel dual border
  - target: Border#RightCompanionDropShadow
    styles:
      - CornerRadius=58
      - Visibility=0
      - Background=Transparent
      - BorderBrush:=<WindhawkBlur BlurAmount="60" TintColor="#100F0F0F"/>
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
      - Background:=<WindhawkBlur BlurAmount="18" TintColor="#19292929"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70D3D3D3" Offset="0.0" /><GradientStop Color="#10101010" Offset="0.2" /><GradientStop Color="#10101010" Offset="0.8" /><GradientStop Color="#70B0B0B0" Offset="1" /></LinearGradientBrush>
      - BorderThickness=0.3,1,0.3,1
      - CornerRadius=21
  - target: StartMenu.SearchBoxToggleButton#SearchBoxToggleButton > Grid@CommonStates > Border#BorderElement
    styles:
      - Background:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#6F000000" Offset="0.0" /><GradientStop Color="#40000000" Offset="0.3" /><GradientStop Color="#30000000" Offset="0.41" /><GradientStop Color="#10000000" Offset="0.6" /><GradientStop Color="#00000000" Offset="0.8" /><GradientStop Color="#00000000" Offset="1" /></LinearGradientBrush>
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#19101010" Offset="0" /><GradientStop Color="#60101010" Offset="0.2" /><GradientStop Color="#60101010" Offset="0.8" /><GradientStop Color="#19101010" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - Margin=0
      - CornerRadius=20
      - // Inner dark bevel for Start search bar dual border
  - target: Windows.UI.Xaml.Controls.ScrollViewer > Windows.UI.Xaml.Controls.ScrollContentPresenter > Windows.UI.Xaml.Controls.Border
    styles:
      - ActualWidth=>SearchWinW
      - ActualHeight=>SearchWinHyt
  - target: Cortana.UI.Views.TaskbarSearchPage
    styles:
      - Background:=Transparent
      - Width=Auto
      - ActualWidth=>SearchPageWidth
      - ActualHeight=>SearchPageHeight
      - Margin=0,0,0,{{SearchWinW==``?0:SearchWinHyt==``?0:SearchWinHyt>SearchWinW*0.97?max(0,SearchWinHyt-SearchWinW*0.925):0}}
  - target: Windows.UI.Xaml.PopupRoot
    styles:
      - CornerRadius=50
  - target: MenuFlyoutPresenter
    styles:
      - CornerRadius={{FlyoutHeight==``?40:MenuHeight==``?40:FlyoutHeight<MenuHeight*0.1067?MenuHeight*0.0373:FlyoutHeight<MenuHeight*0.2667?MenuHeight*0.05:MenuHeight*0.0533}}
      - BorderThickness=0
      - // Layer that control shadows of rightclick / doubletap flyouts
  - target: MenuFlyoutPresenter > Border
    styles:
      - ActualHeight=>FlyoutHeight
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70D3D3D3" Offset="0.0" /><GradientStop Color="#10696969" Offset="0.2" /><GradientStop Color="#10696969" Offset="0.8" /><GradientStop Color="#55C3C3C3" Offset="1" /></LinearGradientBrush>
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
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#19101010" Offset="0" /><GradientStop Color="#30101010" Offset="0.2" /><GradientStop Color="#30101010" Offset="0.8" /><GradientStop Color="#19101010" Offset="1" /></LinearGradientBrush>
      - // Scrollviewer of that Layer holding bg, borders, etc of rightclick / doubletap flyouts, which has extra borders giving macOS dual borders feel
  - target: MenuFlyoutItem
    styles:
      - CornerRadius=11
      - Margin=2,3,2,3
  - target: MenuFlyoutSubItem
    styles:
      - CornerRadius=11
      - Margin=2,3,2,3
  - target: MenuFlyoutPresenter > Border > ScrollViewer#MenuFlyoutPresenterScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > StackPanel > MenuFlyoutItem > Grid#LayoutRoot
    styles:
      - CornerRadius=14.5
      - // Hover highlight pill for normal right-click options
  - target: MenuFlyoutPresenter > Border > ScrollViewer#MenuFlyoutPresenterScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > StackPanel > MenuFlyoutSubItem > Grid#LayoutRoot
    styles:
      - CornerRadius=14.5
      - // Hover highlight pill for expandable submenu options (e.g. "More >")
  - target: ToolTip > ContentPresenter#LayoutRoot
    styles:
      - Background:=$GlassDark
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70D3D3D3" Offset="0.0" /><GradientStop Color="#59606060" Offset="0.17" /><GradientStop Color="#50393939" Offset="0.27" /><GradientStop Color="#60202020" Offset="0.5" /><GradientStop Color="#50393939" Offset="0.71" /><GradientStop Color="#50606060" Offset="0.83" /><GradientStop Color="#70C1C1C1" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - Padding={{ max(14, min(18.5, TooltipHeight * 0.25)) }},{{ max(8, min(12, TooltipHeight * 0.2)) }},{{ max(14, min(17, TooltipHeight * 0.25)) }},{{ max(9, min(12, TooltipHeight * 0.22)) }}
      - FontSize=14
      - CornerRadius={{ max(19, min(67, (TooltipHeight / 2.1) * 1)) }}
      - ActualHeight=>TooltipHeight
      - Transitions:=<TransitionCollection><EntranceThemeTransition FromHorizontalOffset="0" FromVerticalOffset="20" /></TransitionCollection>
  - target: Button#ShowMoreSuggestionsButton > Grid@CommonStates
    styles:
      - CornerRadius=16
      - Background:=<WindhawkBlur BlurAmount="18" TintColor="#10151515" TintSaturation="1.5"/>
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0.45,0" EndPoint="0.55,1"><GradientStop Color="#5FBFBFBF" Offset="0.0" /><GradientStop Color="#2F050505" Offset="0.28" /><GradientStop Color="#5F040404" Offset="0.5" /><GradientStop Color="#2F050505" Offset="0.72" /><GradientStop Color="#5FB5B5B5" Offset="1" /></LinearGradientBrush>
      - RenderTransformOrigin=0.5,0.59
      - RenderTransform:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.05" ScaleY="1.03" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.95" ScaleY="0.95" />
      - // "Show All" button in Recommended section
  - target: Grid#TopLevelSuggestionsListHeader
    styles:
      - CornerRadius=21.5
      - Background:=<WindhawkBlur BlurAmount="18" TintColor="#10151515" TintSaturation="1.5"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0.475,0" EndPoint="0.525,1"><GradientStop Color="#5FBFBFBF" Offset="0.0" /><GradientStop Color="#3F050505" Offset="0.28" /><GradientStop Color="#6F040404" Offset="0.5" /><GradientStop Color="#3F050505" Offset="0.72" /><GradientStop Color="#5FBFBFBF" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - Visibility=>RecVis
      - HorizontalAlignment=Left
      - ActualHeight=>RecmHyt
      - Padding={{ -1 * max(44, min(88, RecmHyt * 1)) }},{{ max(0, min(1000, RecmHyt * 0.08)) }},{{ max(0, min(1000, RecmHyt * 0.09)) }},{{ max(0, min(1000, RecmHyt * 0.09)) }}
      - Margin={{ max(52, min(102, RecmHyt * 1.2)) }},{{ max(22, min(44, RecmHyt * 0.5)) }},0,0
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
      - MaximumRowsOrColumns=Auto
      - Orientation=Horizontal
  - target: GridView#RecommendedList > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid > GridViewItem
    styles:
      - MinWidth={{RecContainerWidth / 2.1 - 20}}
      - Width=Auto
  - target: Grid#AllListHeading
    styles:
      - CornerRadius=23
      - Background:=<WindhawkBlur BlurAmount="18" TintColor="#10151515" TintSaturation="1.5"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70C1C1C1" Offset="0.0" /><GradientStop Color="#50404040" Offset="0.1" /><GradientStop Color="#59393939" Offset="0.25" /><GradientStop Color="#50202020" Offset="0.5" /><GradientStop Color="#59393939" Offset="0.75" /><GradientStop Color="#50404040" Offset="0.9" /><GradientStop Color="#70C1C1C1" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1.2,1,1.2,1
      - ActualHeight=>AllAppHyt
      - Padding={{ max(44, min(88, AllAppHyt * 1)) }},{{ max(5, min(1000, AllAppHyt * 0.1)) }},{{ max(44, min(88, AllAppHyt * 1)) }},{{ max(6, min(1000, AllAppHyt * 0.11)) }}
      - Margin={{ max(52, min(102, AllAppHyt * 1.12)) }},{{RecVis * 15}},{{ max(52, min(102, AllAppHyt * 1.12)) }},0
      - ActualWidth=>HeadingWidth
  - target: Button#HideMoreSuggestionsButton
    styles:
      - Margin=0,{{ max(65, min(100, MenuHeight * 0.106)) }},{{ max(48, min(70, MenuWidth * 0.075)) }},0
      - // "Back" button inside expanded recommended section
  - target: Button#HideMoreSuggestionsButton > Grid@CommonStates
    styles:
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.03" ScaleY="1.05" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.95" ScaleY="0.95" />
      - // "Back" button inside expanded recommended section
  - target: Button#HideMoreSuggestionsButton > Grid@CommonStates > Border#BackgroundBorder
    styles:
      - CornerRadius=15
      - Background:=<WindhawkBlur BlurAmount="18" TintColor="#10151515" TintSaturation="1.5"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0.45,0" EndPoint="0.55,1"><GradientStop Color="#58BFBFBF" Offset="0.0" /><GradientStop Color="#1F050505" Offset="0.28" /><GradientStop Color="#50040404" Offset="0.5" /><GradientStop Color="#1F050505" Offset="0.72" /><GradientStop Color="#58B5B5B5" Offset="1" /></LinearGradientBrush>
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
  - target: ListView#RecommendedList > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter
    styles:
      - Margin=0,{{ max(100, min(180, MenuHeight * 0.165)) }},0,{{ max(60, min(100, MenuHeight * 0.1)) }}
      - // Recommended heading inside expanded Recommended section
  - target: Grid#MoreSuggestionsRoot > Grid[1]
    styles:
      - CornerRadius=21.5
      - Background:=<WindhawkBlur BlurAmount="18" TintColor="#10151515" TintSaturation="1.5"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0.49,0" EndPoint="0.511,1"><GradientStop Color="#5FBFBFBF" Offset="0.0" /><GradientStop Color="#21050505" Offset="0.28" /><GradientStop Color="#59040404" Offset="0.5" /><GradientStop Color="#21050505" Offset="0.72" /><GradientStop Color="#5FBFBFBF" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1.2,1,1.2,1
      - HorizontalAlignment=Left
      - Padding={{ -1 * max(44, min(88, MenuHeight * 0.06)) }},{{ max(3, min(6, MenuWidth * 0.004)) }},{{ max(4, min(8, MenuWidth * 0.0055)) }},{{ max(4, min(8, MenuWidth * 0.0055)) }}
      - Margin={{ max(49, min(85, MenuWidth * 0.075)) }},{{ max(75, min(120, MenuHeight * 0.101)) }},0,0
      - Canvas.ZIndex=10
      - // Recommended heading inside expanded Recommended section
  - target: TextBlock#MoreSuggestionsListHeaderText
    styles:
      - Text=Recent Apps & Files
      - // Header text inside expanded recommended/recent section
  - target: ScrollViewer#MenuFlyoutPresenterScrollViewer > Border > Grid > ScrollContentPresenter > ItemsPresenter > StackPanel
    styles:
      - ChildrenTransitions:=<TransitionCollection><EntranceThemeTransition IsStaggeringEnabled="False" FromHorizontalOffset="-40" FromVerticalOffset="0" /></TransitionCollection>
  - target: Grid#LayoutRoot
    styles:
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
  - target: Border#BackgroundBorder
    styles:
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
  - target: Border#ContentBorder@CommonStates > Grid > Border#BackgroundBorder
    styles:
      - BorderThickness=1.5
      - BorderBrush@PointerOver:=$fluidBorder
      - BorderBrush@Pressed:=$fluidBorder
      - CornerRadius=18
  - target: ListViewItem > Grid@CommonStates > Border#BorderBackground
    styles:
      - BorderThickness=1
      - BorderBrush@PointerOver:=$fluidBorder
      - BorderBrush@Pressed:=$fluidBorder
      - BackgroundSizing=InnerBorderEdge
      - CornerRadius=18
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
      - BorderBrush:=<WindhawkBlur BlurAmount="50" TintColor="#100F0F0F"/>
  - target: Border#TaskbarSearchBackground
    styles:
      - Visibility=1
      - Background:=Transparent
      - BorderThickness=0
      - CornerRadius=50
  - target: Cortana.UI.Views.CortanaRichSearchBox#SearchTextBox > Grid@CommonStates > Border#BorderElement
    styles:
      - Background:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#6F000000" Offset="0.0" /><GradientStop Color="#40000000" Offset="0.3" /><GradientStop Color="#30000000" Offset="0.41" /><GradientStop Color="#10000000" Offset="0.6" /><GradientStop Color="#00000000" Offset="0.8" /><GradientStop Color="#00000000" Offset="1" /></LinearGradientBrush>
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#19101010" Offset="0" /><GradientStop Color="#30101010" Offset="0.2" /><GradientStop Color="#30101010" Offset="0.8" /><GradientStop Color="#19101010" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - CornerRadius=19
      - Height={{SearchPageHeight * 0.055}}
      - // Inner dark bevel for Search Page search box dual border
  - target: Cortana.UI.Views.RichSearchBoxControl#SearchBoxControl > Grid#RootGrid
    styles:
      - Background:=<WindhawkBlur BlurAmount="18" TintColor="#193A3A3A"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70D3D3D3" Offset="0.0" /><GradientStop Color="#50696969" Offset="0.5" /><GradientStop Color="#653C3C3C" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1.2,1,1.2,1.2
      - CornerRadius=20
      - Height={{SearchPageHeight * 0.055}}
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
      - Background:=<WindhawkBlur BlurAmount="15" TintColor="#003A3A3A"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0.3,0" EndPoint="0.7,1"><GradientStop Color="#58BFBFBF" Offset="0.0" /><GradientStop Color="#1F050505" Offset="0.28" /><GradientStop Color="#50040404" Offset="0.5" /><GradientStop Color="#1F050505" Offset="0.72" /><GradientStop Color="#58B5B5B5" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - CornerRadius=15
      - MinHeight=52
      - MinWidth=55
      - Height={{ max(52, min(100, PinAppHyt * 1.22)) }}
      - Width={{ max(55, min(105, PinAppWid * 1.22)) }}
  - target: Border#FolderPlate > TextBlock
    styles:
      - // Might be used in future
  - target: FlyoutPresenter
    styles:
      - BorderThickness=0
      - CornerRadius=40
      - Shadow:=<ThemeShadow />
      - Translation=0,0,32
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
      - Background:=<WindhawkBlur BlurAmount="6" TintColor="#353A3A3A" TintSaturation="1.5"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#58BFBFBF" Offset="0.0" /><GradientStop Color="#10303030" Offset="0.2" /><GradientStop Color="#10303030" Offset="0.5" /><GradientStop Color="#10303030" Offset="0.8" /><GradientStop Color="#58B5B5B5" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - CornerRadius=40
      - Padding=0
  - target: AccountControl.View.UserProfileView
    styles:
      - Margin=10
  - target: AccountControl.View.UserProfileView > Grid
    styles:
      - Background:=<WindhawkBlur BlurAmount="10" TintColor="#19292929" TintSaturation="1.5" />
      - CornerRadius=40
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#5FBFBFBF" Offset="0.0" /><GradientStop Color="#2F050505" Offset="0.28" /><GradientStop Color="#5F040404" Offset="0.5" /><GradientStop Color="#2F050505" Offset="0.72" /><GradientStop Color="#5FB5B5B5" Offset="1" /></LinearGradientBrush>
      - BorderThickness:=1
  - target: AccountControl.View.DeviceOpsView > StackPanel@CommonStates
    styles:
      - Background:=<SolidColorBrush Color="#49292929"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0.45,0" EndPoint="0.55,1"><GradientStop Color="#5FBFBFBF" Offset="0.0" /><GradientStop Color="#2F050505" Offset="0.28" /><GradientStop Color="#5F040404" Offset="0.5" /><GradientStop Color="#2F050505" Offset="0.72" /><GradientStop Color="#5FB5B5B5" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - CornerRadius=20
      - Margin=0,10,15,0
  - target: AccountControl.View.DeviceOpsView > StackPanel@CommonStates > Button
    styles:
      - Margin=0
      - Background:=Transparent
      - CornerRadius=20
themeResourceVariables:
  - ''
webContentStyles:
  - target: '*'
    styles:
      - 'transition: background-color 0.083s ease-in-out !important'
  - target: '.zeroInput19H1 [role="heading"]:not(.groupHeader):not(.groupTitle):not(:has([role="heading"])), .zeroInput19H1 h2, .zeroInput19H1 .headerTitle, .zeroInput19H1 .recentHeader'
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
  - target: 'li:has(> .suggestion), li:has(> .suggContainer), .suggContainer, .suggestion:not(.groupHeader) > *:not(button), .suggestion:not(.groupHeader) > [role="button"]:has(img), .suggestion:not(.groupHeader) > [role="button"]:has(button), .suggestion:not(.groupHeader) > [role="button"]:has([role="button"]), .suggestion::before, .suggestion::after, .suggContainer::before, .suggContainer::after'
    styles:
      - 'background-color: transparent !important'
      - 'background: transparent !important'
      - 'border: none !important'
      - 'box-shadow: none !important'
      - // Strips duplicate inner/outer row borders and default square hover layers
  - target: '.suggestion:not(.groupHeader)'
    styles:
      - 'border-radius: 18px !important'
      - 'border: 1px solid transparent !important'
      - 'overflow: hidden !important'
      - 'transition: background-color 0.083s ease-in-out, border-color 0.083s ease-in-out, box-shadow 0.083s ease-in-out !important'
      - // Single clean rounded layer for search & recent items
  - target: 'html body .suggestion:not(.groupHeader):hover, html body .suggestion:not(.groupHeader)[aria-selected="true"], html body .suggestion:not(.groupHeader).selected, html body .suggestion:not(.groupHeader).active'
    styles:
      - 'box-shadow: inset 0 0 0 100px rgba(255, 255, 255, 0.15) !important'
      - 'border: 1px solid rgba(220, 220, 220, 0.35) !important'
      - 'border-radius: 18px !important'
      - // Frosted whitish Liquid Glass hover & active highlight (bypasses Windows background override)
  - target: '.suggestion:not(.groupHeader):hover, .suggestion:not(.groupHeader)[aria-selected="true"], .suggestion:not(.groupHeader).selected, .suggestion:not(.groupHeader).active'
    styles:
      - 'background: rgba(255, 255, 255, 0.11) !important'
      - 'background-color: rgba(255, 255, 255, 0.11) !important'
      - 'border: 1px solid rgba(220, 220, 220, 0.30) !important'
      - 'border-radius: 18px !important'
      - // Frosted whitish Liquid Glass hover & active highlight on apps/recent searches
  - target: '.suggestion button:not(:has(img)):not(:has(button)):not(:has([role="button"])):not(:has(.details)):not(:has(.primaryText)), .suggestion [role="button"]:not(:has(img)):not(:has(button)):not(:has([role="button"])):not(:has(.details)):not(:has(.primaryText))'
    styles:
      - 'border-radius: 999px !important'
      - 'border: 1px solid transparent !important'
      - 'background-color: transparent !important'
      - 'overflow: hidden !important'
      - 'transition: background-color 0.083s ease-in-out, border-color 0.083s ease-in-out !important'
      - // Circular shape strictly for leaf inline Open / Pin / Close (X) buttons
  - target: '.suggestion button:not(:has(img)):not(:has(button)):not(:has([role="button"])):not(:has(.details)):not(:has(.primaryText)):hover, .suggestion [role="button"]:not(:has(img)):not(:has(button)):not(:has([role="button"])):not(:has(.details)):not(:has(.primaryText)):hover'
    styles:
      - 'background-color: rgba(255, 255, 255, 0.14) !important'
      - 'border-radius: 999px !important'
      - 'border: 1px solid rgba(210, 210, 210, 0.35) !important'
      - 'margin-right: 1px !important'
      - // Hover pill strictly for leaf inline Open / Pin / Close (X) buttons
  - target: 'html body .suggestion button:not(:has(img)):not(:has(button)):not(:has([role="button"])):not(:has(.details)):not(:has(.primaryText))::before, html body .suggestion button:not(:has(img)):not(:has(button)):not(:has([role="button"])):not(:has(.details)):not(:has(.primaryText))::after, html body .suggestion [role="button"]:not(:has(img)):not(:has(button)):not(:has([role="button"])):not(:has(.details)):not(:has(.primaryText))::before, html body .suggestion [role="button"]:not(:has(img)):not(:has(button)):not(:has([role="button"])):not(:has(.details)):not(:has(.primaryText))::after, html body .suggestion button:not(:has(img)):not(:has(button)):not(:has([role="button"])):not(:has(.details)):not(:has(.primaryText)) *, html body .suggestion button:not(:has(img)):not(:has(button)):not(:has([role="button"])):not(:has(.details)):not(:has(.primaryText)) *:hover, html body .suggestion button:not(:has(img)):not(:has(button)):not(:has([role="button"])):not(:has(.details)):not(:has(.primaryText)) *:focus, html body .suggestion button:not(:has(img)):not(:has(button)):not(:has([role="button"])):not(:has(.details)):not(:has(.primaryText)) *::before, html body .suggestion button:not(:has(img)):not(:has(button)):not(:has([role="button"])):not(:has(.details)):not(:has(.primaryText)) *::after, html body .suggestion [role="button"]:not(:has(img)):not(:has(button)):not(:has([role="button"])):not(:has(.details)):not(:has(.primaryText)) *, html body .suggestion [role="button"]:not(:has(img)):not(:has(button)):not(:has([role="button"])):not(:has(.details)):not(:has(.primaryText)) *:hover, html body .suggestion [role="button"]:not(:has(img)):not(:has(button)):not(:has([role="button"])):not(:has(.details)):not(:has(.primaryText)) *:focus, html body .suggestion [role="button"]:not(:has(img)):not(:has(button)):not(:has([role="button"])):not(:has(.details)):not(:has(.primaryText)) *::before, html body .suggestion [role="button"]:not(:has(img)):not(:has(button)):not(:has([role="button"])):not(:has(.details)):not(:has(.primaryText)) *::after'
    styles:
      - 'background-color: transparent !important'
      - 'background: transparent !important'
      - 'border: none !important'
      - 'box-shadow: none !important'
      - 'outline: none !important'
      - 'border-radius: 999px !important'
      - // Clears inner square hover/focus plate & pseudo-elements inside inline action buttons
  - target: 'li.rightHeaderButtons, li.rightHeaderButtons.itemTooltip'
    styles:
      - 'background-color: rgba(20, 20, 20, 0.38) !important'
      - 'border: 1px solid rgba(185, 185, 185, 0.35) !important'
      - 'border-radius: 50% !important'
      - 'margin-top: 6px !important'
      - 'margin-left: 3px !important'
      - 'overflow: hidden !important'
      - 'transition: background-color 0.083s ease-in-out, transform 0.1s ease-in-out !important'
      - // Top-right account/options & search settings gear buttons
  - target: 'li.rightHeaderButtons:hover, li.rightHeaderButtons.itemTooltip:hover'
    styles:
      - 'background-color: rgba(60, 60, 60, 0.5) !important'
      - 'border: 1px solid rgba(220, 220, 220, 0.5) !important'
      - 'transform: scale(1.04) !important'
      - // Hover state for top-right search header buttons
  - target: 'html body li.rightHeaderButtons > *, html body li.rightHeaderButtons a, html body li.rightHeaderButtons button, html body li.rightHeaderButtons div, html body li.rightHeaderButtons span, html body li.rightHeaderButtons a:hover, html body li.rightHeaderButtons button:hover, html body li.rightHeaderButtons div:hover, html body li.rightHeaderButtons span:hover, html body li.rightHeaderButtons a:focus, html body li.rightHeaderButtons button:focus, html body li.rightHeaderButtons *::before, html body li.rightHeaderButtons *::after, html body li.rightHeaderButtons *:hover::before, html body li.rightHeaderButtons *:hover::after'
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
      - // Clears outer menuContainer wrapper so it doesn't double-layer behind ul.contextMenu
  - target: '.darkTheme ul.contextMenu, ul.contextMenu'
    styles:
      - 'background-color: rgba(20, 20, 20, 0.6) !important'
      - 'backdrop-filter: blur(18px) saturate(150%) !important'
      - 'border: 1px solid rgba(190, 190, 190, 0.38) !important'
      - 'border-radius: 22px !important'
      - 'padding: 6px !important'
      - 'box-shadow: 0 10px 30px rgba(0, 0, 0, 0.45) !important'
      - // Single translucent Liquid Glass layer for Search right-click context menu
  - target: 'ul.contextMenu::before, ul.contextMenu::after'
    styles:
      - 'display: none !important'
      - // Removes default square backdrop pseudo-elements behind rounded context menus
  - target: 'ul.contextMenu li'
    styles:
      - 'border-radius: 13px !important'
      - 'margin: 2px 0 !important'
      - 'border: 1px solid transparent !important'
      - // Individual right-click menu items in Search
  - target: 'ul.contextMenu li:hover, ul.contextMenu li.selected'
    styles:
      - 'background-color: rgba(255, 255, 255, 0.14) !important'
      - 'border: 1px solid rgba(210, 210, 210, 0.28) !important'
      - // Hover highlight pill inside Search right-click menu
  - target: '.groupContainer:first-of-type .groupTitle'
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
  - target: '.groupContainer:nth-of-type(2) .groupTitle'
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
  - target: 'div[data-region="TopApps"] .groupTitle, .groupContainer:nth-of-type(3) .groupTitle'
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
  - target: '.groupContainer:nth-of-type(2) .suggestion'
    styles:
      - 'background-color: rgba(50, 50, 50, 0.3) !important'
      - 'border: 1.2px solid rgba(181, 181, 181, 0.25) !important'
      - 'border-radius: 20px !important'
      - 'padding: 3px 5px 0px 5px !important'
      - // Controls bg, border, etc of search results beneath "Settings" section
  - target: 'div[data-region="TopApps"] .suggestion, .groupContainer:nth-of-type(3) .suggestion'
    styles:
      - 'background-color: rgba(45, 45, 45, 0.25) !important'
      - 'border: 1px solid rgba(181, 181, 181, 0.25) !important'
      - 'border-radius: 30px !important'
      - // Controls bg, border, etc of search results beneath "Folders" section
  - target: '.groupContainer:nth-of-type(2) .suggsList, div[data-region="QuickActionList"] .suggsList, div[data-region="TrendingWebSearches"] .suggsList'
    styles:
      - 'background-color: rgba(45, 45, 45, 0.22) !important'
      - 'border: 1px solid rgba(190, 190, 190, 0.5) !important'
      - 'border-radius: 30px !important'
      - 'padding: 16px 15px 5px 20px !important'
      - 'margin: 0px 10px 15px 5px !important'
      - // Controls bg, border, etc of container holding search results beneath "Settings" section
```
</details>
