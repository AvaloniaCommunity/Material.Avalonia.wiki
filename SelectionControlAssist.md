## Summary
`SelectionControlAssist` provides some properties for decorations of `CheckBox` and `RadioButton`.

###### Available properties / settings
`Size`<br/> 
`Foreground`<br/>
`InnerForeground` (only RadioButton supported)<br/>

## Example
Change decoration `Size` to 24 of `CheckBox`
```xml
<CheckBox ... 
          assists:SelectionControlAssist.Size="24"
          ... />
```

Change decoration `Size` to 24 of `CheckBox`, but using `Style` to affects all checkboxes under this `StackPanel`.
```xml
<StackPanel ...>
    <StackPanel.Styles>
        <Style Selector="CheckBox">
            <Setter Property="assists:SelectionControlAssist.Size" Value="24"/>
        </Style>
    </StackPanel.Styles>
    <CheckBox Content="1"/>
    <CheckBox Content="2"/>
    <CheckBox Content="3"/>
    <CheckBox Content="4"/>
</StackPanel>
```