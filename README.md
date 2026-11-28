
# \\  Cana Mod Manager    \\  (Beta 1.0.0 Hiiiii papaa!)
In-game mod manager for Family Time. Manage your mods directly from the pause menu, validate manifests automatically, and debug issues with an integrated log viewer



 1. \\   Features    \\
-    In-game UI: Access via the new "Mods" button in the pause menu

-    Validation: Manifests are checked automatically. Broken mods disabled to prevent crashes

-    Toggle ON/OFF: Enable or disable mods with a click

-    Mod types: Supports DLLs, texture replacements, and data overrides (texts/numbers - Beta feature)

-    Already existing mods(Native): Automatically detects and manages .dll files in BepInEx/plugins/

-    Auto-restart: Applies changes and restarts the game automatically (Windows and Linux/Proton)

-    Debug panel: Built-in log viewer (Game + BepInEx log) with filters to quickly spot errors

-    Custom mascot: "Cana" appears in the UI and can be replaced with your own PNG (hey! do you hate Cana so much that you don't want to see me anymo? >.< )



2. \\      Installation & Folder Structure     \\
-    Install BepInEx

-    Put everything from the "Cana ModManager" folder inside the game folder (merge files and folders)

-    Mods go into BepInEx/plugins/Mods/. The manager creates the folder automatically


Folder structure:
 ```
BepInEx/plugins/
├── FamilyTimeMods.dll
├── Mods/                            Mods with manifest
│   ├── config.json                  Auto-generated (do not edit)
│   ├── MyMod/
│   │   ├── manifest.json            Required
│   │   ├── data.json                Optional (text/number overrides)
│   │   ├── Textures/                Optional (PNG replacements)
│   │   └── MyMod.dll                Optional (custom DLL)
│   └── AnotherMod/
└── NativeMod.dll                    Loose BepInEx DLL (no manifest)
 ```


3. \\      Manifest (manifest.json)       \\

Place a manifest.json inside your mod folder:
 ```
{
  "id": "com.author.modname",
  "name": "My Mod",
  "version": "1.0.0",
  "author": "Author",
  "description": "I LOVE CANA <3",
  "priority": 10,
  "dll": false,
  "textures": false,
  "data": false
}
id: Required and unique (no special characters)

priority: Higher wins texture conflicts (range: -100 to 100)

dll / textures / data: Set to true to activate specific features (Isn't creating and discovering new things fun? I think soooo!!! you too?? Yes! no? tell me Tell me TELL MEEE!!)
 ```


4. \\      Validation Rules        \\
   
The manager automatically checks manifests
 ```
Errors (Auto-disables the mod):
|
├── Missing or empty id
|
├── Duplicate id
|
├── dll: true but no .dll found in the folder
|
└── data: true but missing or malformed data.json

Warnings (Mod loads, but flagged):
|
├── Missing name, version, or author
|
├── priority out of range
|
└── textures: true but Textures/ folder is missing or empty
 ```
Mods with errors will show a X and can be inspected in the Debug --> MOD section



5. \\      Texture Overrides       \\
   
-    Set "textures": true in manifest.json

-    Create a Textures/ folder

-    Add PNGs named exactly as the in-game texture (e.g., wolf_girl_GAT.png)

-    You can find the exact names of textures inside files like "resources.assets" inside the /FamilyTime_Data folder

-    Note: Texture names are case-sensitive on Linux. Conflicts are resolved by priority



6. \\       Data Overrides (data.json)       \\
   
Set "data": true and provide a data.json file

Replace Text:
 ```
[
  {
    "type": "text_replace",
    "find": "Original text",        (Beta feature - not yet properly tested)
    "replace": "New text"
  }
]
 ```

Override Numbers:
 ```
[
  {
    "type": "number_override",
    "target": "GAT.World.gravity",      (Beta feature - not yet properly tested)
    "value": "-9.81"
  }
]
 ```


7. \\      Restarting & Watchdog (Linux)       \\
   
-    Windows: Double-click launch.bat to launch the game. This is your main launcher, it starts the game and handles automatic restarts. Do not launch FamilyTime.exe directly if you want the "Reload" button to work.

-    Linux/Proton: Requires the included watchdog.sh to be running (launched via launch.sh). It monitors restart_request.txt to restart the game
 ```
    -Steam settings: 
                    go to library (steam)-> add a game-> non steam game-> browse-> find and select FamilyTime.exe-> right-click on the newly added game (in the list on the left side)-> properties->

                    (make sure you have selected proton experimental in the compatibility tab)-> shortcut-> launch options->
            
                    edit and paste this command: WINEDLLOVERRIDES="winhttp=n,b" /YOUR/PATH/TO/launch.sh %command%

(ma braiin, meeelting...)
 ```


8. \\      Debug Panel        \\

Accessible from Mods → Debug. Use the Prev / Next buttons to navigate:

-    INFO: Environment stats and paths

-    MOD: Detailed list of loaded mods, their types, and validation status

-    ACTIONS: Rescan mods, reload/reset config, or open the mods folder

-    TEST: Force STOP or RESTART the game via the watchdog

-    LOG: View Game and BepInEx logs. Use G (General) and E (Errors) to filter



9. \\      Customizing the Mascot      \\

-    Cana is embedded in the DLL, but you can replace her (you won't do it, will you papa?):

-    Create BepInEx/plugins/Mods/ModsMenuArt/Textures/

-    Add a transparent cana.png (vertical orientation works best)

-    The game will prioritize your custom PNG over the embedded one



10. \\      Limitations        \\
    
-    No automatic mod downloading

-    No hot-reloading of DLLs (requires a restart)

-    No mod dependency resolution (coming soon)

-    Linux/Win auto-restart requires the watchdog/bat script to be active



11.    I will later change the GUI to read better and make it clearer, for every bug or suggestion you have, please contact me <3 

(Cana love papa!)


