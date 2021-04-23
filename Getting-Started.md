# Getting Ready
* Download the CodeSpells Plugins folder: https://codespells-org.s3.amazonaws.com/Temp/Plugins.7z
* Download the CodeSpells Scripts folder: https://codespells-org.s3.amazonaws.com/Temp/Scripts.7z
* Clone the Unreal Github repository into your Documents directory: https://github.com/srfoster/unreal. Run `raco pkg install` inside the cloned directory (if this doesn't work, you need to download [Racket](https://download.racket-lang.org/), setup the environment variable for Racket, and re-open your terminal.)
* 

# Creating a Starter Project
* Create a new blank Unreal Project with all the Default settings. Call this project "CodeSpellsRacketStarter".
* Move the Plugins folder into the CodeSpellsRacketStarter/ folder that was created by Unreal.
* Restart Unreal (this is smart to do whenever you drag new files/folders into your Unreal project)
* In Unreal, find the RacketUnrealJSServer Content folder. Drag the JS blueprint inside of the Javascript folder into the world.
* Make a new blueprint inside of your Content folder called CubeSpawner. Drag this blueprint into your world, well above the floor.
* Open the Blueprint editor for this new blueprint. 
* Create a new function called "SpawnCube". Drag the exec pin out and call Spawn Actor from Class. 
* In the Content folder, create a Cube blueprint. Open this blueprint -> Add Component -> Cube.
* Back in the SpawnCube blueprint, select the Cube as the class for Spawn Actor From Class. For the Spawn Transform parameter, pull in a GetActorTransform node.
* In the world outliner, click Edit JS. Expand Class Assets in the Details panel of the JS blueprint. Under the add a new Class Asset called CubeSpawner and choose as the class CubeSpawner.
* Add the contents of the downloaded Scripts folder to the Scripts folder inside of your Unreal project.
* Press "Play" for your game. In the Javascript Console type:
GWorld.GetAllActorsOfClass(Root.ResolveClass('CubeSpawner')).OutActors[0].SpawnCube(). If your CubeSpawner spawns a Cube, we're doing good!
* Package this project: File -> Package -> Windows. Choose a location for your Built game.

# Setting Up a Racket File
* The first time you open Racket, you may need to set the language in the bottom left of the IDE to Racket.
* Paste the following into Racket:
```
#lang at-exp racket
(require unreal)

(unreal-eval-js @unreal-value{
GWorld.GetAllActorsOfClass(Root.ResolveClass('CubeSpawner')).OutActors[0].SpawnCube()
})
```
* Save this file in the same directory as the Unreal build. 
