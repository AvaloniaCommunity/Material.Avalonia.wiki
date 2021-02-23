## Summary
Floating button (or FAB - Floating Action Button) is a button that represents primary, common action of a screen. For more information, please check out [Buttons: floating action button - material.io](https://material.io/components/buttons-floating-action-button).

###### Available properties / settings
`IsExtended` - Change state of floating button.

###### Static methods
```csharp 
public static FloatingButton CreateFloatingButton (MaterialIconKind iconKind, string text = null)
// Create floating button with internal template.
// Element name of icons is PART_Icon, uses type MaterialIcon
// Element name of text is PART_AdditionalText, uses type TextBlock
```

## Available variants of widget:
- Regular (56dp, no classes)
- Mini (40dp)
- Extended (48dp, no classes, controlled by property)

## Available color schemes:
- Light
- Regular (no classes)
- Dark
- Accent