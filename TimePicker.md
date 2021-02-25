> Warning: You have to install an package named `Material.Dialog` to your project for use this widget / feature.<br/>
> Warning: This feature are available in `dev` branch only, it will be shipped to `master` branch when ready for update!
## Summary
TimePicker is a dialog, represents feature of picking time. This feature are ready for use since commit-[1f782629bdfb7eba034e00da37781e4470fb83fc](https://github.com/AvaloniaUtils/material.avalonia/commit/1f782629bdfb7eba034e00da37781e4470fb83fc).

## Usage
```csharp
// Create TimePicker dialog instance
var dialog = DialogHelper.CreateTimePicker(new DateTimePickerDialogBuilderParams()
{
	Borderless = true,
	StartupLocation = WindowStartupLocation.CenterOwner,
	NegativeResult = new DialogResult("cancel"),
	PositiveButton = new DialogResultButton()
	{
		Content = "CONFIRM",
		Result = "confirm",
	},
	NegativeButton = new DialogResultButton()
	{
		Content = "CANCEL",
		Result = "cancel",
	}
});
// Show TimePicker and await result
var result = dialog.ShowDialog(window);
Console.WriteLine(result.GetTimeSpan());
```