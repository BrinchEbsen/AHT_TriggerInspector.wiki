# Preface
For every game Eurocom developed, many commands in the scripting language had to be tailor-made for the specific things the game's designer might want to do. A separate version of the language and compiler had to be made for every project, and Spyro: A Hero's Tail is no exception. For example, a developer might want to remove a lock-pick from the player's inventory, or they might want to check what character you're playing as.

Most basics of the syntax like control flow, using variables etc. is identical to the first EngineX-game, Sphinx and the Cursed Mummy. The original documentation for the gamescript language in that game can be read [here](https://sphinxandthecursedmummy.fandom.com/wiki/Sphinx_Scripting_Language).

This page aims to document everything that is specific to Spyro: A Hero's Tail. However, we don't have the documentation for this version of the language, and thus for anything game-specific we'll have to sort of "guess" the syntax for each command. The compiled bytecode has an ID and four slots for data for each instruction. The ID determines what part of the interpreter's code is executed, and the four slots are for data passed on from the script, like parameters to a command call.

From this, the Trigger Inspector tool generates what each line of code <i>might</i> have looked like. It has a list of instruction ID's and code to create a text string that might resemble what that instruction was before compiling. A large help in creating the decompiler were the debug symbols found in both the final release and the [August 3rd 2004 prototype](https://hiddenpalace.org/Spyro:_A_Hero%27s_Tail_(Aug_3,_2004_prototype)), which is a month before the final game, but nontheless is a huge help thanks to its incredibly comprehensive debug symbols. Using these, we can make educated guesses as to what the commands would've looked like. Like, if an instruction with ID 0x94 makes the interpreter call a function named `BASICcmd_GotoMap` while passing the value in data slot 4, we can probably make the educated guess that the command's syntax goes something like `GOTOMAP <hash>`. You can read about hashcodes [here](https://sphinxandthecursedmummy.fandom.com/wiki/EngineX#Hashcodes), by the way.

# Commands
If there's a command you see in the tool you want to see the functionality of, open the "Raw Bytecode" tab in the script viewer, find the line with the command on it, then find the entry here that has that instruction's ID.<br>
NOTE: All distances are measured in "centimeters". The in-engine units are in meters (Spyro is about 2 meters tall), and in gamescripts they are measured in 1/100ths of these units.

## 0x3D - Get Objective
Syntax: `<var> = GETOBJECTIVE <hash>`

Get the state of the objective with hashcode `hash` and store it in `var` (0 = not completed, 1 = completed).

## 0x3E - Set Objective
Syntax: `SETOBJECTIVE <hash>`

Set the objective with hashcode `hash` to be completed.

## 0x40 - Set Animation
Syntax: `SETANIM <hash>`

Set the NPC's animation mode to `hash`.

## 0x41 - Set Next Animation
Syntax: `SETNEXTANIM <hash>`

Queue the animation with hashcode `hash` to be the next one played.

## 0x44 - Get Distance To Player
Syntax: `<var> = GETDISTANCETOPLAYER`

Get the distance to the player and store it in `var`.

## 0x45 - Turn And Face Player
Syntax: `TURNANDFACEPLAYER`

Make the NPC turn toward the player. The execution of the gamescript is paused until the NPC is done turning.

## 0x46 - Is Facing Player
Syntax: `<var> = ISFACINGPLAYER`

Put 1 into `var` if the player is within 45 degrees of the NPC's line of sight, 0 if not.

## 0x47 - Is Facing Player (Strict)
Syntax: `<var> = ISFACINGPLAYERSTRICT`

Put 1 into `var` if the player is within 22.5 degrees of the NPC's line of sight, 0 if not.

## 0x48 - Stop Moving
Syntax: `STOPMOVING`

If the NPC is moving, make them stop.

## 0x49 - Print Message
Syntax: `PRINTMESSAGE <hash>`

Print a message to the screen using the text string with hashcode `hash`.

## 0x4A - Kill Message
Syntax: `KILLMESSAGE <hash>`

If a message using the text string with hashcode `hash` is being shown on the screen, remove it.

## 0x4B - Talk To Player
Syntax: `TALKTOPLAYER <value>`

Set whether the NPC should be talking to the player to `value` (1 = yes, 0 = no).<br>
When set to 1, the controls will be locked, and the player will get into position to look at the NPC.

## 0x4C - Force Talk
Syntax: `FORCETALK`

Will force the player to talk to the NPC when within "context" range. Used to make an NPC automatically talk to the player without them having to press the interact button.

## 0x4D - Walk To Point
Syntax: `WALKTOPOINT <var>`

Make the NPC walk toward the path node `var`.

## 0x4E - Walk To Point
Syntax: `WALKTOPOINT <value>`

Make the NPC walk toward the path node `value`.

## 0x4F - Get Distance To Path Node
Syntax: `<var1> = GETDISTANCETOPATHNODE <var2>`

Get the distance to path node `var2` and put it in `var1`.

## 0x50 - Get Distance To Path Node
Syntax: `<var> = GETDISTANCETOPATHNODE <value>`

Get the distance to path node `value` and put it in `var`.

## 0x51 - Get Number Of Path Nodes
Syntax: `<var> = GETNUMBEROFPATHNODES`

Get the amount of nodes in the NPC's path and put it in `var`.

## 0x52 - Turn To Path Node
Syntax: `TURNTOPATHNODE <var>`

Make the NPC turn toward the path node `var`. The execution of the gamescript is paused until the NPC is done turning.

## 0x53 - Turn To Path Node
Syntax: `TURNTOPATHNODE <value>`

Make the NPC turn toward the path node `value`. The execution of the gamescript is paused until the NPC is done turning.

## 0x55 - Talk Indicator
Syntax: `TALKINDICATOR <value>`

Set the talking indicator (floating button icon) to be visible (`value` = 1) or invisible (`value` = 0).

## 0x56 - Cut-Sequence
Syntax: `CUTSEQUENCE <var/hash>`

Play the cutscene with hashcode `hash` or the hashcode in `var`. The execution of the gamescript is paused until the cutscene is done playing.

## 0x57 - Store Camera (No Functionality)
Syntax: `CAMERASTORE`

There is no code tied to this command in the interpreter.

## 0x58 - Restore Camera
Syntax: `CAMERARESTORE`

Put the camera in its default mode of following behind the player.

## 0x59 - Camera Mode Script Path
Syntax: `CAMERAMODESCRIPTPATH <hash>`

Fix the camera to the path with hashcode `hash`.

## 0x5A - Lock Controls
Syntax: `LOCKCONTROLS <value>`

Set whether the player's controls should be locked (`value` = 1) or unlocked (`value` = 0).

## 0x5B - Activate Task
Syntax: `ACTIVATETASK <hash>`

Set the task with hashcode `hash` to be visible in the task list.

## 0x5C - Achieve Task
Syntax: `ACHIEVETASK <hash>`

Set the task with hashcode `hash` to be completed in the task list.

## 0x5E - Is Restart Point Set
Syntax: `<var> = ISRESTARTPOINTSET <hash>`

Get whether the restart point with hashcode `hash` is set to be where the player will respawn at.

## 0x5F - Is Restart Point Visited
Syntax: `<var> = ISRESTARTPOINTVISITED <hash>`

Get whether the restart point with hashcode `hash` has been set before.

## 0x60 - Set Restart Point
Syntax: `SETRESTARTPOINT <hash>`

Set the restart point with hashcode `hash` to be where the player will respawn at.

## 0x61 - Wait Until Animation Can Change
Syntax: `WAITFORCANCHANGEANIM`

Pause execution of the gamescript until the NPC can change its animation.

## 0x62 - React
Syntax: `REACT <value>`

Set whether the NPC should react to the player (`value` = 1) or not (`value` = 0).<br>
When set to 1, if the player is over 7 meters away, the NPC will do a "react" animation. If within those 7 meters, they will simply be in their "alert" animation.

## 0x63 - Send Message
Syntax: `SENDMESSAGE <ref> <value>`

Send the message `value` to linked trigger `ref`.

## 0x64 - Send Message To All
Syntax: `SENDTOALL <value>`

Send the message `value` to all linked triggers.

## 0x65 - Head Tracking
Syntax: `HEADTRACKING <value>`

Set whether the NPC should turn its head to look at the player (`value` = 1) or not (`value` = 0).

## 0x66 - Talking Camera
Syntax: `TALKCAMERA <value>`

Set up the camera to frame the player and NPC talking. `value` is the distance from the camera to the characters.

## 0x67 - Hero-To-Talk Distance
Syntax: `HEROTOTALKDIST <value>`

Set the distance in front of the NPC that the player will walk to when talking to `value`.

## 0x68 - Stop
Syntax: `STOP`

Suspends all code for this object, essentially making it cease to exist.

<sub><i>Note: The function that is called from the interpreter when this command is run is called "BASICcmd_Suicide". I didn't like this name, so "STOP" was chosen for the syntax instead.</i></sub>

## 0x69 - Start Sound
Syntax: `STARTSOUND <hash>`

Start playing an SFX with the hashcode `hash`.

## 0x6A - Play Script
Syntax: `PLAYSCRIPT`

Play the script defined within the Monitor object.

## 0x6B - Pause Script
Syntax: `PAUSESCRIPT`

Pause the script defined within the Monitor object.

## 0x6C - Resume Script
Syntax: `RESUMESCRIPT`

Resume the script defined within the Monitor object.

## 0x6D - Kill Script
Syntax: `KILLSCRIPT`

Stop playing the script defined within the Monitor object.

## 0x6E - Set File Hash
Syntax: `SETFILEHASH <hash>`

Set the file hashcode referenced by this gamescript to `hash`.

## 0x6F - Yes/No Box
Syntax: `YESNOBOX <var/hash>`

Open a Yes/No dialogue box, with the prompt text from the hashcode `hash` or the hashcode in the variable `var`.<br>
The execution of the gamescript is paused until the dialogue box is closed. Afterwards, the result of the prompt will be put in the `YESNO` variable - 0 if "No" was chosen and 1 if "Yes" was chosen.

## 0x70 - Hero To Linked Point
Syntax: `HEROTOLINKEDPOINT <ref>`

Make the player automatically walk toward the linked trigger `ref`.

## 0x71 - Set Blend Depth
Syntax: `SETBLENDDEPTH <value>`

Set the animation blending depth to `value`.

## 0x72 - Hero To Path
Syntax: `HEROTOPATH <hash>`

Make the player walk along the path with the hashcode `hash`.

## 0x73 - Enable Entity
Syntax: `ENABLEENTITY <hash>`

Make the entity with hashcode `hash` visible.

## 0x74 - Disable Entity
Syntax: `DISABLEENTITY <hash>`

Make the entity with hashcode `hash` invisible.

## 0x75 - Change Hero
Syntax: `CHANGEHERO <value>`

Turn the player into the character with ID `value`.<br>
The possible characters are:
1. Spyro
2. Hunter
3. Sparx
4. Blink
5. Sgt. Byrd
6. Ball Gadget
7. Ember
8. Flame

## 0x76 - Visibility
Syntax: `VISIBILITY <value>`

Set the NPC to be visible (`value` = 1) or not (`value` = 0).

## 0x77 - Put Hero Here
Syntax: `PUTHEROHERE`

Warp player to be at the same position and rotation as this object.

## 0x78 - Clear Objective
Syntax: `CLEAROBJECTIVE <hash>`

Set the objective with hashcode `hash` to be uncompleted.

## 0x79 - Give Gems To Hero
Syntax: `GIVEGEMSTOHERO <value>`

Add `value` gems to the player's gem count.

## 0x7A - Take Gems From Hero
Syntax: `TAKEGEMSFROMHERO <value>`

Subtract `value` gems from the player's gem count.

## 0x7b - How Many Gems
Syntax: `<var> = HOWMANYGEMS`

Take the player's gem count and put it in `var`.

## 0x7C - Give Dragon Egg To Hero
Syntax: `GIVEEGGTOHERO <value>`

Add `value` dragon eggs to the player's dragon egg count.

## 0x7D - Take Dragon Eggs From Hero
Syntax: `TAKEEGGFROMHERO <value>`

Subtract `value` dragon eggs from the player's dragon egg count.

## 0x7E - How Many Dragon Eggs
Syntax: `<var> = HOWMANYEGGS`

Take the player's dragon egg count and put it in `var`.

## 0x7F - Give Light Gems To Hero
Syntax: `GIVELIGHTGEMSTOHERO <value>`

Add `value` light gems to the player's light gem count.

## 0x80 - Take Light Gems From Hero
Syntax: `TAKELIGHTGEMSFROMHERO <value>`

Subtract `value` light gems from the player's light gem count.

## 0x81 - How Many Light Gems
Syntax: `<var> = HOWMANYLIGHTGEMS`

Take the player's light gem count and put it in `var`.

## 0x82 - Visually Give Dragon Egg
Syntax: `VISUALLYGIVEDRAGONEGG <hash>`

Make a dragon egg (of type `hash`) appear overhead of the player and make it fall into them.

## 0x83 - Visually Give Light Gem
Syntax: `VISUALLYGIVELIGHTGEM`

Make a light gem appear overhead of the player and make it fall into them.

## 0x84 - Zoopoo (Miscellaneous Commands)
Syntax: `ZOOPOO <value/hash>`

This command is used for a great variety of actions depending on the `value/hash` that is passed.<br>
The name "Zoopoo" is possibly a joke name, meaning everything under this command is stuff that no developer bothered cleaning up and putting in a dedicated command - similar to how a zookeeper might not be bothered cleaning up the poo around the zoo. Cheeky.<br>
This is similar to, though much simpler than, the [Script Macro Instructions](https://sphinxandthecursedmummy.fandom.com/wiki/Sphinx_Scripting_Language#Script_Macro_Instructions) found in Sphinx and the Cursed Mummy.

Here are the values that can be passed, and what they do:<br>

* Values 0 and 1 are exclusively for triggers of type Monitor. If 1 is passed, the trigger will call the `OnDeath` procedure before suspending, and not if 0 is passed.
* The value 10 will make a progress counter appear with a Fire Imp icon, with the initial progress set to 5 out of 50. This isn't used anywhere in the game as far as I'm aware.
* Values 11 and 12 are exclusively for triggers of type NPC. If 11 is passed, the NPC will use an alternate animation for certain actions, and not if 12 is passed. I think this is only used for the Ice Princess to make her appear happy after you've finished her quest.
* The value 100 will lock the player's controls, 101 will unlock them. This is a bit unnecessary since there are already commands for this.
* The value for the hashcode `HT_ScriptEvents_SetLight` will make all the linked `MorphEnvControl` triggers activate their scripts (["script" here meaning an event-based timeline](https://sphinxandthecursedmummy.fandom.com/wiki/Glossary#Script)), which puts them into their "light" states. This seems to be used for starting the cutscenes where boss barriers get removed and the environment lightens up.

## 0x85 - Set Panel Clock Time
Syntax: `SETPANELCLOCKTIME <value>`

Set the timer on the HUD to `value` seconds.

## 0x86 - Panel Clock
Syntax: `PANELCLOCK <value>`

Set the timer on the HUD to appear and count down if `value` is 1, or to disappear and stop counting if 0.

## 0x87 - Add Panel Clock Time
Syntax: `ADDPANELCLOCKTIME <value>`

Add `value` seconds to the timer on the HUD.

## 0x88 - Subtract Panel Clock Time
Syntax: `SUBPANELCLOCKTIME <value>`

Subtract `value` seconds from the timer on the HUD.

## 0x89 - Map Placement On
Syntax: `MAPPLACEMENTON <hash>`

Turn the map placement entity with hashcode `hash` on.

## 0x8A - Map Placement Off
Syntax: `MAPPLACEMENTOFF <hash>`

Turn the map placement entity with hashcode `hash` off.

## 0x8B - Load Hero
Syntax: `LOADHERO <hash>`

Start pre-loading all data related to the character with hashcode `hash`.

## 0x8C - Unload Hero
Syntax: `UNLOADHERO <hash>`

Start unloading all data related to the character with hashcode `hash`.

## 0x8D - Is Hero Loaded
Syntax: `<var> = ISHEROLOADED <hash>`

Check whether all data related to the character with hashcode `hash` is loaded, and put the result in `var` (0 = not loaded yet, 1 = loaded).

## 0x8E - Load File
Syntax: `LOADFILE <hash>`

Start pre-loading the file with hashcode `hash`.

## 0x8F - Unload File
Syntax: `UNLOADFILE <hash>`

Start unloading the file with hashcode `hash`.

## 0x90 - Is File Loaded
Syntax: `<var> = ISFILELOADED <hash>`

Check whether the file with hashcode `hash` is loaded, and put the result in `var` (0 = not loaded yet, 1 = loaded).

## 0x91 - Game Timeout (No Functionality)
Syntax: `GAMETIMEOUT <value>`

There is no code tied to this command in the interpreter.

## 0x92 - Hero Visible
Syntax: `HEROVISIBLE <value>`

Set whether the player is visible (`value` = 1) or not (`value` = 0).

## 0x93 - Sparx Visible
Syntax: `SPARXVISIBLE <value>`

Set whether Sparx is visible (`value` = 1) or not (`value` = 0).

## 0x94 - Go To Map
Syntax: `GOTOMAP <hash>`

Unload current map and load into the map with hashcode `hash`.

## 0x95 - Sparx Chat
Syntax: `SPARXCHAT <hash>`

Put Sparx in his "chat" mode on the path with hashcode `hash`.*

<sub>* It is currently unknown exactly what this command does.</sub>

## 0x96 - Move Sparx Along Path
Syntax: `MOVESPARXALONGPATH <hash>`

Make Sparx follow the path with hashcode `hash`.*

<sub>* It is currently unknown exactly what this command does.</sub>

## 0x97 - Let's Go Shopping
Syntax: `LETSGOSHOPPING`

Starts the sequence where the player's controls lock, the camera zooms in to first-person and the shop menu opens.

## 0x98 - Map Fade Pause
Syntax: `MAPFADEPAUSE <value>`

Set whether all triggers are put into their waiting state (`value` = 1) or not (`value` = 0).*

<sub>* It is currently unknown exactly what this command does.</sub>

## 0x99 - Load Cut-Sequence Files
Syntax: `LOADCUTSEQUENCEFILES <var/hash>`

Start pre-loading all data related to the cutscene with hashcode `hash` or the hashcode stored in `var`.

## 0x9A - Unload Cut-Sequence Files
Syntax: `UNLOADCUTSEQUENCEFILES <var/hash>`

Start unloading all data related to the cutscene with hashcode `hash` or the hashcode stored in `var`.

## 0x9B - Are Cut-Sequence Files Loaded
Syntax: `<var1> = ARECUTSEQUENCEFILESLOADED <var2/hash>`

Check whether all data related to the cutscene (with hashcode `hash` or the hashcode stored in `var2`) is loaded, and put the result in `var1` (0 = not loaded yet, 1 = loaded).

## 0x9C - Restart Map
Syntax: `RESTARTMAP`

Reload the current map.

## 0x9D - Get Map State
Syntax: `<var> = GETMAPSTATE`

Get the state of the current map and put it in `var`.

## 0x9E - Is Safe To Talk (No Functionality)
Syntax: `<var> = ISSAFETOTALK`

The code run by the interpreter always returns 0 and puts it in `var`. This command seems not yet implemented.

## 0x9F - Progress Counter
Syntax: `PROGRESSCOUNTER <value>`

Puts a progress counter onto the HUD of type `value`. If `value` is 0, the progress counter is disabled.

## 0xA0 - Set Progress
Syntax: `SETPROGRESS <value>`

Set the amount of progress on the progress counter to `value`.

## 0xA1 - Set Max Progress
Syntax: `SETMAXPROGRESS <value>`

Set the upper limit on the progress counter to `value`.

## 0xA2 - Increment Progress
Syntax: `INCPROGRESS`

Increase the progress on the progress counter by 1.

## 0xA3 - Decrement Progress
Syntax: `DECPROGRESS`

Decrease the progress on the progress counter by 1.

## 0xA4 - Get Progress
Syntax: `<var> = GETPROGRESS`

Get the amount of progress on the progress counter and put it in `var`.

## 0xA5 - Give Lock-Picks To Hero
Syntax: `GIVELOCKPICKSTOHERO <value>`

Add `value` lock-picks to the player's inventory.

## 0xA6 - Take Lock-Picks From Hero
Syntax: `TAKELOCKPICKSFROMHERO <value>`

Take `value` lock-picks from the player's inventory.

## 0xA7 - How Many Lock Picks
Syntax: `<var> = HOWMANYLOCKPICKS`

Take the player's amount of lock-picks and put it in `var`.

## 0xA8 - Is There A New Shop Item
Syntax: `<var> = ISTHEREANEWSHOPITEM`

Check if there's a new item available in the shop and put it in `var` (0 = no, 1 = yes).

## 0xA9 - Cut-Sequence (With Triggers)
Syntax: `CUTSEQUENCEWITHTRIGGERS <hash>`

Play the cutscene with hashcode `hash`. The execution of the gamescript is paused until the cutscene is done playing. Triggers will not be disabled while the cutscene plays out.

## 0xAA - Reset Timer
Syntax: `RESETTIMER`

Reset the gamescript instance's amount of elapsed time back to 0.

## 0xAB - Get Elapsed Time
Syntax: `<var> = GETELAPSEDTIME`

Get the amount of elapsed time since the gamescript instance started or the `RESETTIMER` command was executed and put the result into `var`.

## 0xAC - Hero Character
Syntax: `<var> = HEROCHARACTER`

Get the current player character's hashcode and put the result into `var`.

## 0xAD - Load Map
Syntax: `LOADMAP = <hash>`

Start pre-loading all data related to the map with hashcode `hash` or the hashcode stored in `var`.

## 0xAE - Close Map
Syntax: `CLOSEMAP = <hash>`

Start unloading all data related to the map with hashcode `hash` or the hashcode stored in `var`.

## 0xAF - Is Map Loaded
Syntax: `<var> = ISMAPLOADED <hash>`

Check whether all data related to the map with hashcode `hash` is loaded, and put the result in `var1` (0 = not loaded yet, 1 = loaded).

## 0xB0 - Fade Down
Syntax: `FADEDOWN <value>`

Start fading out the screen. The speed is 1 second divided by `value`.*

<sub>* It is currently unknown exactly what this command does.</sub>

## 0xB1 - Fade Up
Syntax: `FADEUP <value>`

Start fading in the screen. The speed is 1 second divided by `value`.*

<sub>* It is currently unknown exactly what this command does.</sub>

## 0xB2 - Prevent Talking
Syntax: `PREVENTTALK <value>`

Set whether the NPC can talk to the player (`value` = 1) or not (`value` = 0).

## 0xB3 - Stall (No Functionality)
Syntax: `STALL`

There is no code tied to this command in the interpreter.

## 0xB4 - Hero Status
Syntax: `<var> = HEROSTATUS`

Get a value with various bits set depending on the status of the player and put it into `var`.<br>
The desired bit can then be extracted with the `GETBIT` command.

* Bit 0 will be set if the player's controls are locked.
* Bit 1 will be set if the player is currently doing Phil's electric node task.
* Bit 2 will be set if the player is currently in the state of automatically following a path.
* Bit 3 will be set if the method `TestSwimming` on the player class returns true, however this method always returns false.