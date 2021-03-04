> Warning: You have to install an package named `Material.Dialog` to your project for use this widget / feature.<br/>
> Warning: This feature are available in `dev` branch only, it will be shipped to `master` branch when ready for update!<br/>
> This page is still incomplete!

## Summary
`CustomDialog` is a dialog that allows you attaching your custom content.

###### Available properties / settings
`CustomDialogBuilderParams`
- `DialogButtons`
- `ButtonsOrientation`
- `NegativeResult`
- `Content`

## Example
Create and show "Hello world!" in `CustomDialog` by using `DialogHelper`.
```csharp
var dialog = DialogHelper.CreateCustomDialog(new CustomDialogBuilderParams(){
    Content = "Hello world!"
});
dialog.Show();
```