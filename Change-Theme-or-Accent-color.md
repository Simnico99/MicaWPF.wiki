
[Click here for versions before 5.0.0](<https://github.com/Simnico99/MicaWPF/wiki/Change-Theme-or-Accent-color-(Version-before-5.0.0)>)<br/>
[Click here for versions before 6.1.0 after 5.0.0](<https://github.com/Simnico99/MicaWPF/wiki/Change-Theme-or-Accent-color-(Version-before-6.1.0-after-5.0.0)>)

## Contents

<details open="open">
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#AccentColorService">AccentColorService</a>
      <ul>
        <li><a href="#Usage">Usage</a></li>
        <li><a href="#Methods">Methods</a></li>
        <ul>
          <li><a href="#updateaccentscolor">UpdateAccents(Color)</a></li>
        </ul>
                                                    <li><a href="#properties">Properties</a></li>
        <ul>
                    <li><a href="#accentcolorchanged--get-">AccentColorChanged { get; }</a></li>
                    <li><a href="#accentcolors--get-">AccentColors { get; }</a></li>
                    <li><a href="#accentcolorsupdatefromwindows--get-">AccentColorsUpdateFromWindows { get; }</a></li>
                    <li><a href="#istitlebarandwindowsbordercolored--get-">IsTitleBarAndWindowsBorderColored { get; }</a></li>
                    <li><a href="#istitlebarandborderaccentaware--get-">IsTitleBarAndBorderAccentAware { get; }</a></li>                    
        </ul>
      </ul>
    </li>
    <li>
      <a href="#ThemeService">ThemeService</a>
      <ul>
        <li><a href="#usage-1">Usage</a></li>
        <li><a href="#methods-1">Methods</a></li>
        <ul>
          <li><a href="#changethemewindowstheme">ChangeTheme(WindowsTheme)</a></li>
          <li><a href="#enablebackdropwindow-backdroptype-intcaptionheight">EnableBackdrop(Window, BackdropType, int(CaptionHeight))</a></li>
        </ul>
        <li><a href="#properties-1">Properties</a></li>
        <ul>
                    <li><a href="#themechanged--get-">ThemeChanged { get; }</a></li>
                    <li><a href="#backdropenabledwindows--get-">BackdropEnabledWindows { get; }</a></li>
                    <li><a href="#currenttheme--get-">CurrentTheme{ get; }</a></li>
                    <li><a href="#isthemeaware--get-">IsThemeAware{ get; }</a></li>
        </ul>
      </ul>
    </li>
          <li><a href="#windowsaccenthelper">WindowsAccentHelper</a>
                                    <ul>
        <li><a href="#methods-2">Methods</a></li>
        <ul>
          <li><a href="#aretitlebarandbordersaccented">AreTitleBarAndBordersAccented()</a></li>
          <li><a href="#getaccentcolor">GetAccentColor()</a></li>
        </ul>
      </ul>
</li>
          <li><a href="#windowsthemehelper">WindowsThemeHelper</a>
                <ul>
        <li><a href="#methods-3">Methods</a></li>
        <ul>
          <li><a href="#getcurrentwindowstheme">GetCurrentWindowsTheme()</a></li>
          <li><a href="#windowsthemetoresourcethemewindowstheme">WindowsThemeToResourceTheme(WindowsTheme)</a></li>
        </ul>
      </ul>
</li>
    <li>
      <a href="#dependency-injection">Depedency Injection</a>
    </li>
  </ol>
</details>

## AccentColorService

### Usage

This service uses the singleton pattern so only one Class is initialized by software.
In order to use it you have to use

```CSharp
MicaWPFServiceUtility.AccentColorService
```

instead of

```CSharp
new AccentColorService()
```

### Methods

#### UpdateAccentsFromWindows()

This method will set your software to use the user current defined Windows accent color as the software default accent color. (Enabled by default)

##### Usage Exemple:

```CSharp
MicaWPFServiceUtility.AccentColorService.UpdateAccentsFromWindows();
```

##### Results:

![image](https://user-images.githubusercontent.com/80013536/166698178-79d0a0c1-89c1-4fcc-b09e-08d1bd1e1da8.png)
![image](https://user-images.githubusercontent.com/80013536/166698242-83c2328a-78a9-4334-bcf4-3c864d41d4df.png)

#### UpdateAccents(Color)

This method will set your software to use a custom Color as your Accent Color and will ignore the Windows Accent color.

##### Usage Exemple:

```CSharp
MicaWPFServiceUtility.AccentColorService.UpdateAccents(System.Windows.Media.Color.FromRgb(255, 0, 0));
```

##### Results:

![image](https://user-images.githubusercontent.com/80013536/166698957-389452fe-e77a-4c0c-bc84-cdb34b06d841.png)
![image](https://user-images.githubusercontent.com/80013536/166698976-9622aab3-8315-42ef-9298-1ec08ef55efe.png)

### Properties

#### AccentColorChanged { get; }

This is an event that will fire when the accent color get changed.

```CSharp
var currentAccentColorChanged = MicaWPFServiceUtility.AccentColorService.AccentColorChanged;
currentAccentColorChanged.Subscribe((accentColors)=> 
{
	Console.WriteLine(accentColors.SystemAccentColor.ToString());
});
```

#### AccentColors { get; }

Will give you the current accent colors of the application.

##### Usage Exemple:

```CSharp
var currentAccentColors = MicaWPFServiceUtility.AccentColorService.AccentColors;
Console.WriteLine(currentAccentColors.SystemAccentColor.ToString());
```

#### AccentColorsUpdateFromWindows { get; }

Will tell you if the current accent colors are updated when changed in the windows settings.

##### Usage Exemple:

```CSharp
var accentColorsUpdateFromWindows = MicaWPFServiceUtility.AccentColorService.AccentColorsUpdateFromWindows;
Console.WriteLine(accentColorsUpdateFromWindows.ToString());
```

#### IsTitleBarAndWindowsBorderColored { get; }

Will tell you if the titlebar and borders are colored;

##### Usage Exemple:

```CSharp
var isTitleBarAndWindowsBorderColored = MicaWPFServiceUtility.AccentColorService.IsTitleBarAndWindowsBorderColored;
Console.WriteLine(isTitleBarAndWindowsBorderColored.ToString());
```

#### IsTitleBarAndBorderAccentAware { get; }

Will tell you if it is waiting for the Windows settings to change.

##### Usage Exemple:

```CSharp
var isTitleBarAndWindowsBorderColored = MicaWPFServiceUtility.AccentColorService.IsTitleBarAndWindowsBorderColored;
Console.WriteLine(isTitleBarAndWindowsBorderColored.ToString());
```

## ThemeService

### Usage

This service uses the singleton pattern so only one Class is initialized by software.
In order to use it you have to use

```CSharp
MicaWPFServiceUtility.ThemeService
```

instead of

```CSharp
new ThemeService()
```

### Methods

#### ChangeTheme(WindowsTheme)

This method will set your software current theme. (Light or Dark)

##### Usage Exemple:

```CSharp
MicaWPFServiceUtility.ThemeService.ChangeTheme(WindowsTheme.Light);
```

##### Results:

![image](https://user-images.githubusercontent.com/80013536/166700684-923c40f4-b6cd-421e-bb61-0c5e8bab98c4.png)

#### EnableBackdrop(Window, BackdropType, int(CaptionHeight))

This method will enable Mica on the specified window it is recommended to use the extension instead.

##### Usage Exemple:

```CSharp
MicaWPFServiceUtility.ThemeService.EnableBackdrop(this, BackdropType.Mica, 20);
```

##### Results:

![image](https://user-images.githubusercontent.com/80013536/166701196-9dd48389-b1e3-4997-a991-5da63375f279.png)

### Properties

#### ThemeChanged { get; }

This is an event that will fire when the theme get changed.

```CSharp
var currentThemeChanged = MicaWPFServiceUtility.ThemeService.ThemeChanged;
currentThemeChanged.Subscribe((windowsTheme)=> 
{
	Console.WriteLine(windowsTheme.ToString());
});
```

#### BackdropEnabledWindows { get; }

Will give you a list of all the current windows with backdrops enabled.

##### Usage Exemple:

```CSharp
var backdropEnabledWindows = MicaWPFServiceUtility.ThemeService.BackdropEnabledWindows;
foreach(var window in backdropEnabledWindows)
{
	Console.WriteLine(window.Name);
}
```

#### CurrentTheme { get; }

Will give you the current theme of the application.

##### Usage Exemple:

```CSharp
var currentTheme = MicaWPFServiceUtility.ThemeService.CurrentTheme;
Console.WriteLine(currentTheme.ToString());
```

#### IsThemeAware { get; }

Will tell if the service is listening for theme change.

##### Usage Exemple:

```CSharp
var currentThemeAwareness = MicaWPFServiceUtility.ThemeService.IsThemeAware;
Console.WriteLine(currentThemeAwareness); //True by default
```

## WindowsAccentHelper

### Methods

#### AreTitleBarAndBordersAccented()

Determines whether the title bar and borders are accented.

##### Usage Exemple:

```CSharp
var areTitleBarAndBordersAccented = WindowsAccentHelper.AreTitleBarAndBordersAccented();
Console.WriteLine(areTitleBarAndBordersAccented.ToString());
```

##### Results:

Console output: False (As I don't have it activated on my machine)

#### GetAccentColor()

Gets the accent color for the system.

##### Usage Exemple:

```CSharp
var currentAccentColors = WindowsAccentHelper.GetAccentColor();
Console.WriteLine(currentAccentColors.SystemAccentColor);
```

##### Results:

Console output: #FF0078D4 (As it is the current color I am using)

## WindowsThemeHelper

### Methods

#### GetCurrentWindowsTheme()

This method allows you to get the current Windows theme.

##### Usage Exemple:

```CSharp
var currentTheme = WindowsThemeHelper.GetCurrentWindowsTheme();
Console.WriteLine(currentTheme.ToString());
```

##### Results:

Console output: Dark (As I am using Dark Theme on Windows)

#### WindowsThemeToResourceTheme(WindowsTheme)

This method allows you to get the Ressource Uri for the specified theme.

##### Usage Exemple:

```CSharp
var themeRessource = WindowsThemeHelper.WindowsThemeToResourceTheme(WindowsTheme.Dark);
Console.WriteLine(themeRessource.ToString());
```

##### Results:

Console output: pack://application:,,,/MicaWPF;component/Styles/Themes/MicaDark.xaml

## Dependency Injection

Both services are accessible via DependencyInjection see [dependency injection implementation.](https://github.com/Simnico99/MicaWPF/wiki/Dependency-Injection)
