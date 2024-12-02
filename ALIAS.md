## NAME

`ALIAS` - Define new command name as old
(with optional parameters)

## SYNOPSIS 

`|ALIAS,new_command_name,old_command_name`

`|ALIAS`

## DESCRIPTION

The new_command_name will be translated to the old_command_name before it is
processed. This allows customisation of ANY bar commands to be anything you
want. For example:
```
|ALIAS,"H","HELP 7"
|ALIAS,"DEL","ERA TEMP"
```
lets you use `|H` instead of `|HELP,7` and |DEL instead of |ERA,"TEMP"

If used without parameters, the command will display all the new command names
together with their actual names and parameters.

The new_command_name must not be identical to the old_command_name; you must
not ALIAS a command to be itself. If you wish to do this,use the ROM_number
prefix:

`|ALIAS,"DIR","7DIR *.BAS"`

Parameters may be referred to as @1 to @9

`|ALIAS,"DIRECTORY","DIR @1"`

Parameters are NOT checked by RODOS

[[Category:RECS]]