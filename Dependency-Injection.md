## Contents
1. [Prerequesite](#Prerequesite)
2. [Usage](#Usage)
3. [Result](#Result)

## Prerequesite
You will need to install the MicaWPF.DependencyInjection NuGet Package.

#### NuGet
1. Download via the Nuget package manager or use the NuGet Command line.
   ```sh
   Install-Package MicaWPF.DependencyInjection 
   ```
2. If you have used the NuGet Command line restore de packages.
   ```sh
   nuget restore ProjectName.sln
   ```

## Usage
It is easy to implement just add ```.UseMicaWPF()``` to your ```IHostBuilder```.

```CSharp
//Without Options
var builder = new HostBuilder();
builder.UseMicaWPF();

//With Options
var builder = new HostBuilder();
builder.UseMicaWPF(options => 
{
    options.AccentColor = Color.FromArgb(1, 255, 100, 100);
    options.UpdateAccentFromWindows = false;
    options.Theme = WindowsTheme.Dark;
    options.IsThemeAware = false;
});
```

It allows you to access the ```IThemeService``` and ```IAccentService``` from dependency injection.
See [how to change theme or accent color.](https://github.com/Simnico99/MicaWPF/wiki/Change-Theme-or-Accent-color)