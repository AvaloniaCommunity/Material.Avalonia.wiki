> Warning: You have to install an package named `Material.Dialog` to your project for use this widget / feature.<br/>

## Summary
DatePicker is a dialog, represents feature of picking date. This feature are ready for use since commit-[096b5542e63e15296463cc9feba70df0f980e99d](https://github.com/AvaloniaUtils/material.avalonia/commit/096b5542e63e15296463cc9feba70df0f980e99d).

## Usage
```csharp
// Create DatePicker dialog instance
var dialog = DialogHelper.CreateDatePicker(new DateTimePickerDialogBuilderParams()
{
	Borderless = true,
        ImplicitValue = DateTime.Now,
	StartupLocation = WindowStartupLocation.CenterOwner,
	PositiveButton = new DialogResultButton()
	{
		Content = "CONFIRM",
		Result = "confirm",
	}
});
// Show DatePicker and await result
var result = dialog.ShowDialog(window);
Console.WriteLine(result.GetDate());
```