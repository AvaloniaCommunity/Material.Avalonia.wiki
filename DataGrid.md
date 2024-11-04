[Nuget.Material.Avalonia.DataGrid]: https://www.nuget.org/packages/Material.Avalonia.DataGrid/

The `DataGrid` control is a control that displays data in a customizable grid.

## Installing and using

If you want to use `DataGrid` control, add [Material.Avalonia.DataGrid][Nuget.Material.Avalonia.DataGrid] package:
```shell
dotnet add package Material.Avalonia.DataGrid
```
[![Nuget.Material.Avalonia.DataGrid](https://img.shields.io/nuget/vpre/Material.Avalonia.DataGrid?label=Material.Avalonia.DataGrid&style=flat-square)][Nuget.Material.Avalonia.DataGrid]
[![Nuget.Material.Avalonia.DataGrid](https://img.shields.io/nuget/dt/Material.Avalonia.DataGrid?color=blue&label=Downloads&style=flat-square)][Nuget.Material.Avalonia.DataGrid]

If you are using MaterialTheme[Base] styles should be included automatically.  
However, sometimes this is not the case. [Reported issues on browser](https://github.com/AvaloniaCommunity/Material.Avalonia/issues/410), probably something AOT related. Anyway, if this happens (DataGrid are invisible), you must add `MaterialDataGridStyles` to your `App.axaml`:
```xaml
<Application ...
  xmlns:dataGrid="clr-namespace:Material.Avalonia.DataGrid;assembly=Material.Avalonia.DataGrid"
  ...

  <Application.Styles>
    ...
    <dataGrid:MaterialDataGridStyles/>
```

## Various ScrollBar styles in DataGrid

#### Default
By default DataGrid have `Modern` ScrollBars.  
![](https://github.com/AvaloniaUtils/material.avalonia/blob/master/wiki/images/data-grid/DefaultScrollBar.png)

#### Classic
Add `ClassicScrollBar` to DataGrid `Classes` property.  
![](https://github.com/AvaloniaUtils/material.avalonia/blob/master/wiki/images/data-grid/ClassicScrollBar.png)

#### Mini
Add `MiniScrollBar` to DataGrid `Classes` property.  
![](https://github.com/AvaloniaUtils/material.avalonia/blob/master/wiki/images/data-grid/MiniScrollBar.png)

## Disable hovering scrollbars
In the case of using `Modern` and `Mini` scrollbars, allows to make them so that they do not float on top of the DataGrid rows, but are to the side of them.  
Add `DisableHoveringScrollBar` to DataGrid `Classes` property.  
![](https://github.com/AvaloniaUtils/material.avalonia/blob/master/wiki/images/data-grid/DisableHoveringScrollBar.png)