## Requirements

The only requirements are .NET 6 and Windows. You can check if .NET 6 is installed by running 
one of the following commands:

`dotnet --list-runtimes`: <br />
_Output:_ `Microsoft.NETCore.App 6.0.0 [C:\Program Files\dotnet\shared\Microsoft.NETCore.App]`

`dotnet --list-sdks`: <br />
_Output:_ `6.0.100 [C:\Program Files\dotnet\sdk]`

If the version major number is 6 (i.e., first number in the version), then .NET 6 is installed.

### Other

- **SmartImage** must be added to the system PATH (*`%PATH%`*) environment variable, otherwise context menu integration will not work. **SmartImage** will automatically do this for you. Otherwise, you can read about how to manually do this [here](https://superuser.com/questions/949560/how-do-i-set-system-environment-variables-in-windows-10).
- If the IME (system language) is a non-Romance language (e.g., Japanese or Chinese), some features may not work correctly (i.e., keyboard input, context menu integration). To resolve this, set the IME to English.

## See also

- [Softpedia review](https://www.softpedia.com/get/Multimedia/Graphic/Graphic-Others/SmartImage.shtml)
- [ilovefreesoftware review](https://www.ilovefreesoftware.com/22/windows/reverse-search-images-in-windows-from-context-menu-free-tool.html)

**SmartImage** was inspired by:
- [SauceNao-Windows](https://github.com/RoxasShadow/SauceNao-Windows)
- [SharpNao](https://github.com/Lazrius/SharpNao)