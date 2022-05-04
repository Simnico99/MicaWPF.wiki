## Contents
<details open="open">
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#AccentColorService">AccentColorService</a>
      <ul>
        <li><a href="#Usage">Usage</a></li>
      </ul>
    </li>
    <li>
      <a href="#ThemeService">ThemeService</a>
      <ul>
        <li><a href="#Usage">Usage</a></li>
        <li><a href="#Methods">Methods</a></li>
        <ul>
          <li><a href="#UpdateAccentsFromWindows">UpdateAccentsFromWindows</a></li>
          <li><a href="#updateaccentscolor">UpdateAccents(Color)</a></li>
        </ul>
      </ul>
    </li>
  </ol>
</details>

## AccentColorService

### Usage

This service uses the singleton pattern so only one Class is initialized by software.
In order to use it you have to use <br/> ```AccentColorService.GetCurrent()``` <br/> instead of <br/> ```new AccentColorService()```

### Methods

#### UpdateAccentsFromWindows()
This method will set your software to use the user current defined Windows accent color as the software default accent color. (Enabled by default)
##### Usage Exemple:
```CSharp
var accentColorService = AccentColorService.GetCurrent();
accentColorService.UpdateAccentsFromWindows();
```
##### Result:
![image](https://user-images.githubusercontent.com/80013536/166698178-79d0a0c1-89c1-4fcc-b09e-08d1bd1e1da8.png)
![image](https://user-images.githubusercontent.com/80013536/166698242-83c2328a-78a9-4334-bcf4-3c864d41d4df.png)

#### UpdateAccents(Color)
This method will set your software to use a##### Usage Exemple:
```CSharp
var accentColorService = AccentColorService.GetCurrent();
accentColorService.UpdateAccentsFromWindows();
```
##### Result:
![image](https://user-images.githubusercontent.com/80013536/166698178-79d0a0c1-89c1-4fcc-b09e-08d1bd1e1da8.png)
![image](https://user-images.githubusercontent.com/80013536/166698242-83c2328a-78a9-4334-bcf4-3c864d41d4df.png)


## ThemeService

### Usage

This service uses the singleton pattern so only one Class is initialized by software.
In order to use it you have to use <br/> ```ThemeService.GetCurrent()``` <br/> instead of <br/> ```new ThemeService()```

### Methods