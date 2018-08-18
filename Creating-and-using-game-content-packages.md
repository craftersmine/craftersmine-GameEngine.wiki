# Creating and using game content packages
Content package stores game sounds, sprites, strings, animation data in one file and makes use of these files simple
To create packages:
* Firstly you need to download latest content packager, you can get it [here](https://github.com/craftersmine/craftersmine-GameEngine/releases)
* Launch the Content Packager Utility
You will see this window:

[Content Packager Window](https://github.com/craftersmine/craftersmine-GameEngine/raw/master/wikiimages/ContentPackager.png)
* Press on "Plus" button to add file into package
* After adding needed files press "Create package" and select package path

### Creating animation
To create animation create a simple text file with this extention `.amd` and content:
```
frameCount=6
frameTickTrigger=10
frameWidth=32
```
* `frameCount` property is says to engine how much frames of animation contains animation texture (in this case is 6 frames of animation)
* `frameTickTrigger` property says to engine how long is frame shows to player (in this case is the frame switches to next every 10th tick)
* `frameWidth` property says to engine which width of frame in texture (in this case is the frame width is 32px, and total image size is 192x32px or 32x32px per frame)

then create texture with same name as animation metadata file, e.g. `animation.png` for texture and `animation.amd` for animation metadata. Content packager automaticaly detect animation metadata and split it.

### Creating strings list
To create strings list (like localizaiton files or something) you need to create simple text file with `.strings` extention

## Using content in game
* Create an instance of `ContentStorage` anywhere you want.
It must seems like that
```csharp
ContentStorage package = new ContentStorage("contentpack"); // It will load package with name "contentpack" from "content" directory of your game ("\gameroot\content\contentpack.gep")
```
* To load texture: Call `package.LoadTexture("texturename")`. It will return `Texture` instance that you can use anywhere you want
* To load animation: Call `package.LoadAnimation("animationname")`. It will return `Animation` instance that you can use anywhere you want
* To load audio: Call `package.LoadAudio("texturename")`. It will return `Audio` instance that you can use anywhere you want
* To load strings: Call `package.LoadStrings("texturename")`. It will return `String` array of lines from file that you can use anywhere you want

### Applying content
* To apply texture use `ApplyTexture(Texture texture)` or `AddTexture(string textureName, Texture texture)` and then `ApplyAddedTexture(string textureName)` for GameObject or use `SetBackgroundTexture(Texture texture)` for Scene
* To apply animation use `ApplyAnimation(Animation animation)` or `AddAnimation(string animationName, Animation animation)` and then `ApplyAddedAnimation(string animationName)` for GameObject
* To apply audio create `AudioChannel` instance and use `AddAudioChannel(AudioChannel audioChannel)` and then `PlayAudioChannel(string audioChannelName)`