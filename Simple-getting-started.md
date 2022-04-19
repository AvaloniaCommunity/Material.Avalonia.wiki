## Getting started

The way to getting started with our styles library is pretty easy and similar like [MDIX](https://github.com/MaterialDesignInXAML/MaterialDesignInXamlToolkit/wiki/Super-Quick-Start) and [Mahapps.Metro](https://github.com/MahApps/MahApps.Metro/wiki/Quick-Start). 

1. First step is create AvaloniaUI Application
2. After that you can install our library from NuGet (`Install-Package Material.Avalonia`), or use `dev-branch` releases by [following this documentation](https://github.com/AvaloniaCommunity/Material.Avalonia/wiki/Using-nightly-build-feed). The alternative way to use `dev-branch` releases is build it by yourself.

<!-- TODO: Add more detailed information about build dev-branch yourself -->
<!-- Obsoleted documentation are wrapped with comment area -->
<!--
 or build our [dev-branch](https://github.com/AvaloniaUtils/material.avalonia/tree/dev) for try pre-release updates.
> ~~Do not forgot add references `Material.Styles`, `Material.Colors` and `Material.Ripple` to your new project if you want to use dev-branch prerelease.~~
> 
> You can [follow this documentation](https://github.com/AvaloniaCommunity/Material.Avalonia/wiki/Using-nightly-build-feed), if you want to use dev-branch library! This way will much easier to deploy Material.Avalonia dev-branch.
-->

3. Edit your App.axaml to following:
```xml
<Application xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:themes="clr-namespace:Material.Styles.Themes;assembly=Material.Styles"
             x:Class="Your.Avalonia.Application.App">
    <!-- Use above one if you are using Material.Avalonia 3.0.0-rc0 or newer -->
    <Application.Styles>
      <themes:MaterialTheme BaseTheme="Light" PrimaryColor="Teal" SecondaryColor="Amber" />
    </Application.Styles>

    <!-- or this one if you are using v2 library -->
    <Application.Resources>
        <themes:BundledTheme BaseTheme="Light" PrimaryColor="Teal" SecondaryColor="Amber"/>
    </Application.Resources>
    <Application.Styles>
      <StyleInclude Source="avares://Material.Avalonia/Material.Avalonia.Templates.xaml" />
    </Application.Styles>
</Application>
```
4. Modify your MainWindow.axaml to following
```xml
<Window ...
        xmlns:styles="clr-namespace:Material.Styles;assembly=Material.Styles"
        ...>
    <StackPanel>
        <styles:Card Margin="16">
            <TextBlock Classes="Headline6" Text="Hello world with Material.Avalonia!"/>
        </styles:Card>
    </StackPanel>
</Window>
```
5. Run your application.

Your application will appear an Window to following:

![Hello-World-Window](https://github.com/AvaloniaUtils/material.avalonia/raw/dev/wiki/images/hello-world-window.png)


<!-- TODO: Copypasta :P just kidding -->