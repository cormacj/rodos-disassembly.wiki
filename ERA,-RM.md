## NAME

`RM` or `ERA` - Erase a file (or files if wildcard used in name).

## SYNOPSIS

`|ERA,"filename"`

`|ERA`

`|RM,"filename"`

`|RM`

## DESCRIPTION
The given file is deleted (will not delete directories).

The filename may include directory information.

Eg. `|ERA,"games/game.duf"` deletes the file 'game.duf' in the directory games.
You must have write permission on the file to do this (see Access). If no
filename is given, one is asked for.

See Also: [|ERADIR](ERADIR), [|DIR](DIR), [|CD](CD)