## Contents
<details open="open">
  <summary>Table of Contents</summary>
  <ol>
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
  </ol>
</details>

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

## CaptionHeight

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

## ChangeTitleColorWhenInactive

#### Explanation
The `ChangeTitleColorWhenInactive` property changes if the text Titlebar text will change color when the Window is inactive.

#### Usage
It's easy to use just add the `CaptionHeight` property to your MicaWindow to change it. (True by default)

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
        ChangeTitleColorWhenInactive="False"
        xmlns:mica="clr-namespace:MicaWPF.Controls;assembly=MicaWPF" >
    <Grid>

    </Grid>
</mica:MicaWindow>
```