A command track may contain one or more commands. Each commands has a music time value which indicates when it should be executed, a command type and some parameters.

### Command types
- Groove command: sets the current performance's groove level
- Fill command: instructs the system to play a fill pattern
- Intro command: instructs the system to play an intro pattern
- Break command: instructs the system to play a break pattern
- End command: instructs the system to play an end pattern
- "End and Intro" command: instructs the system to play an end and intro pattern

### Groove commands
Groove commands specify a groove level and a groove range. The final groove level may be chosen in an interval between `grooveLevel - trunc(grooveRange / 2)` and `grooveLevel + trun(grooveRange / 2)`