Note: This guide is Work In Proggress.
Currently does not include Docked / External Keyboard controls


# Getting Started:

## C64 Core Controls:
Note: these controls covers the Analogue Pocket and C64 core menus, for in-game controls please refer to [LINK TO IN-GAME CONTROLS]
### Analogue Pocket Controls (no dock or keyboard)

Front side:
| **Pocket Controls**   | **OSD Menu controls**   | **Core menu controls**
| :-------------------- | :---------------------- | :-------------------- |
|🟧 Directional pad     | Moves the cursor         | Moves the selection bar
|🟩 Confirm button      | Confirms selection       | Confirms Selection
|🟪 Back/Cancel button  | Cancels selection        | Goes back to previous menu / exits menu
|⬜ Analogue button     | Not used                 | Opens / Closes Analogue Settings menu
|🟨 Select button       | Opens / Closes OSD Menu  | Not Used

Back side: 
| **Pocket Controls**   | **OSD Menu controls**   | **Core menu controls**
| :-------------------- | :---------------------- | :-------------------- |
|🟥 R Shoulder-button            | Moves one tab right in OSD menu | Not Used
|🟦 L Shoulder-button            | Moves one tab left in OSD menu | Not Used

<details>
  <summary>Analogue Pocket Controls visualized:</summary>
Front controls:

![Front](https://github.com/markus-zzz/myc64-pocket/assets/64440112/d3c04bd5-b901-4d23-a539-422567bab813)

Back controls:

![Back](https://github.com/markus-zzz/myc64-pocket/assets/64440112/053fc3b7-9716-48df-823c-bd1ac3a6b4ec)

</details>

### Loading .prg rom files
This step assumes you have the core and system files installed as described in [the main readme](https://github.com/markus-zzz/myc64-pocket#setup) ( you can also use [Pupdate](https://github.com/mattpannella/pupdate/releases) to have it done automatically ) and that you have at least 1 .prg rom file in your assets/common folder. i will be using Bubble Bobble as an example for the visual guide.

0. Start the core
1. Press ⬜ Analogue button to open the Openfpga settings menu
2. Use the 🟧 Directional pad to select "Core Settings" and confirm with 🟩 Confirm button
3. 🟧 Navigate to "Load PRG Slot #0" and 🟩 Confirm
4. 🟧 Navigate to the PRG file you want to load and 🟩 Confirm
5. Exit the Analogue settings menu by pressing ⬜ Analogue button or 🟪 Back/Cancel button
6. Press the 🟨 Select button to open the OSD Menu
7. Press the 🟥 R button or 🟦 L button to change to the [PRGS] tab, it should show the path to the PRG selected in step 4, if it doesn't, start again from step 1.
8. Press 🟩 Confirm to inject the PRG and then press 🟥 R button or 🟦 L button to change back to the [Keyobard] tab
9. Use the 🟧 Directional pad to move the cursor over the keyboard to select the letters "R" "U" "N", pressing 🟩 Confirm to type each letter into the C64 prompt
10. 🟧 Navigate the cursor over the [RET] key and press 🟩 Confirm to start loading the game.

<details>
  <summary>Visualized guide:</summary>

1.

![Step 1](https://github.com/markus-zzz/myc64-pocket/assets/64440112/1c9c76c4-9490-49ae-8e74-ee23a4fc0462)

2.

![Step 2](https://github.com/markus-zzz/myc64-pocket/assets/64440112/bd6e5daf-3d8b-4401-a909-58822a90db35)

3.

![Step 3](https://github.com/markus-zzz/myc64-pocket/assets/64440112/15e48069-f5b3-4ff8-90ed-4017de24c666)

4.

![Step 4](https://github.com/markus-zzz/myc64-pocket/assets/64440112/d3caee47-7438-4a70-92f9-d31c34b8a470)

5.

![Step 5](https://github.com/markus-zzz/myc64-pocket/assets/64440112/c8f3b9d8-edb8-475d-8dac-b16e9b016fc3)

6.

![Step 6](https://github.com/markus-zzz/myc64-pocket/assets/64440112/45271b70-168f-4f9a-8719-6b98d537c515)

7.

![Step 7](https://github.com/markus-zzz/myc64-pocket/assets/64440112/9e356608-437e-44ae-beea-34d5555ca9c6)

8.

![Step 8](https://github.com/markus-zzz/myc64-pocket/assets/64440112/9abb50bd-e622-4894-86be-6dd4ed8755b3)

9.

![Step 9](https://github.com/markus-zzz/myc64-pocket/assets/64440112/5905c316-5644-41d0-90e7-5f8029b57a6e)

10.

![Step 10](https://github.com/markus-zzz/myc64-pocket/assets/64440112/5ab28c9e-c959-462d-bc45-05210858246b)

Success

![Success](https://github.com/markus-zzz/myc64-pocket/assets/64440112/76e1013d-b582-475e-916d-3c022867fe54)


</details>

### Note:
If the game starts immediately on step 8, make sure you're using crunched PRG files. 
Even if the game seems to start fine, you can get glitches/errors in sound and graphics, and the game can spontaneously crash.


## Docked / External Keyboard controls:
[TO BE ADDED]



This core is still in Beta, so not every game will work.
you can check the [Wiki for confirmed working PRGs](https://github.com/markus-zzz/myc64-pocket/wiki/Working-PRGs).
the list is very sparse at the moment, so do consider adding to it.



