# World and config files

The easiest way to do this is to just generate them locally and copy them over to the server, this can be done by using the dedicated server tool on your windows box, the tool is located in

`[Steam install directory]\steamapps\common\SpaceEngineers\Tools\DedicatedServer\SpaceEngineersDedicated.exe`

Select the Default profile, set up the world, save the config and start to generate the world. After that shutdown the server.

The files will be stored in

`C:\Users\<username>\AppData\Roaming\SpaceEngineersDedicated\Default\`

Copy the files with the `Saves` folder to the following directory on your Linux box (if you didn't use the default user name at the begining of the script installation procedure change sesrv to the user you specified. The script now has multi instance support (defaut instance is 01)

`/srv/sesrv/server/drive_c/users/sesrv/Application\ Data/SpaceEngineersDedicated/01`

-------------------------

# Essential world tweaks

You'll have to change the `<LoadWorld>` tag in `SpaceEngineers-Dedicated.cfg` so it point to the correct directory.

If the Save folder is located in

`/sesrv/sesrv/server/drive_c/users/sesrv/Application\ Data/SpaceEngineersDedicated/01/Saves/Star System`

the `<LoadWorld>` tag must look like this, where `{username}` is the same as `$(whoami)`

`<LoadWorld>C:\Users\sesrv\Application Data\SpaceEngineersDedicated\01\Saves\Star System</LoadWorld>` 

You still need to use windows paths and backshlashes in the `SpaceEngineers-Dedicated.cfg` file.

You have to edit each server instance's configuration the same way.

That should be it.

-------------------------