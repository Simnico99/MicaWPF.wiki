<details open="open">
  <summary><h2 style="display: inline-block">Table of Contents</h2></summary>
  <ol>
    <li>
      <a href="#IsThemeAware">IsThemeAware</a>
      <ul>
        <li><a href="#Explanation">Explanation</a></li>
        <li><a href="#Usage">Usage</a></li>
        <li><a href="#Exemples">Exemples</a></li>
      </ul>
    </li>
    <li>
      <a href="#UseWindowsAccentColor">UseWindowsAccentColor</a>
      <ul>
        <li><a href="#important-note">Important Note</a></li>
        <li><a href="#Explanation-1">Explanation</a></li>
        <li><a href="#Usage-1">Usage</a></li>
        <li><a href="#Exemples-1">Exemples</a></li>
      </ul>
    </li>
    <li>
      <a href="#IsWaitingForManualThemeChange">IsWaitingForManualThemeChange</a>
      <ul>
        <li><a href="#Explanation-2">Explanation</a></li>
        <li><a href="#Usage-2">Usage</a></li>
        <li><a href="#Exemples-2">Exemples</a></li>
      </ul>
    </li>
    <li>
      <a href="#Theme">Theme</a>
      <ul>
        <li><a href="#Explanation-3">Explanation</a></li>
        <li><a href="#Usage-3">Usage</a></li>
      </ul>
    </li>
    <li>
      <a href="#SystemBackdropType">SystemBackdropType</a>
      <ul>
        <li><a href="#Explanation-4">Explanation</a></li>
        <li><a href="#Usage-4">Usage</a></li>
        <li><a href="#Exemples-3">Exemples</a></li>
      </ul>
    </li>
    <li>
      <a href="#CaptionHeight">CaptionHeight</a>
      <ul>
        <li><a href="#Explanation-5">Explanation</a></li>
        <li><a href="#Usage-5">Usage</a></li>
        <li><a href="#Exemples-4">Exemples</a></li>
      </ul>
    </li>
    <li>
      <a href="#AccentForegroundBackground">Accent,Foreground,Background</a>
      <ul>
        <li><a href="#important-note-1">Important Note</a></li>
      </ul>
    </li>
  </ol>
</details>
<hr/>

### IsThemeAware

#### Explanation
The `IsThemeAware` Property allow you to specify if you want the application to listen for Windows 10/11 theme changes and change theme accordingly it will is supposed to be used with the Theme property. (It is Enabled by default.)

#### Usage
When using `IsThemeAware = true` your should keep `Theme = WindowsTheme.Auto` as it is listenting for theme changes and will set the theme itself. 

If using `IsThemeAware = false` then you should precise the Theme using `Theme = WindowsTheme.Dark` or `WindowsTheme.Light` if kept to auto it will check for the theme at start and stay like that if the user change his windows theme while using your app.

If this settings is changed while the app is running it will Hook or Unhook itself automatically to the event so no need to refresh the window.

#### Exemples:
```Xaml
<mica:MicaWindow  
        x:Class="MicaWPF.DesktopApp.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:MicaWPF.DesktopApp"
        mc:Ignorable="d"
        Title="MainWindow" 
        Height="450" 
        Width="800"
        IsThemeAware="False"
        Theme="Light"
        xmlns:mica="clr-namespace:MicaWPF.Controls;assembly=MicaWPF" >
    <Grid>

    </Grid>
</mica:MicaWindow>
```

