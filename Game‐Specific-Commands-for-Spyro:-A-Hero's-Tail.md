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

Get the state of the objective `hash` and store it in `var` (0 = not completed, 1 = completed).

## 0x3E - Set Objective
Syntax: `SETOBJECTIVE <hash>`

Set the objective `hash` to be completed.

## 0x40 - Set Animation
Syntax: `SETANIM <hash>`

Set the NPC's animation mode to `hash`.

## 0x41 - Set Next Animation
Syntax: `SETNEXTANIM <hash>`

Queue the animation `hash` to be the next one played.

## 0x44 - Get Distance To Player
Syntax: `<var> = GETDISTANCETOPLAYER`

Get the distance to the player and store it in `var`.

## 0x45 - Turn And Face Player
Syntax: `TURNANDFACEPLAYER`

Turn toward the player. The execution of the script is paused until the NPC is done turning.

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

Print a message to the screen with the text string `hash`.

## 0x4A - Kill Message
Syntax: `KILLMESSAGE <hash>`

If a message with the text string `hash` is being shown on the screen, remove it.

## 0x4B - Talk To Player
Syntax: `TALKTOPLAYER <value>`

Set whether the NPC should be talking to the player to `value` (1 = yes, 0 = no).<br>
When set to 1, the controls will be locked, and the player will get into position to look at the NPC.

## 0x4C - Force Talk
Syntax: `FORCETALK`

Will force the player to talk to the NPC when within "context" range. Used to make an NPC automatically talk to the player without them having to press the interact button.

## 0x4D - Walk To Point
Syntax: `WALKTOPOINT <var>`

Make the NPC walk toward the path node in variable `var`.

## 0x4E - Walk To Point
Syntax: `WALKTOPOINT <value>`

Make the NPC walk toward the path node `value`.

## 0x4F - Get Distance To Path Node
Syntax: `<var1> = GETDISTANCETOPATHNODE <var2>`

Get the distance to path node in variable `var2` and put it in `var1`.

## 0x50 - Get Distance To Path Node
Syntax: `<var> = GETDISTANCETOPATHNODE <value>`

Get the distance to path node `value` and put it in `var`.

## 0x51 - Get Number Of Path Nodes
Syntax: `<var> = GETNUMBEROFPATHNODES`

Get the amount of nodes in the NPC's path and put it in `var`.