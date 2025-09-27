### Member Commands
As the name suggest these type of commands can be used in members. \
**Syntax:** \
`"key": "#<command_name>:param(s)"` \
The result of the command is going to be replaced with the string.

### Key Commands
As the name suggest these type of commands can be used in keys. \
The word 'key' again comes from the JSON format, the equivalent in GameMaker would be member. \
**Syntax:** \
`"#<command_name>:key": { ...params... }`
> [!IMPORTANT]
> Its important to know that key commands are not a part of the resolved key.\
> In fact: `"#some_command:some_name": { ... }` is going to be resolved as \
> `"some_name": { ... }`

### Commands can be batched!
It is possible to batch commands when needed like this: \
Member Commands: `"key": "#first#second#third:param(s)"` \
Key Commands: `"#first#second#third:key": { ... }` \
These commands will be executed in order using the result of the previous command if available. \
Find a usecase here.

### And Member Commands can be piped too!
It is possible to pipe commands when needed like this: \
`"key": "#first:param(s)|#second:param(s)|#third:param(s)"` \
These commands will be executed in order useing the result of the previous command if available. \
Use see pipeing work very similar to batching with the exception that every command can have its own param(s). \
Find a usecase here.
> [!NOTE]
> It is not possible to pipe Key Commands.
