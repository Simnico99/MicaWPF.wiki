## Contents
  <ol>
    <li>
      <a href="#basic-explanation">Basic Explanation</a>
    </li>
    <li>
      <a href="#usage">Usage</a>
    </li>
    <li>
      <a href="#results">Results</a>
    </li>
  </ol>

## Basic Explanation
This way should only be used when using a 3rd party window or for compatibility reasons with your custom window style etc.
The recommanded way is explained here: [Quick Start](https://github.com/Simnico99/MicaWPF/wiki/Quick-start).

## Usage
MainWindow.xaml.cs
```CSharp
using System.Windows;
using MicaWPF.Helpers;

namespace MicaWPF.DesktopApp;

public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();
        Loaded += MainWindow_Loaded; //You should only enable it when the window is loaded (Add this line)
    }

    private void MainWindow_Loaded(object sender, RoutedEventArgs e)  //Add this entire method or add the method EnableMica to your Loaded event method.
    {
        this.EnableBackdrop();
    }
}
```

## Results
Windows 11:<br/>
![image](https://user-images.githubusercontent.com/80013536/162547677-04d5649b-adc7-4185-b25a-e94b3f140500.png)

Windows 10:<br/>
![image](https://user-images.githubusercontent.com/80013536/162547785-fadb30c1-da1c-477d-805e-78cf7a2f0129.png)


