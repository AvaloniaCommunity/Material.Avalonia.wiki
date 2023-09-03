## Summary
`ButtonAssist` provides additional properties / settings for `<Button/>` and widgets based on `Button` with our styles library.

###### Available properties / settings
- `DefaultCornerRadius` (readonly, default value is 4.0)
- `CornerRadius`
- `HoverColor`
- `ClickFeedbackColor`

## Example
Customize corner radius to 16dp for button:
```xml
<Button Content="Custom corner radius" assist:ButtonAssist.CornerRadius="16"/>
```
![](https://github.com/AvaloniaUtils/material.avalonia/raw/master/wiki/images/button-assist/example.png)