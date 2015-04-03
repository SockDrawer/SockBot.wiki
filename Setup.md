# SockBot Setup

1. [Get Host](#host)
2. [Get Source](#source)
3. [Get Dependencies](#dependencies)
4. [Configure](#configure)
5. [Run](#run)
6. **Enjoy!**

<a name="host"></a>
##Get Host

SockBot is developed and tested using NodeJS v0.10.33 on Ubuntu 14.04 Server x86_64. However, with the exception of the Backup Admin module, all modules and dependencies are developed to be platform agnostic and should run on any platform that supports NodeJS and NPM.

As SockBot does not daemonize itself it is recommended to use upstart or systemd to manage the bot. Alternatively a terminal multiplexer like Screen or Tmux may be used to run the bot.

<a name="source"></a>
##Get Source

This step is easy! Just clone the repository, or download a zip and extract it somewhere.

<a name="dependencies"></a>
##Get Dependencies

All dependencies for SockBot are contained in `package.json` so NPM has all the information required to install the dependencies for you.

Run `npm install` in the root folder of the repository. That's the one that `SockBot.json` is in.

some modules have optional dependencies. If you do not want to install the optional dependencies run `npm install --no-optional` instead.

<a name="configure"></a>
##Configure

SockBot configuration is controlled by a YAML file that is read by SockBot on startup. For information on all the available options and what they mean see [Configuration File](ConfigurationFile). A minimal configuration file enabling the Summoner module is produced below:

```
---
username: sockpuppet
password: iAmASockPuppet
modules:
  Summoner:
    enabled: true
```

After ccrafting the configuration file you are ready to start the bot.

<a name="run"></a>
##Run

To start the bot run the following command: `node SockBot.js Configuration_File.yml`

This will start the bot, but not detach from your terminal. To run the bot as a service the following example upstart script can be used:

```
description "SockBot"
start on runlevel [2345]
stop on runlevel [^2345]

console log
chdir /home/user/SockBot
setuid user
setgid user

respawn
respawn limit 20 5

exec su user -c "node SockBot.js Config.yml"

```

Note: In the default Ubuntu Node.js installation, the default command to run Node.js is `nodejs`, not `node`. If you're on Ubuntu, replace as needed

//TODO: make an example systemd script too.