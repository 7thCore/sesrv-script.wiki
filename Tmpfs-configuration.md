This is optional. You can skip this and the script will use it's default values (tmpfs being disabled).

-------------------------

# Using the script

Run the script with root privliges and follow the instructions:

```
sudo sesrv install_tmpfs
```

-------------------------

# Manual

To create a ramdisk manually you need to get the user id of the sesrv user:

```
id -u sesrv
```

Add the following to your fstab with the user id:

```
/etc/fstab
```

```
tmpfs				   /srv/sesrv/tmpfs		tmpfs		   rw,size=8G,uid=<user-id>,mode=0777	0 0
```

The size value is for the size of your tmpfs/ramdisk. 8G is for 8 gigabytes.

Change the value in the script configuration file to 1:

```
/srv/sesrv/config/sesrv-script.conf
```

```
script_tmpfs=1
```

Reload user services:

```
sesrv reload_services
```

-------------------------
