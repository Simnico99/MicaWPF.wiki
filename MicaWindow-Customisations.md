# MicaWindow Properties

## IsThemeAware

### Explanation
The `IsThemeAware` Property allow you to specify if you want the application to listen for Windows 10/11 theme changes and change theme accordingly it will is supposed to be used with the Theme property. (It is Enabled by default.)

### Usage
When using `IsThemeAware = true` your should keep `Theme = WindowsTheme.Auto` as it is listenting for theme changes and will set the theme itself. 

If using `IsThemeAware = false` then you should precise the Theme using `Theme = WindowsTheme.Dark` or `WindowsTheme.Light` if kept to auto it will check for the theme at start and stay like that if the user change his windows theme while using your app.

If this settings is changed while the app is running it will Hook or Unhook itself automatically to the event so no need to refresh the window.

###Exemples:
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

## IsWaitingForManualThemeChange

### Explanation
The `IsWaitingForManualThemeChange` Property is a property you use when you want the app to listen for change of the `Theme` Property so when you change it via your code it updates the UI. (Disabled by default)

### Usage
Just add the property to your MicaWindow `IsWaitingForManualThemeChange="True"`.

### Exemples:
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