Results (Note I am using Dark Theme in Windows Settings):
![image](https://user-images.githubusercontent.com/80013536/162548548-185b09fa-8422-44a6-b884-f99920c3886f.png)
<br/>
<br/>
<br/>

### IsWaitingForManualThemeChange

#### Explanation
The `IsWaitingForManualThemeChange` Property is a property you use when you want the app to listen for change of the `Theme` Property so when you change it via your code it updates the UI. (Disabled by default)

#### Usage
Just add the property to your MicaWindow `IsWaitingForManualThemeChange="True"`.

#### Exemples:
```Xaml
<mica:MicaWindow  
        x:Class="MicaWPF.DesktopApp.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:MicaWPF.DesktopApp"
        mc:Ignorable="d"
        Title="MainWindow" 
        Height="450" 
        Width="800"
        IsWaitingForManualThemeChange="True"
        xmlns:mica="clr-namespace:MicaWPF.Controls;assembly=MicaWPF" >
    <Grid>

    </Grid>
</mica:MicaWindow>

```
<br/>
<br/>

### UseWindowsAccentColor

#### Important Note
If the accent color, background color or foreground color is changed while the application is running you must use the `RefreshTheme()` methods on the current window.

#### Explanation
The `UseWindowsAccentColor` property dictates if the window will use the accent color the user has configured in their theme settings in Windows or not.

When Enabled it will use the Configured color in the theme settings on windows. (Enabled By default)

#### Usage
It will override `Accent` property so when enabled you shouldn't set the `Accent` property. If it is disabled it will not sync with the Windows settings and will use the Default accent color according to the light or dark theme also you can override this behavior by setting the `Accent` property yourself.

#### Exemples:
```Xaml
<mica:MicaWindow  
        x:Class="MicaWPF.DesktopApp.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:MicaWPF.DesktopApp"
        mc:Ignorable="d"
        Title="MainWindow" 
        Height="450" 
        Width="800"
        UseWindowsAccentColor="False"
        Accent="Blue"
        xmlns:mica="clr-namespace:MicaWPF.Controls;assembly=MicaWPF" >
    <Grid>
        <mica:MicaButton Content="Test" Margin="10,10,530,337" Style="{DynamicResource MicaButtonAccent}">
            
        </mica:MicaButton>
    </Grid>
</mica:MicaWindow>
```

Results (Note the settings button is red and the configured one is blue):
Windows 11:
![image](https://user-images.githubusercontent.com/80013536/162578240-b1986e4b-28ef-4fd9-ad5a-93a94579c4c6.png)

Windows 10 (Note that the border follow the accent color):
![image](https://user-images.githubusercontent.com/80013536/162578301-becdb232-7e97-4b2d-ab51-4bc69937f31c.png)
<br/>
<br/>
<br/>

### Theme

#### Explanation
The `Theme` property should be used with the `IsThemeAware` property.

#### Usage
For usage see [IsThemeAware](#isthemeaware) for examples and usages.
<br/>
<br/>
<br/>

### SystemBackdropType

#### Explanation
The `SystemBackdropType` property will dictate how the background of the window will behave see results to see the type available.

#### Usage
It is simple to use just add it to to the MicaWindow and chose your type.

#### Exemples:
```Xaml
<mica:MicaWindow  
        x:Class="MicaWPF.DesktopApp.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:MicaWPF.DesktopApp"
        mc:Ignorable="d"
        Title="MainWindow" 
        Height="450" 
        Width="800"
        SystemBackdropType="Tabbed"
        xmlns:mica="clr-namespace:MicaWPF.Controls;assembly=MicaWPF" >
    <Grid>

    </Grid>
</mica:MicaWindow>

```

Results:
```xaml
SystemBackdropType="Mica" <!-- This is the default one --> 
```
![Mica_Exemple](https://user-images.githubusercontent.com/80013536/146576610-09cdf07d-0170-4e48-b65d-6612fd7b31fb.png)
```xaml
SystemBackdropType="Tabbed"
```
![Tabbed_Exemple](https://user-images.githubusercontent.com/80013536/146576612-17d9084a-8f4b-4c57-b986-344d5ead40f4.png)
```xaml
SystemBackdropType="Acrylic"
```
![Acrylic_Exemple](https://user-images.githubusercontent.com/80013536/146576613-09eac8d0-44f7-41a4-b92a-4244802a7f18.png)
```xaml
SystemBackdropType="None"
```
![None_Exemple](https://user-images.githubusercontent.com/80013536/146576608-f4300db9-7a45-4bcd-ba13-c79160e2bca8.png)
<br/>
<br/>
<br/>

### CaptionHeight

#### Explanation
The `CaptionHeight` property will change the size of the grabbable area in the title bar, this means when grabbing the window the area will be this size in pixel.

#### Usage
It's easy to use just add the `CaptionHeight` property to your MicaWindow to change it. (20px by default)

#### Exemples:
```Xaml
<mica:MicaWindow  
        x:Class="MicaWPF.DesktopApp.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:MicaWPF.DesktopApp"
        mc:Ignorable="d"
        Title="MainWindow" 
        Height="450" 
        Width="800"
        CaptionHeight="45"
        xmlns:mica="clr-namespace:MicaWPF.Controls;assembly=MicaWPF" >
    <Grid>

    </Grid>
</mica:MicaWindow>
```
<br/>
<br/>

### Accent,Foreground,Background

#### Important Note
If the accent color, background color or foreground color is changed while the application is running you must use the `RefreshTheme()` methods on the current window.
