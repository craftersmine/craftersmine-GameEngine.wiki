# Getting started
### Download latest binaries release
* Firstly, you need to download latest GameEngine release from [here](https://github.com/craftersmine/craftersmine-GameEngine/releases)
* Extract engine libraries in some folder which you can find them later
### Creating new Windows Forms Project and referencing engine libraries
* Create new Windows Forms Project in Visual Studio

![Creating Project](https://github.com/craftersmine/craftersmine-GameEngine/raw/master/wikiimages/CreateProject.png)
* Add references of engine libraries to your project

![Adding references](https://github.com/craftersmine/craftersmine-GameEngine/raw/master/wikiimages/AddReferences.png)

Click on "Browse" button -> Go to engine libraries directory -> Select all libraries -> Press OK -> And again press OK

![Selecting references](https://github.com/craftersmine/craftersmine-GameEngine/raw/master/wikiimages/SelectReferences.png)
* Remove auto-created form from your project

![Removing form](https://github.com/craftersmine/craftersmine-GameEngine/raw/master/wikiimages/RemoveForm.png)
* Enter to "Program.cs" file
* Remove `Application.Run(new Form1())` line
* Add main `using` directives
```csharp
using craftersmine.GameEngine.System;
using craftersmine.GameEngine.Content;
using craftersmine.GameEngine.Input;
using craftersmine.GameEngine.Utils;
```

You are ready to create your game now!