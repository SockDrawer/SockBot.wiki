# Readify
## Version 0.12.0

Read All the Things!

## Interaction
No direct user interaction.

Once per day at a randomized time of day This module scans the entire forum for posts that are older than `readWait` milisceconds and marks them read.

## Example Configuration
```
---
username: username
password: password
modules: 
    Summoner:
      enabled: false
      readWait: 259200000
```

## Configuration Options
Key         | Value Type | Accepted Values   | Default Value |  Description
------------|------------|-------------------|---------------|----
enabled     | boolean    | True/False        | false         | If true enable the module
readWait    | number     | Positive Integer  | 2.592E8       | Number of milliseconds that a post must exist for before being marked read by this module. Default value is 3 days

## Notes
- This module currently has a bug where topics will not be marked entered. This prevents bots from advancing past TL2 without admin intervention.