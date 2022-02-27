Breaking changes are sometimes unavoidable. We stick to SemVer and try to do proper versioning. All breaking changes are described here.

# 2.5.0 -> 3.0.0-rc0
### Styling 
- Remove all legacy styling artifacts (There was no option to use them before anyway): 
  - Removed all resources (`MaterialDesignColor.*.xaml`)
  - Remove `Swatch` and `Hue` classes
  - Remove obsolete `SecondaryAccentBrush`, `SecondaryAccentForegroundBrush`, `ValidationErrorColor` (Use proper versions, defined at [wiki](https://github.com/AvaloniaCommunity/Material.Avalonia/wiki/Brush-Names))
- Make old styling methods obsolete: `BundledTheme`, `IThemeManager`, `PaletteHelper`, `ThemeManager`, `ResourceDictionaryExtensions.SetTheme`, `ResourceDictionaryExtensions.GetTheme`, `ResourceDictionaryExtensions.GetThemeManager`. (See how to migrate [here](https://github.com/AvaloniaCommunity/Material.Avalonia/wiki/Advanced-theming#migrating-25---30))
- Material.Dialog reworks. More info [#156](https://github.com/AvaloniaCommunity/Material.Avalonia/issues/156)
- Removed Material.Icons dependency (must be installed separately from [Material.Icons.Avalonia](https://github.com/AvaloniaUtils/Material.Icons.Avalonia)) #127