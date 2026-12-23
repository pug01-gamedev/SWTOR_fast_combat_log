# SWTOR_fast_combat_log
Fix for faster output to combat log

Place the dxgi.dll in the game folder inside: \swtor\retailclient

Start the game and once at the character selection screen press Cntrl+~
That is hold in the Control key and press the tilda key.

A new command window will pop down from the top.  You can hide it by pressing the tilda key again.
/help - will list the available commands.
/fast_combat_log on
This will turn the fast 100ms flushes on.  It will also remember it and be persistent between game restarts.
/fast_combat_log status
Provides the status of the log flushing tool.

The latest version of the dll is located here.  You only need the dxgi.dll for this to work.
[https://github.com/pug01-gamedev/SWTOR_fast_combat_log/releases/tag/v1.1.0.232](https://github.com/pug01-gamedev/SWTOR_fast_combat_log/releases/tag/v1.1.0.232)

The UI is built on the ImGUI, and 11 fonts are included. 
This built-in performance meter: /perf
This performance meter would calculate skip frames as well.
