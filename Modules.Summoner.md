# Summoner
## Version 1.1.0
### `sock_modules/sumon.js`

Allow Summoning of bot to play in certain threads

<a name="interaction"></a>
## Interaction
When mentioned the bot will select a message to reply with at random. After posting the bot will refuse to reply in the same thread for `autoTimeout` milliseconds.

<a name="example"></a>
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

<a name="options"></a>
## Configuration Options

Key         | Value Type | Accepted Values         | Default Value |  Description
------------|------------|-------------------------|---------------|----
enabled     | boolean    | True/False              | false         | If true enable the module
autoTimeout | number     | Positive Integers       | 6.0E5         | Number of milliseconds to mute a topic after posting in it (to prevent spam abuse)
probability | number     | Percentage              | 1.0           | Percent chance of responding to summons
messages    | string[]   | strings w/ replacements | *See [Notes](#notes)*   | List of canned messaged to randomly reply with when summoned.

<a name="notes"></a>
## Notes

- Messages can contain replacement sequences that will customize the reply. The syntax is as follows: `%__KEY__%` where `KEY` is the name of a value on the post JSON object. Only top-level keys are supported at this time.
