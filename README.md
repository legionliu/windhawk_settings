# windhawk_settings
windhawk settings for personal usage.
## Windows 11 Taskbar Styler

``` yaml
theme: ''
styleConstants:
  - ''
controlStyles:
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid > Rectangle#BackgroundFill
    styles:
      - Visibility=Collapsed
  - target: Rectangle#BackgroundStroke
    styles:
      - Visibility=Collapsed
themeResourceVariables:
  - ''
clickThroughTaskbar: 0
xamlDiagnosticsHandling: alert
```
## Taskbar Dock Animation
``` yaml
AnimationType: 0
MaxScale: 145
EffectRadius: 100
SpacingFactor: 50
BounceDelay: 500
FocusDuration: 150
MirrorForTopTaskbar: 0
DisableVerticalBounce: 1
TaskbarLabelsMode: 0
ExcludeSystemButtonsMode: 3
LerpSpeed: 0
DisableBounce: 0
```
## Taskbar Clock Customization
``` yaml
ShowSeconds: 1
TimeFormat: tt h':'mm':'ss
DateFormat: ddd' ' MMM dd
DateLocale: ''
WeekdayFormat: dddd
WeekdayFormatCustom: Sun, Mon, Tue, Wed, Thu, Fri, Sat
TopLine: '%time% /%dayofyear%'
BottomLine: '%date% /%weeknum%'
MiddleLine: '%weekday%'
TooltipLine: 第 %weeknum% 周
TooltipLineMode: append
Width: 180
Height: 60
MaxWidth: 0
TextSpacing: 0
DataCollection:
  NetworkMetricsFormat: mbs
  NetworkMetricsFixedDecimals: -1
  DiskMetricsFormat: sameAsNetwork
  DiskMetricsFixedDecimals: -1
  PercentageFormat: spacePaddingAndSymbol
  UpdateInterval: 1
  NetworkAdapterName: ''
  GpuAdapterName: ''
MediaPlayer:
  IgnoredPlayers:
    - ''
  MaxLength: 28
  MediaInfoFormat: '%media_artist% - %media_title%'
  NoMediaText: No media
  RemoveBrackets: 0
WebContentWeatherLocation: ''
WebContentWeatherFormat: '%c 🌡️%t 🌬️%w'
WebContentWeatherUnits: autoDetect
WebContentsItems:
  - Url: https://rss.nytimes.com/services/xml/rss/nyt/World.xml
    BlockStart: <item>
    Start: <title>
    End: </title>
    ContentMode: xmlHtml
    SearchReplace:
      - Search: ''
        Replace: ''
    MaxLength: 28
WebContentsUpdateInterval: 10
TimeZones:
  - Eastern Standard Time
TimeStyle:
  Hidden: 0
  TextColor: ''
  TextAlignment: ''
  FontSize: 0
  FontFamily: ''
  FontWeight: Normal
  FontStyle: ''
  FontStretch: ''
  CharacterSpacing: 0
  LineHeight: 0
DateStyle:
  Hidden: 0
  TextColor: ''
  TextAlignment: ''
  FontSize: 0
  FontFamily: ''
  FontWeight: Normal
  FontStyle: ''
  FontStretch: ''
  CharacterSpacing: 0
  LineHeight: 0
oldTaskbarOnWin11: 0
```
## Taskbar height and icon size
``` yaml
TaskbarHeight: 60
IconSize: 40
TaskbarButtonWidth: 56
IconSizeSmall: 16
TaskbarButtonWidthSmall: 32
```
## Mod list
- Better file sizes in Explorer details
- Disable Taskbar Thumbnails
- Middle click to close on the taskbar
- Start button always on the left
- Taskbar Auto-Hide Instant Show
- Taskbar auto-hide when maximized
- Taskbar Clock Customization
- Taskbar height and icon size
- Taskbar Labels for Windows 11
- Taskbar Scroll Actions
- Taskbar tray system icon tweaks
- Virtual Desktop Preserve Taskbar Order
- Windows 11 Taskbar Styler
- Taskbar Dock Animation
