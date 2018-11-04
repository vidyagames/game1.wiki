## Background Info

Minigames should be created using their own scene, because each minigame scene in loaded additively into the overworld scene, and then unloaded when the minigame is complete. All overworld Gameobjects are disabled while the minigame is being played. This allows us to retain references to the overworld objects while in a minigame. You can basically do anything you want in your minigame scene as long as you do a couple things outlined here.

### Setting up a Minigame Scene

1. Create a new scene and save the scene into the Assets->Scenes->Minigames folder.
2. Add the Bootstrapper prefab into your scene
3. Add the CameraRig prefab into your scene
4. Add your scene to the Build Settings

### Interfacing with the game from your scene

1. Create a new script to run your minigame that inherits from the "Minigame Runner" script.
2. On the condition that your minigame is won, call "Passed()" from your script.
3. On the condition that your minigame is lost, call "Failed()" from your script.
4. If your minigame behaviors differently based on difficulty, key off of the LevelManager.MinigameDifficulty variable.

### Loading your minigame from the over-world

## Using an interactable
1. Add an "Interactable" and "MinigameLoader" component to a GameObject in the overworld scene.
2. Set your minigame's scene name and difficulty in the "Scene to Load" field in the MinigameLoader script.