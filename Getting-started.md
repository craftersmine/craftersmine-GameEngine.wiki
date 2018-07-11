# Getting started
### Download latest binaries release
* Firstly, you need to download latest GameEngine release from [here](https://github.com/craftersmine/craftersmine-GameEngine/releases)
* Extract engine libraries in some folder which you can find them later
### Creating new Windows Forms Project and referencing engine libraries
* Create new Windows Forms Project in Visual Studio
* Add references of engine libraries to your project
* Remove auto-created form from your project and enter to "Program.cs" file
* Remove `Application.Run(new Form1())` line
* Add main `using` directives
```csharp
using craftersmine.GameEngine.System;
using craftersmine.GameEngine.Content;
using craftersmine.GameEngine.Input;
using craftersmine.GameEngine.Utils;
```

You are ready to create your game now!