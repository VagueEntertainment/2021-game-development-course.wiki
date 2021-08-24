Now that you have forked the repository it is important to understand what has been given to you and how you will be expected to continue building your game using it. This will be a quick lesson because I'm sure you're eager to start modeling things to go in your game.
Directory structure:
```
.
├── Assets
│   ├── Models
│   │   ├── rock1.blend
│   │   ├── rock1.blend1
│   │   ├── rock1.glb
│   │   ├── rock1.glb.import
│   │   ├── rock1.glb.unwrap_cache
│   │   ├── rock1.material
│   │   └── Textures
│   │       ├── gravel.png
│   │       ├── gravel.png.import
│   │       ├── rock1.png
│   │       └── rock1.png.import
│   ├── README.md
│   └── Sounds
│       ├── BGM
│       │   └── README.md
│       ├── README.md
│       └── SFX
│           └── README.md
├── Backend
│   ├── Mistro.gd
│   └── Mistro.tscn
├── default_env.tres
├── icon.png
├── icon.png.import
├── LICENSE
├── project.godot
├── README.md
├── Scenes
│   ├── Levels
│   │   ├── Attract.tscn
│   │   ├── Scripts
│   │   │   └── TestGround.gd
│   │   └── TestGround.tscn
│   ├── Main.tscn
│   ├── Models
│   │   ├── Enemies
│   │   │   └── README.md
│   │   ├── Items
│   │   │   └── README.md
│   │   ├── Misc
│   │   │   ├── README.md
│   │   │   ├── rock1.bin
│   │   │   ├── rock1.tscn
│   │   │   └── Scripts
│   │   │       └── rocks.gd
│   │   ├── Player
│   │   │   ├── PlayerTemplate.tscn
│   │   │   └── README.md
│   │   └── README.md
│   ├── README.md
│   ├── Sprites
│   │   └── README.md
│   └── UI
│       ├── default.theme
│       ├── Elements
│       │   ├── CenterMenu.tscn
│       │   ├── LeftMenu.tscn
│       │   ├── RightMenu.tscn
│       │   └── Test.tscn
│       ├── MainMenu.tscn
│       └── README.md
└── Scripts
    ├── Main.gd
    ├── Player
    │   └── Player.gd
    └── UI
        ├── MainMenu.gd
        └── Menus.gd

```

Each directory is designed to organize one aspect of the project. At first this may seem convoluted, but once your files start to number in the 100s or even 1000s a strict organizational structure will keep you project from becoming an unruly mess. Lets go over each Folder and what they are for.

### Top Level
This directory is the starting point for your project. It should only ever contain items that are needed by Godot to properly launch and export the project. 

### Assets
This directory stores the "RAW" files for your project. Below this directory you will find:

* **Models**: Created in blender and the exports generated from those models will be stored here. The Textures sub folder will be used to store the images needed for your blender files. 
> Note: We will go over the proper way to export models from blender into your project at a later date. However, you can learn a lot about the process by looking at the provided rock.blend file found in the project.

* **Sounds**: SFX (Sound Effects),BGM(Background Music). Both are self explanatory. Godot supports mp3s,oggs,and wav formats so when we create or import these files it will be important to only store the ones we use as they can bog down the project. 

> Note: If you are creating a game under the Vague Entertainment banner or are blood relation to @bflanagin you can request access to previously purchased sound effects and music which are licensed for us to use in our projects. 

### Backend
This folder is for any Scenes or scripts that aid in the creation of the game and minimize the amount of "spaghetti" code that tends to crop up in large game projects.

- **Mistro**: This scene and its script will help orchestrate a good number of tasks in your game. Currently it only contains the functions applied to physics, but other functions will follow as the project grows. Consider using Mistro sparingly as too many "global" functions can be just as bad as having the same function in every scene. 

> Note: Later in the lessons we will add other Backend scripts that help with multiplayer and other networking tasks.

### Scenes
The most important folder in the directory this is where most if not all your Godot creations will go. Everything in Godot is a scene, and the best scenes can function without the need of other scenes. However, a game isn't a game unless they all work in harmony and to that end there must be order. 

* **Levels**: The levels folder will contain the scenes for each level in your game, as well as any attract screen you might use for added affect. Under Levels there is a folder called Scripts which will contain Level specific scripts that you will create as needed.  

* **Models**: Based on the assets you have imported the models folder is where we will store our scripted and scene-i-fied assets. 
  - Enemies: Where enemies go
  - Player: Where the player models goes
  - Items: Where the things that players and Enemies can pick-up and use go.
  - Misc: Where the rest of the world goes
Under each of these folders you can create a Script folder to contain item,enemy,and misc scripts.

We will refrain from having a Script folder for the Player at the moment as most of the Player logic is stored elsewhere.

* **Sprites**:
This folder is here for any 2D objects you might need for your game. Given that this years game is 3D the folder can be left empty. However, if you need to add things here follow the Models folder layout (you could even copy and paste the folder if you want.) 

* **UI**:
What is a game without a User Interface? Here is were we will store the UI elements as well as the scenes needed to make them go. In this directory you will find:
* default.theme: For use in making your UI match your game. We will go over how this is done in another lesson.
* **Elements**: Godot has a power set of default widgets to choose from, however it is best to take those widgets and create elements in which you can build even more complex items. The Elements folder contains these building blocks.
* MainMenu.tscn: Its the main menu... *shrug*

 
### Scripts
In hopes to minimize the number of repeated scripts and code we create a Scripts folder to store our reusable scripts. Unlike backend these scripts have no scene and must be attached to the scenes found in other parts of the project.

* **Player**: Underneath you will find a Player.gd script that can be attached to any Player scene.
* **UI**: Button presses, menu locations, loading and unloading of elements reside here.
* Main.gd: The base script for the game itself. This should be limited to triggering the rest of the game.


For today's activity browse around in the directories and notice how the interact together.
1. Load the game in Godot and play it to see the Attract screen and the menu display and work.  
2. Open the Test ground scene and play it to see how it loads the player and objects.
3. Create or copy over your first model into the Assets folder along with any textures it might have.
4. Use what you learned in Lesson 1 -or- use the [cheat sheet](https://github.com/VagueEntertainment/2021-game-development-course/wiki/Git-workflow-cheat-sheet) to upload your changes to your repository.

I'll check to see what files you have added and what changes you may have made to the project. 
