#Configuration File

Below is a complete example configuration file with default values. These are the values that SockBot will use if no override value is provided.

```
---
username: username
password: passwordpassword
notifications: true
verbose: true
timestamp: true
datestamp: false
processActed: false
TL1Cooldown: 36000000
modules: 
    Summoner:
        enabled: false
admin:
    owner: accalia,
    ignore:
        - blakeyrat
        - PaulaBean
    modules:
        Placeholder:
            enabled: false
errors:
    - 'A series of error messages'
```

## The Options:

- [username](#username)
- [password](#password)
- [notifications](#notifications)
- [verbose](#verbose)
- [timestamp](#timestamp)
- [datestamp](#datestamp)
- [processActed](#processActed)
- [TL1Cooldown](#TL1Cooldown)
- [modules ](#modules )
- [modules.Summoner](#modules.Summoner)
- [admin](#admin)
- [admin.owner](#admin.owner)
- [admin.ignore](#admin.ignore)
- [admin.modules](#admin.modules)
- [admin.modules.Placeholder](#admin.modules.Placeholder)
- [errors](#errors)


<a name="username">
##username
The username the bot should log in as

<a name="password">
##password
the password for the account the bot operates on

<a name="notifications">
##notifications
If `truthy`, poll `/notifications.json`. It is useful to turn this off if you are using the bot to automate part of a real account

<a name="verbose">
##verbose
If `truthy` be more verbose in logging. Triggers logging the `Polling for X` messages.

<a name="timestamp">
##timestamp
If `truthy` use the UTC time as a prefix to log messages. Is overridden by `datestamp`

<a name="datestamp">
##datestamp
If `truthy` use the UTC date/time as a prefix to log messages. Overrides `timestamp`

<a name="processActed">
##processActed
If `truthy` process messages with the type of "acted". Because certain activities generate lots of these messages and most of the bot modules do not care about these messages this is disabled by default.

<a name="TL1Cooldown">
##TL1Cooldown
Cooldown time (in ms) for interactions with users at Trust Level 1. Default value is 10 minutes. This is a global interaction limit to prevent bot abuse.

<a name="modules ">
##modules 
A list of module configurations for modules in the sock_modules folder

<a name="modules.Summoner">
##modules.Summoner
This is a configuration section for the Summoner module. The presense of this section alone does not enable the module. This section must have a key named `enabled` that has a truthy vlaue in order to enable the module. Other keys and their meaning are defined by the individual module.

<a name="admin">
##admin
This is a section for administrative configuration. 

<a name="admin.owner">
##admin.owner
Sets the case sensitive username of the owenr of the bot. the owner is promoted to Virtual Trust Level 9 for trust level checks within the bot, regardless of the actual trust level of the owener

<a name="admin.ignore">
##admin.ignore
A list of case sensitive usernames that the bot will ignore. Ignored users are:

- Demoted to trust level 0 within the bot
- Notifications from ignored users will be ignored
- Notifications generated within a topic that where the OP is ignored will also be ignored regardless of who generated the notification

<a name="admin.modules">
##admin.modules
A list of module configurations for modules in the admin_modules folder. The use of this section is deprecated with the relase of the new commands functionality. 

<a name="admin.modules.Placeholder">
##admin.modules.Placeholder
This is a configuration section for the nonexistant Placeholder admin module. Valid keys for this section are defined by the individual admin modules.

<a name="errors">
##errors
A list of error messages used internally by the bot. Most of the default list consists of geek humour and What.thedailywtf.com-isms. When modules encounter error conditions they will generally pick a message from this collection at random