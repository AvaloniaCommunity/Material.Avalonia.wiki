# NuGet Package Sources
## Add new packages source:  
URL:
```
https://nuget.pkg.github.com/AvaloniaCommunity/index.json
```
Login:
```
SKProCH
```
Password:
```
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
```
![](https://user-images.githubusercontent.com/29896317/129478956-bc73c1e5-be03-41f9-a597-9571b10beef2.png)  
Login and password required because GitHub [doesn't allow to fetch and download *public packages at public repositories* without authentication.](https://github.community/t/download-from-github-package-registry-without-authentication/14407) 

## nuget.config
If you are creating a [`nuget.config`](https://docs.microsoft.com/en-us/nuget/reference/nuget-config-file) file manually, then you can copy and paste this one:

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
    <packageSources>
        <add key="Material.Avalonia Nightly" value="https://nuget.pkg.github.com/AvaloniaCommunity/index.json" />
    </packageSources>
    <packageSourceCredentials>
        <github>
            <add key="Username" value="SKProCH" />
            <add key="ClearTextPassword" value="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" />
        </github>
    </packageSourceCredentials>
</configuration>
```