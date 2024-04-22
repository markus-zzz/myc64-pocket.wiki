> [!NOTE]
> This guide is Work In Progress.
> Currently it does not include info about Docked / External Keyboard controls as I don't own a dock.


# How to load and run .PRG rom files:

<details>
  <summary>Index:</summary>

 1,0. [Prerequisites](https://github.com/markus-zzz/myc64-pocket/wiki/Loading-and-running-.prg-files#prerequisites)

 2,0. [C64 Core Controls](https://github.com/markus-zzz/myc64-pocket/wiki/Loading-and-running-.prg-files#myc64-for-analogue-pocket-core-controls)

2,5. [Analogue Pocket controls visualised](https://github.com/markus-zzz/myc64-pocket/wiki/Loading-and-running-.prg-files#analogue-pocket-controls-visualized)

 3,0. [Loading and running .PRG rom files on Analogue Pocket](https://github.com/markus-zzz/myc64-pocket/wiki/Loading-and-running-.prg-files#loading-prg-rom-files-on-analogue-pocket)

3,5. [All steps visualised](https://github.com/markus-zzz/myc64-pocket/wiki/Loading-and-running-.prg-files#all-steps-visualized)
 
 4,0. [TO BE ADDED! Loading .PRG rom files using a dock and external keyboard](https://github.com/markus-zzz/myc64-pocket/wiki/Loading-and-running-.prg-files#docked--external-keyboard-controls)

 5,0. [Troubleshooting](https://github.com/markus-zzz/myc64-pocket/wiki/Loading-and-running-.prg-files#troubleshooting)

 6,0. [Tips](https://github.com/markus-zzz/myc64-pocket/wiki/Loading-and-running-.prg-files#tips)

 7,0. [Important Information](https://github.com/markus-zzz/myc64-pocket/wiki/Loading-and-running-.prg-files#important-information)

</details>


***


## Prerequisites:
This guide assumes the following:

* Have [MyC64 for Analogue Pocket](https://github.com/markus-zzz/myc64-pocket/releases) installed as described in [README.md](https://github.com/markus-zzz/myc64-pocket#setup)

> [!TIP]
> Alternatively, you can use [Pupdate](https://github.com/mattpannella/pupdate/releases) or [Pocket-Sync](https://github.com/neil-morrison44/pocket-sync) to have it installed and ready to go automatically)  

* Have at least one "Crunched" `.PRG` rom file in your `SDCardDrive:\Assets\c64\common` folder.

> [!TIP]
> The `OneLoad64-Games-Collection-v5.7z` archive contains a collection of "Crunched" `.PRG` rom files (located in the `AlternativeFormats\PRGs\Crunched` subfolders in that archive



***


## MyC64 for Analogue Pocket Core Controls:
> [!NOTE]
> These controls covers the Analogue Pocket and MyC64 core menus, for in-game controls please refer to [LINK TO IN-GAME CONTROLS]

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

### Analogue Pocket Controls visualized:
<details>
  <summary>Expand:</summary>

Front controls:

![Front](https://github.com/markus-zzz/myc64-pocket/assets/64440112/d3c04bd5-b901-4d23-a539-422567bab813)

Back controls:

![Back](https://github.com/markus-zzz/myc64-pocket/assets/64440112/053fc3b7-9716-48df-823c-bd1ac3a6b4ec)

</details>


***


## Loading `.PRG` rom files on Analogue Pocket

1. Press the ⬜ [Analogue] button to open the Openfpga settings menu

2. Use the 🟧 [Directional pad] to select "Core Settings" and confirm with the 🟩 [Confirm] button

3. Use the 🟧 [Directional pad] to navigate to "Load PRG Slot #0" and press 🟩 [Confirm]

4. Use the 🟧 [Directional pad] to navigate to the .PRG file you want to load and press 🟩 [Confirm]

5. Exit the Analogue settings menu by pressing either the ⬜ [Analogue] button or the 🟪 [Back/Cancel] button

6. Press the 🟨 [Select] button to open the OSD Menu

7. Press the 🟥 [R] shoulder button or 🟦 [L] shoulder button to change to the "PRGS" tab, the text field should display the path to the PRG selected in step 4, if it’s empty, start again from step 1

8. Press 🟩 [Confirm] to inject the PRG and then Press the 🟥 [R] shoulder button or 🟦 [L] shoulder button to change back to the "Keyboard" tab
> [!CAUTION]
> The PRG should *not* start immediately when you press 🟩 [Confirm] to inject it, if it does, [check HERE before continuing](https://github.com/markus-zzz/myc64-pocket/wiki/Loading-and-running-.prg-files#prg-starts-immediately-on-step-8)

9. Use the 🟧 [Directional pad] to move the cursor around the keyboard to select the letters "R" "U" "N", pressing 🟩 [Confirm] to type each letter into the C64 prompt.

10. Use the 🟧 [Directional pad] to move the cursor over the "RET" key and press 🟩 [Confirm] to start loading the game.

### All steps visualized:
<details>
  <summary>Expand:</summary>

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
 
 

***


## Docked / External Keyboard controls:
> [!NOTE]
> To be added


***

## Troubleshooting:

### .PRG starts immediately on step 8:

If the game starts immediately on step 8, that would be an indication that you're using "un-crunched" .PRG files, as they will replace the entire contents of system RAM, which is not supported.

Normally, .PRG files won't immediately start when you inject them in step 8, but the un-crunched `.PRG` files from the `OneLoad64-Games-Collection-v5.7z` archive can.

This is however easily fixed by clearing out the contents of the `SDCARD:\assets\c64\common` folder and replacing it with the "Crunched" .PRG files from the `AlternativeFormats\PRGs\Crunched` folder located in the `OneLoad64-Games-Collection-v5.7z` archive instead.

> [!CAUTION]
> Even if the game seems to start and even run fine, you can still get  glitches/errors more severe than usual, and/or the game can spontaneously crash.
 

### After copying PRG files, they use excessive amounts of storage space (size on disk)

This is because of something called "Allocation unit size" which is a value that's set when you format a memorycard (or any type of storage drives)

What this value does is specify the minimum size of "data chunks" it allocates when storing files.

<details>
  <summary>Long winded analogy attempting to explain it so everyone can understand:</summary>

Imagine your drive/memorycard is a storage locker filled with boxes. 

The storage locker is a fixed size so you cant change the amount of storage space for the boxes (like a drive has a fixed maximum storage size)

The boxes can only hold one thing each, but they can be combined to store objects larger than one box, but combining boxes will always use a whole box each time you combine, even if the thing you're storing is just a tiny fraction bigger than a box.

Allocation unit size is the equivalent of the size of those boxes. 
The bigger the boxes are, the less you can fit in the storage locker, and the smaller they are, the more you can fit in the same area.

So now you might think the best option is to have as small boxes as possible and just combine them as needed, and if you're only going to store a lot of small things, it probably is.
However, if you have some larger items as well, finding the empty boxes between all the others as well as combining boxes to fit the items is slower than having bigger boxes and less to search through

But if boxes are to large, you waste a lot of potential storage space if you also store several small things, so there isn't a specific sweet spot, it all depends on the size and amount of things you want to store

</details>

The "Default" setting for allocation unit size (A.U.S) when formatting to exfat varies depending on the size of the drivesize:

| Drivesize  | A.U.S.|
| :--------- | :---- | 
| 7MB - 256MB| 4KB   |
|256MB - 32GB| 32KB  |
|32GB - 256TB| 128KB |

If allocation unit size is set to 4kb, the smallest "data chunk" is 4kb.
Files smaller than 4kb will use minimum 4kb each.
Files larger than 4kb will use minimum 8kb each, and files over that uses 12kb etc.

If the allocation unit size is set to 128kb, the smallest "data chunk" is 128kb.

So as an example, let's use 2000 files at 150kb each. 
At a allocation unit size of 4kb, you need 38 "data chunks" of 4kb and size on disk is 304mb

At allocation unit size 32kb, you need 5 "data chunks" of 32kb and size on disk is 320mb

At allocation unit size 128kb, you need only 2 "data chunks" of 128kb ending up wasting 85% or 106kb *per* file, resulting in a size on disk of 500mb, or 180mb of wasted space compared to 32kb allocation unit size

So the smallest possible allocation unit size is the best, right?
Normally no, but it depends; a very small allocation unit size can impact the read/write performance as there are a lot more "data chunks" to handle.

Larger allocation unit sizes means less "data chunks" to handle, and therefore faster read/write times, but set it too large, you might end up with wasting hundreds of megabytes and even gigabytes of storage space.

> [!TIP]
> You can check the drive properties in windows for the real size of all the files vs what size on disk they actuslly use.
> if the difference is high, You might be able to gain extra space by reformatting the card with a lower allocation unit size.




***


## Tips:

### Sorting .PRG romfiles into folders

<details>
  <summary>Expand:</summary>

The Analogue Pocket appears to truncate directories containing more than 1500 files. 

To remedy this, copy the code below into notepad, and save it as a .bat file or rename it in explorer if it still has a .txt extention.
(you may have to turn off hiding filetype extentions in your windows explorer settings) 

> [!NOTE]
> There is an alternative code that will do the same as the batch code below and will also extract the correct files from OneLoad64-Games-Collection-v5.7z
> you can find that code [located HERE](https://github.com/markus-zzz/myc64-pocket?tab=readme-ov-file#user-prgs)

> [!NOTE]
> This batch file will create a folder for each number (0-9) and letter (A-Z) and then automatically move **all** files (even itself) from the same folder you run it from into their respective subfolders based on the first character of the filenames.

```
@echo off
MD A B C D E F G H I J K L M N O P Q R S T U V W X Y Z 0 1 2 3 4 5 6 7 8 9

@ECHO ON

SET Letters=(A,B,C,D,E,F,G,H,I,J,K,L,M,N,O,P,Q,R,S,T,U,V,W,X,Y,Z)
SET Numbers=(0,1,2,3,4,5,6,7,8,9)
SET SourceDir=%cd%
SET DestLetterDir=%cd%\
SET DestNumDir=%cd%\#

FOR %%A IN %Letters% DO MOVE "%SourceDir%\%%~A*.*" "%DestLetterDir%\%%~A\"
FOR %%B IN %Numbers% DO MOVE "%SourceDir%\%%~B*.*" "%DestNumDir%\"
GOTO EOF
```

Put the newly created bat file in the same folder as the PRG files and run it as administrator.

>[!CAUTION]
> This code does not distinguish between filetypes, so make sure you run it in a folder that *only* has the files you want to sort into folders. 

>[TIP]
> You can use this to sort other files as well, for example romfiles for other cores.

</details>

***


## Important Information

> [!IMPORTANT]
> This core is still in Beta, so not every game will work, and you might experience graphical and audible glitches and/or errors with some game due to some things not being fully implemented in the core yet.
>
> Check the [Wiki](https://github.com/markus-zzz/myc64-pocket/wiki/Working-PRGs) for a list of tested and confirmed working PRGs.
> 
> The list is very sparse at the moment, so do consider adding to it.



