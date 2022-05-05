## Contents
1. [Prerequesite](#Prerequesite)
2. [Usage](#Usage)
3. [Result](#Result)
## Prerequesite
You will need to install the MicaWPF.Extension NuGet Package.

#### NuGet
1. Download via the Nuget package manager or use the NuGet Command line.
   ```sh
   Install-Package MicaWPF.Extension
   ```
2. If you have used the NuGet Command line restore de packages.
   ```sh
   nuget restore ProjectName.sln
   ```

#### Using source
1. Clone the repo.
   ```sh
   git clone https://github.com/Simnico99/MicaWPF.git
   ```
2. Restore NuGet packages.
   ```sh
   nuget restore MicaWPF.sln
   ```
3. Add the project in your project reference.
## Usage
1. Add the 2 following RessourceDictionary to your App.xaml:
```Xaml
<Application
    x:Class="MicaWPF.Demo"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <Application.Resources>
        <ResourceDictionary>
            <ResourceDictionary.MergedDictionaries>
                <ResourceDictionary Source="pack://application:,,,/MicaWPF;component/Styles/Themes/MicaDark.xaml" /> <!-- Note you can change this one to MicaLight -->
                <ResourceDictionary Source="pack://application:,,,/MicaWPF.Extension;component/Styles/MicaWPF.xaml" />
            </ResourceDictionary.MergedDictionaries>
        </ResourceDictionary>
    </Application.Resources>
</Application>
```
2. To use the controls just add the following namespace to your Control (Window, Page, Etc)<br/>
```Xaml 
xmlns:controls="clr-namespace:MicaWPF.Extension.Controls;assembly=MicaWPF.Extension"
```
3. Here is an exemple of a Control (MicaTextBox)
```Xaml
<controls:MicaTextBox Height="34" Watermark="Test01" />
```
## Result:
![image](https://user-images.githubusercontent.com/80013536/166505511-22abaa94-9b4a-4dd9-88fc-21e1ab4df4bd.png)
