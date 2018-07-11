# Making Game able to launch
* Open "Program.cs" file
* Add line above 
```csharp
Application.EnableVisualStyles();
Application.SetCompatibleTextRenderingDefault(false);
```
with this content
```csharp
GameApplication.Run(new MainWindow());
```
* Now if you launch your project you can see black window with title setted later

![Game window](https://github.com/craftersmine/craftersmine-GameEngine/raw/master/wikiimages/GameWindow.png)