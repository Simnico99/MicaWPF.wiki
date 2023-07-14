## Contents
<details open="open">
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#systembackdroptype">SystemBackdropType</a>
      <ul>
        <li><a href="#usage-exemple">Usage Exemple</a></li>
        <li><a href="#results">Results</a></li>
      </ul>
    </li>
    <li>
      <a href="#captionheight">CaptionHeight</a>
      <ul>
        <li><a href="#usage-exemple-1">Usage Exemple</a></li>
      </ul>
    </li>
    <li>
      <a href="#changetitlecolorwheninactive">ChangeTitleColorWhenInactive</a>
      <ul>
        <li><a href="#usage-exemple-2">Usage Exemple</a></li>
      </ul>
    </li>
    <li>
      <a href="#titlebarcontent">TitleBarContent</a>
      <ul>
        <li><a href="#usage-exemple-3">Usage Exemple</a></li>
        <li><a href="#results-1">Results</a></li>
      </ul>
    </li>
    <li>
      <a href="#titlebartype">TitleBarType</a>
      <ul>
        <li><a href="#usage-exemple-4">Usage Exemple</a></li>
        <li><a href="#results-2">Results</a></li>
      </ul>
    </li>
  </ol>
</details>

#### SystemBackdropType
The `SystemBackdropType` property will dictate how the background of the window will behave see results to see the type available.
##### Usage Exemple:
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

##### Results:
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

#### CaptionHeight
The `CaptionHeight` property will change the size of the grabbable area in the title bar, this means when grabbing the window the area will be this size in pixel.
##### Usage Exemple:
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

#### ChangeTitleColorWhenInactive
The `ChangeTitleColorWhenInactive` property changes if the text Titlebar text will change color when the Window is inactive.
##### Usage Exemple:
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

#### TitleBarContent
The `TitleBarContent` property let you add controls in the titlebar
##### Usage Exemple:
```Xaml
<mica:MicaWindow.TitleBarContent>
    <StackPanel Orientation="Horizontal">
        <TextBlock VerticalAlignment="Center">Hello From the TitleBar!</TextBlock>
        <controls:MicaButton Margin="5,0,0,0" Content="TitleBar Button!" />
    </StackPanel>
</mica:MicaWindow.TitleBarContent>
```
##### Results:
![image](https://user-images.githubusercontent.com/80013536/168130242-5dfe6cf8-a28c-4e17-8b57-9857a7c705b3.png)


#### TitleBarType
The `TitleBarType` property let you switch between a Win32 (Default) or WinUI styled TitleBar.
##### Usage Exemple:
```Xaml
<mica:MicaWindow  
        x:Class="MicaWPF.DesktopApp.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
       xmlns:mica="clr-namespace:MicaWPF.Controls;assembly=MicaWPF" 
        mc:Ignorable="d"
        Title="MainWindow" 
        Height="450" 
        Width="800"
        TitleBarType="WinUI">
    <Grid>

    </Grid>
</mica:MicaWindow>
```
##### Results:
```xaml
TitleBarType="Win32"  
```
![image](https://user-images.githubusercontent.com/80013536/199700712-92f7e9dc-572c-4095-8b13-037135f97755.png)
```xaml
TitleBarType="WinUI" <!-- This is the default one --> 
```
![image](https://user-images.githubusercontent.com/80013536/199700565-82afd2bd-12c3-45ed-8c01-e38defe688f0.png)


