# Quick Start

## 1. Getting the Project Files

Download and unzip the project files. If you know how to use git, then you can instead clone the repo to your computer.

<p align="center">
  <img src="docs/readme/download-from-github.png" alt="download from github" width="400" />
</p>


## 2. Running the Project

Download and install [Godot 4.7 (standard)](https://godotengine.org/download/archive/4.7-stable/)

Run the Godot Engine and Import the project folder (Ctrl+I) then edit the project (Ctrl+E).

<p align="center">
  <img src="docs/readme/import-1.png" alt="import project" width="400" />
  <img src="docs/readme/import-2.png" alt="select the folder with the project.godot file" width="400" />
</p>

## 3. Making a Micro Game

Create a new folder in [project/micro_games/F26](project/micro_games/F26) with the name of your micro game.

Right click in your folder and create a new scene. 

<p align="center">
  <img src="docs/readme/create-mg-1.png" alt="create a new scene for your micro game" width="400" />
</p>

Open the scene you created and right click on the root node. Click `Attach Script...` and create a new script that inherits from the MicroGame class.

<p align="center">
  <img src="docs/readme/create-mg-2a.png" alt="import project" width="400" /> 
  <img src="docs/readme/create-mg-2b.png" alt="create the script" width="400" />
</p>

Right click in your folder and create a new `MicroGameInfo` resource. Open the resource in the Inspector. Drag and drop your scene into the `Game Scene` field under the `Microgame Info` tab.

<p align="center">
  <img src="docs/readme/create-mg-3a.png" alt="create a new resource" width="400" />
  <img src="docs/readme/create-mg-3b.png" alt="select MicroGameInfo" width="400" />
  <img src="docs/readme/create-mg-3c.png" alt="add your game scene" width="400" />
</p>

See [here](project/micro_games/F26/test_micro_game/) for a simple example micro game.

## 4. Playing your Micro Game

Open the [project/micro_game/test_selection.tres](project/micro_games/test_selection.tres) in the Inspector and add your `MicroGameInfo` resource to the `Selected Games` property. 

This will make your game show up in the level select menu, and get randomly selected when the game is being played. If you don't want to run a certain game, then remove it from the `Selected Games`.

<p align="center">
  <img src="docs/readme/play-mg-1.png"  width="400" />
  <img src="docs/readme/play-mg-2.png"  width="400" />
</p>

Click the run button in the top left and play your micro game.