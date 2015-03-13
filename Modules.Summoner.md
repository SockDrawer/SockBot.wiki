# Summoner Module
## Version 1.1.0

Allow Summoning of bot to play in certain threads

## Interaction

## Example Configuration
```
---
username: username
password: password
modules: 
    Summoner:
      enabled: false
      autoTimeout: 60000
      probability: 1
      messages: 
        - @%__username__% has summoned me, and so I appear.
        - Yes master %__name__%, I shall appear as summoned.
        - Yes mistress %__name__%, I shall appear as summoned.
```

## Configuration Options

Key         | Value Type | Accepted Values         | Default Value |  Description
------------|------------|-------------------------|---------------|----
enabled     | boolean    | True/False              | false         | If true enable the module
autoTimeout | number     | Positive Integers       | 6.0E5         | Number of milliseconds to mute a topic after posting in it (to prevent spam abuse)
probability | number     | Percentage              | 1.0           | Percent chance of responding to summons
messages    | string[]   | strings w/ replacements | *See Notes*   | List of canned messaged to randomly reply with when summoned.
