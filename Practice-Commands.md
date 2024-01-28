# Commands available in the practice mode

# General commands
`.watchme` _Moves all players to spectator mode except the player who issued the command._<br>
`.checkpoint` _Saves current position, use .tp to your last checkpoint_<br>
`.tp` _Go back to your last checkpoint._<br>
`.break` _Break all breakable stuff._<br>
`.impacts` _Toggle impacts on / off._<br>
`.settings` _Switch between user specific settings like personalized / global nade menu._<br>
`.timer` _Start/Stop timer._<br>
`.countdown 'time in seconds'` _Start countdown._<br>

# Spawn Commands
`.spawn 'id'` _Teleports to the spawn number of the current team. As in v0.9.1.0 only competitiv spawns are used._<br>
`.tspawn 'id'` _Teleports to the spawn number of the terrorist team._<br>
`.ctspawn 'id'` _Teleports to the spawn number of the counter terrorist team._<br>
`.bestspawn` _Teleports to the closest spawn of your current position._<br>
`.worstspawn` _Teleports to the worst spawn of your current position._<br>

## Bot commands
`.bot` _Spawning a bot at your current position._<br>
`.boost` _Spawning a bot at your position and teleporting yourself ontop of it._<br>
`.crouchbot` _Spawning a bot at your current position and making it crouch._ <br>
`.crouchboost` _Spawning a bot at your current position and making it crouch. Teleporting yourself on top of it._<br>
`.swapbot` _Swap your current position with the closest bot to you. After death the bot will respawn at its initial position_<br>
`.movebot` _Move the last bot you spawned to your current position._<br>
`.nobot` _Remove the bot closest to you._<br>
`.clearbots` _Kick all of your bots._<br>

## Grenade practice
`.nades` _Opening a chat menu, teleport yourself to pre-saved positions and learn grenade lineups._<br>
`.nades [id]` _If projectile with the given ID exists, you will instantly get teleported to the selected projectile snapshot_<br>
`.nades [tag]` _Show nade menu with nades containing the given tag_<br>
`.find 'name'` _Show nade menu with nades containing the provided name_<br>
`.save 'name'`_Save current position and viewing angle so other players have a easy time reproducing your lineups._<br>
`.delete [id]` _Delete last saved OR loaded nade. If id is specified, delete the nade with the specified id._<br>
`.clear` _Clear your own smokes / molotovs_<br>
`.clearall` _Clear all smokes / molotovs_<br>
`.rename 'new name'` _Renaming your last loaded or saved nade. To select a specific nade use .editnade_<br>
`.desc 'description'` _Adding specified description to the currently selected nade._<br>
`.delay'time in seconds'` _Adding delay to the currently selected nade. Nade will be delayed when using .throw_<br>
`.updatepos` _Overwrite player position for nade. Usefull for jump / runthrow grenades._<br>
`.addtag 'tag'` _Add specified tag to your current nade._<br>
`.removetag 'tag'` _Remove specified tag from your current nade._<br>
`.deletetag 'tag'` _Delete tag from ALL of your nades._<br>
`.cleartags` _Clear the current nades from all tags._<br>
`.showtags` _List all of your currently available tags._<br>
`.flash` _Save current position, as soon as you throw a flash, get teleported back to saved position._<br>
`.stop` _Stop flashing command._<br>
`.noflash` _Enable/Disable flash effect._<br>
`.last` _Go to the last position where you threw a nade form._<br>
`.back` _Go back in your nade history._<br>
`.forward` _Go forward in your nade history._<br>
`.throw 'tag'` _Throw your last projectile or if you pass a tag then throw all nades using this tag._<br>
`.throw id:<id>` _Pass id to throw the grenade using the id instantly_

## Bot Mimic
**Does currently only record movement and grenades.<br> 
Replaying is very laggy because we only teleport the bot each tick to the destination.<br> 
As soon as we find a decent way to do this it will change.**<br>
`.mimic` _Open mimic menu._<br>
`.createreplay 'set name'` _Create new replay set._<br>
`.record 'role name'` _Starts recording role._<br>
`.stoprecord` _Stops recording role. DOES NOT SAVE IT._<br>
`.storereplay` _Storing last recorded replay._<br>
`.replays` _Show all existing replays._<br>