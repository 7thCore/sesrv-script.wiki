This is optional. You can skip this and the script will use it's default values (SteamCMD integration being disabled).

You can run this function again to reconfigure, enable or disable SteamCMD integration.

-------------------------

# Using the script

Login to the sesrv user, run the script and follow the instructions:

```
sesrv-script install_steam
```

-------------------------

# Manual

Run SteamCMD at least once with the sesrv user.

```
steamcmd +login anonymous +quit
```

Create the following file and add these lines to it based on your desired configuration (1 is true, 0 is false):

```
/srv/sesrv/config/sesrv-steam.conf
```

```
steamcmd_beta_branch=0
steamcmd_beta_branch_name=none
```

You can download the game with SteamCMD by executing the following command:

```
steamcmd +@sSteamCmdForcePlatformType windows +force_install_dir /srv/sesrv/server/drive_c/Games/SpaceEngineersDedicated +login anonymous +app_update 298740 validate +quit
```

-------------------------
