## NAME

`REN` - Rename a file (or group of files).

## SYNOPSIS

`|REN,new_filename,old_filename`

## DESCRIPTION

Renames a file. Directory paths can be used on the old_filename

Wildcard filenames will match ALL occurrences in the current directory.
For example, `|REN, "* BAK","*.BIN"` will rename ALL occurrences of files ending
with .BIN and change them to .BAK.

Note : Wildcards CANNOT be used with REN on AMSDOS discs.

See Also: [|DIR](DIR), [|ERA](ERA,-RM)