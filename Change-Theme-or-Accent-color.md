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
          <li><a href="#UpdateAccentsFromWindows">UpdateAccentsFromWindows</a></li>
          <li><a href="#updateaccentscolor">UpdateAccents(Color)</a></li>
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
          <li><a href="#windowsthemetoresourcethemewindowstheme">GetWindowsTheme()</a></li>
          <li><a href="#enablemicawindow-backdroptype-intcaptionheight">WindowsThemeToResourceTheme(WindowsTheme)</a></li>
        </ul>
        <li><a href="#Properties">Properties</a></li>
        <ul>
          <li><a href="#isthemeaware--get-set-">IsThemeAware { get; set; }</a></li>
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
AccentColorService.GetCurrent()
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
var accentColorService = AccentColorService.GetCurrent();
accentColorService.UpdateAccentsFromWindows();
```
##### Results:
![image](https://user-images.githubusercontent.com/80013536/166698178-79d0a0c1-89c1-4fcc-b09e-08d1bd1e1da8.png)
![image](https://user-images.githubusercontent.com/80013536/166698242-83c2328a-78a9-4334-bcf4-3c864d41d4df.png)

#### UpdateAccents(Color)
This method will set your software to use a custom Color as your Accent Color and will ignore the Windows Accent color.
##### Usage Exemple:
```CSharp
var accentColorService = AccentColorService.GetCurrent();
accentColorService.UpdateAccents(System.Windows.Media.Color.FromRgb(255, 0, 0));
```
##### Results:
![image](https://user-images.githubusercontent.com/80013536/166698957-389452fe-e77a-4c0c-bc84-cdb34b06d841.png)
![image](https://user-images.githubusercontent.com/80013536/166698976-9622aab3-8315-42ef-9298-1ec08ef55efe.png)

## ThemeService

### Usage

This service uses the singleton pattern so only one Class is initialized by software.
In order to use it you have to use
```CSharp 
ThemeService.GetCurrent()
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
var themeService = ThemeService.GetCurrent();
themeService.ChangeTheme(WindowsTheme.Light);
```
##### Results:
![image](https://user-images.githubusercontent.com/80013536/166700684-923c40f4-b6cd-421e-bb61-0c5e8bab98c4.png)

#### EnableBackdrop(Window, BackdropType, int(CaptionHeight))
This method will enable Mica on the specified window it is recommended to use the extension instead.
##### Usage Exemple:
```CSharp
var themeService = ThemeService.GetCurrent();
themeService.EnableBackdrop(this, BackdropType.Mica, 20);
```
##### Results:
![image](https://user-images.githubusercontent.com/80013536/166701196-9dd48389-b1e3-4997-a991-5da63375f279.png)

#### GetWindowsTheme()
This method allows you to get the current Windows theme.
##### Usage Exemple:
```CSharp
var currentTheme = ThemeService.GetWindowsTheme();
Console.WriteLine(currentTheme.ToString());
```
##### Results:
Console output: Dark (As I am using Dark Theme on Windows)

#### WindowsThemeToResourceTheme(WindowsTheme)
This method allows you to get the Ressource Uri for the specified theme.
##### Usage Exemple:
```CSharp
var themeRessource = ThemeService.WindowsThemeToResourceTheme(WindowsTheme.Dark);
Console.WriteLine(themeRessource.ToString());
```
##### Results:
Console output: pack://application:,,,/MicaWPF;component/Styles/Themes/MicaDark.xaml

### Properties

#### IsThemeAware { get; set; }
Changing IsThemeAware will change if the Software is going to change theme if the user change it in the Windows settings (Enabled by default)
##### Usage Exemple:
```CSharp
var themeService = ThemeService.GetCurrent();
themeService.IsThemeAware = false;
```

## Dependency Injection
Both services are accessible via DependencyInjection see [dependency injection implementation.](https://github.com/Simnico99/MicaWPF/wiki/Dependency-Injection)