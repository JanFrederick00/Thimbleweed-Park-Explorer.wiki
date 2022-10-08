Useful patches for RtMI go here!

### EnableDebugCommandLineOptions.dinkypatch:
Enables the following command line options:
- --testertron=<roomname> (the room names should be obvious from the pack files) - Guybrush will walk around and interact with everything
- --jumptron - guybrush will jump from room to room
- --soaktron - like jumptron, the game is interactable.
- --checkreachable - guybrush will rapidly walk around everywhere to test the nav meshes.

When selecting "quit" in the menu, the test will restart.
To actually quit the game, use the window's close button, then select "Quit"

This works by essentially bypassing all the checks for the debug mode.
```
{
	"title": "Enable debug command line options",
	"author": "JanFrederick",
	"description": "Re-activates the debug command-line options --testertron=roomname, --jumptron, --checkreachable and --soaktron. Also adds a Log message on startup stating that the game's files have been modified.",
	"function_patches": [
		{
			"script": "Boot.dinky",
			"function": "main",
			"patches": [	
				{
					"type": "add_local",
					"index": 150,
					"value": 1,
					"valuetype": "int",
				},
				{
					"type": "replace_instruction",
					"index": 216,
					"value": "POP",
					"old_value": "JUMP_TOPTRUE 7",
				},	
				{
					"type": "replace_instruction",
					"index": 217,
					"value": "JUMP 105"
				},	
				{
					"type": "replace_instruction",
					"index": 323,
					"value": "PUSH_CONST 150",
					"old_value": "PUSH_GLOBAL 83"
				},
				{ 
					"type": "add_local",
					"value": "This game's scripts have been modified.",
					"index": 151
				},	
				{
					"type": "insert_instructions",
					"index": 0,
					"value": "PUSH_CONST 15 \nPUSH_CONST 151\n PUSH_VAR 17\n CALL 2"
				}
			]
		}
	]	
}
```
