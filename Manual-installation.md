# Download the script and install it
Log in to your server with ssh and execute:

```
git clone https://github.com/7thCore/sesrv-script
```

Copy the two sesrv scripts to /usr/bin

```
cp ./sesrv-script.bash /usr/bin/sesrv-script
cp ./sesrv-commands.bash /usr/bin/sesrv-commands
```

# User and folder structure creation

Create the sesrv user

```
useradd --system -g sesrv -d /srv/sesrv/ -s /bin/bash sesrv
```

Create the folder structure for the server:

```
mkdir -p /srv/sesrv/{server,config,updates,backups,logs,tmpfs}
mkdir -p /srv/sesrv/.config/systemd/user
```

# Service and timer installation

Copy all the .service and .timer files to the user directory

```
cp ./*.service /srv/sesrv/.config/systemd/user/
cp ./*.timer /srv/sesrv/.config/systemd/user/
```

# Bash profile installation and permissions configuration

Copy the bash profile to the sesrv directory

```
cp ./bash_profile /srv/sesrv/.bash_profile
```

Give file permissions to the user

```
chown -R sesrv:sesrv /srv/sesrv
```

# Configure user service

Start the user service and enable linger

```
loginctl enable-linger sesrv
systemctl start user@$(id -u sesrv).service
```

# User login and script configuration

```
sudo -i -u sesrv
isrsrv-script config_script
```

-------------------------
