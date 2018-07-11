# Creating your main game window
* Create new Class file in your project at Solution Explorer and name it e.g. "MainWindow.cs"

![Creating Class file](https://github.com/craftersmine/craftersmine-GameEngine/raw/master/wikiimages/CreatingNewClassFile.png)
* Add main `using` directives
```csharp
using craftersmine.GameEngine.System;
using craftersmine.GameEngine.Content;
using craftersmine.GameEngine.Input;
using craftersmine.GameEngine.Utils;
```
* Make class inherited from GameWindow
```csharp
public class MainWindow : GameWindow
{

}
```
* There you get error, says, "There is no argument given that corresponds to the required formal parameter 'title' of 'GameWindow.GameWindow(string, int, int)'", let's fix this!
* Add `MainWindow` constructor
```csharp
public MainWindow() : base("Game Window Title goes here", 1280, 768) // There is arguments of window (Game window title, width and height)
{ }
```
You need to get this class definition:
```csharp
public class MainWindow : GameWindow
{
    public MainWindow() : base("Game Window Title", 1280, 768)
    { }
}
```
There is created your game window.