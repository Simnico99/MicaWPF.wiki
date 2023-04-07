[Click here for versions before 5.0.0](https://github.com/Simnico99/MicaWPF/wiki/Getting-started-with-controls-(Version-before-5.0.0))
## Contents
1. [Usage](#Usage)
2. [Result](#Result)
3. [Usage (Version 4.0 and Earlier)](#usage-version-40-and-earlier)
## Usage
1. Add the ControlsDictionnary and ThemeDictionnary if it wasn't there already
```xaml
<Application
    x:Class="MicaWPF.DesktopApp.App"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:mica="clr-namespace:MicaWPF.Styles;assembly=MicaWPF"
    StartupUri="MainWindow.xaml">
    <Application.Resources>
        <ResourceDictionary>
            <ResourceDictionary.MergedDictionaries>
                <mica:ThemeDictionary Theme="Auto" /> <!-- Here -->
                <mica:ControlsDictionary /> <!-- And Here -->
            </ResourceDictionary.MergedDictionaries>
        </ResourceDictionary>
    </Application.Resources>
</Application>
```

2. To use the controls just add the following namespace to your Control (Window, Page, Etc)<br/>
```Xaml 
xmlns:controls="clr-namespace:MicaWP.Controls;assembly=MicaWPF"
```
3. Here is an exemple of a Control (MicaTextBox)
```Xaml
<controls:TextBox Height="34" Watermark="Test01" />
```

## Result:
![image](https://user-images.githubusercontent.com/80013536/166505511-22abaa94-9b4a-4dd9-88fc-21e1ab4df4bd.png)