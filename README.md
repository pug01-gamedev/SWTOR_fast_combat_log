# SWTOR_fast_combat_log
Fix for faster output to combat log

Place the dxgi.dll in the game folder inside: \swtor\retailclient

Start the game and once at the character selection screen press Cntrl+~
That is hold in the Control key and press the tilda key.

A new command window will pop down from the top.  You can hide it by pressing the tilda key again.

**/help** - Will list the available commands.

**/fast_combat_log on** - This will turn the fast 100ms flushes on.  It will also remember it and be persistent between game restarts.

**/fast_combat_log status** - Provides the status of the log flushing tool.

**/help fast_combat_log** - Provides options for making changes to the fast combat log. 

You only need the dxgi.dll for this to work.  But an MSI installer is included to place the dxgi.dll in the game folder. 
These files can be located in the release section to the right of this page. 

This works with any flavor of combat parsing. It just makes it a lot faster.  No more 3-second delays on waiting for combat timers.

The UI is built on the ImGUI, and 11 fonts are included. 
This built-in performance meter: /perf
This performance meter would calculate skip frames as well.
