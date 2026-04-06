# User Interface

## Player Choices

The player can make the following choices throughout the game:

* Starting or quitting the game from the **Main Menu**
* Pausing and resuming gameplay via the **Pause Menu**
* Choosing the order in which to visit the three photo locations (no UI prompt — player-driven)
* Taking a photo at each location by using the in-game camera
* Swinging back to Spider-Man's apartment to end the level

---

## Main Menu

The main menu is the first screen the player sees when launching the game. It is presented as a panel floating in front of the player.

It contains two buttons:

* **Play** – starts the game
* **Quit** – exits back to the Oculus home screen

---

## Pause Menu

The pause menu can be opened at any time. It freezes the game world and presents three options:

* **Resume** – returns to gameplay
* **Restart** – resets the current session
* **Quit to Main Menu** – returns to the main menu

---

## In-Game HUD

The HUD is minimal to preserve VR immersion. There are currently two elements displayed during gameplay:

* **Timer** (top-centre) – counts up from the moment the level starts, tracking how long the player has taken. Finishing faster results in a better score.
* **Photos taken** (top-right) – displays how many of the three required photos have been taken (e.g. Photos: 0 / 3).

![In-game HUD screenshot](https://cdn.discordapp.com/attachments/1045886400941273159/1490541007052345524/image.png?ex=69d46dfc&is=69d31c7c&hm=8803e80164e86cd04874411d22a363d64227d8975b5a4d36596dfc1f89108f3c&)

---

## Camera

The player uses a basic in-game camera to take photos at each of the three marked locations. There is no viewfinder or aiming UI — the player points the camera and shoots. Photo quality is scored based on accuracy at the time of the shot, and contributes to the final score at the end of the level.

---

## Results Screen

When the player returns to Spider-Man's apartment after taking all three photos, the level ends and a results screen is shown. This screen totals up the player's score based on two factors:

* **Time** – how quickly the player completed the level
* **Photo quality** – how accurate each of the three photos was

If the player fell into the water at any point during the level, they will receive a **point penalty** on this screen. Falling in the water causes the player to respawn on a nearby building and does not end the run, but it is the only loss condition in the game.