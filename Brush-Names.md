> Since our styles colour system are come from [MDIX](https://github.com/MaterialDesignInXAML/MaterialDesignInXamlToolkit), so they doesn't have differents except namespaces.

Sometimes you may want to use the brushes from our styles library directly in your Avalonia XAML. Typically you'll use them as dynamic resources, so they will synchronize with the current material palette.

# Palette Brush Names

## Primary Colour

* PrimaryHueLightBrush
* PrimaryHueLightForegroundBrush
* PrimaryHueMidBrush
* PrimaryHueMidForegroundBrush
* PrimaryHueDarkBrush
* PrimaryHueDarkForegroundBrush

Notes: `[Light/Mid/Dark]Brush` define the different hues of the colour, and the `[Light/Mid/Dark]ForegroundBrush` define a foreground colour which will show up clearly on that hue.


## Secondary Colour

* SecondaryHueLightBrush
* SecondaryHueLightForegroundBrush
* SecondaryHueMidBrush
* SecondaryHueMidForegroundBrush
* SecondaryHueDarkBrush
* SecondaryHueDarkForegroundBrush

Notes: `[Light/Mid/Dark]Brush` define the different hues of the colour, and the `[Light/Mid/Dark]ForegroundBrush` define a foreground colour which will show up clearly on that hue.

## Example Usage

```xml
<TextBlock Foreground="{DynamicResource PrimaryHueMidBrush}" />
```

# Light/Dark Specific Brush Names
### Backgrounds
* MaterialDesignBackground *- Absolute black or white background color*
* MaterialDesignPaper *- Default background color of window*
* MaterialDesignCardBackground *- Background color for card in casual cases, lighter than MaterialDesignPaper for more better visibility*
* MaterialDesignToolBarBackground *- Background color for toolbar*
* MaterialDesignToolTipBackground *- Background color for tooltips*
* MaterialDesignTextFieldBoxBackground *- Background color for filled textfield*

### Foregrounds
* MaterialDesignBody *- Default foreground color for most widgets*
* MaterialDesignBodyLight *- Foreground color but more lighter (alternative foreground color)*
* MaterialDesignColumnHeader *- Foreground color for DataGrid column headers*
* MaterialDesignDivider *- Foreground color for separator and DataGrid inner separators*

### Feedbacks
* MaterialDesignCheckBoxOff *- Color for unchecked checkboxes*
* MaterialDesignCheckBoxDisabled *- Color for disabled checkboxes*
* MaterialDesignSelection *- Color for field selection*
* MaterialDesignTextFieldBoxHoverBackground *- Background color for filled textfield when focused*
* MaterialDesignTextFieldBoxDisabledBackground *- Background color for filled textfield when disabled*

### Not used
* MaterialDesignChipBackground *- Background color for chip*
* MaterialDesignFlatButtonClick *- Color for flat button when click*
* MaterialDesignFlatButtonRipple *- Ripple color for flat button*
* MaterialDesignSnackbarBackground *- Background color for snackbar*
* MaterialDesignSnackbarMouseOver *- Cursor over feedback color for snackbar*
* MaterialDesignSnackbarRipple *- Ripple color for snackbar*

### Unknown state
* MaterialDesignTextBoxBorder
* MaterialDesignTextAreaBorder
* MaterialDesignTextAreaInactiveBorder