# Game-Specific Commands for Spyro: A Hero's Tail
## Preface
For every game Eurocom developed, many commands in the scripting language had to be tailor-made for the specific things the game's designer might want to do. A separate version of the language and compiler had to be made for every project, and Spyro: A Hero's Tail is no exception. For example, a developer might want to remove a lock-pick from the player's inventory, or they might want to check what character you're playing as.

Most basics of the syntax like control flow, using variables etc. is identical to the first EngineX-game, Sphinx and the Cursed Mummy. The original documentation for the gamescript language in that game can be read [here](https://sphinxandthecursedmummy.fandom.com/wiki/Sphinx_Scripting_Language).

This page aims to document everything that is specific to Spyro: A Hero's Tail. However, we don't have the documentation for this version of the language, and thus for anything game-specific we'll have to sort of "guess" the syntax for each command. The compiled bytecode has an ID and four slots for data for each instruction. The ID determines what part of the interpreter's code is executed, and the four slots are for data passed on from the script, like parameters to a command call.

From this, the Trigger Inspector tool generates what each line of code <i>might</i> have looked like. It has a list of instruction ID's and code to create a text string that might resemble what that instruction was before compiling. A large help in creating the decompiler were the debug symbols found in both the final release and the [August 3rd 2004 prototype](https://hiddenpalace.org/Spyro:_A_Hero%27s_Tail_(Aug_3,_2004_prototype)), which is a month before the final game, but nontheless is a huge help thanks to its incredibly comprehensive debug symbols. Using these, we can make educated guesses as to what the commands would've looked like. Like, if an instruction with ID 0x94 makes the interpreter call a function named `BASICcmd_GotoMap` while passing the value in data slot 4, we can probably make the educated guess that the command's syntax goes something like `GOTOMAP <hashcode>`. You can read about hashcodes [here](https://sphinxandthecursedmummy.fandom.com/wiki/EngineX#Hashcodes), by the way.

## Commands
If there's a command you see in the tool you want to see the functionality of, open the "Raw Bytecode" tab in the script viewer, find the line with the command on it, then find the entry here that has that instruction's ID.

