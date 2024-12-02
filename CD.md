## NAME
`CD` - Change Directory.

## SYNOPSIS
`|CD,directory_name`

## DESCRIPTION

Sets the current working directory to the given directory. The name may
contain a list of sub-directories separated by a slash (known as a path). All
names must be directories, not files.

Eg. `|CD,"/games/space"` sets the current directory to sub-directory space which
is in games which is in the root directory '/'.
Directory names may also be given in 'relative terms' i.e. relation to the
current directory.

Eg. `|CD,"letters"` sets the current directory to letters which is then the
current directory. It is therefore possible to step down easily through the
branches of the sub-directories.

A special directory name `'..'` means the 'parent' directory
(the directory above this one).

Eg. `|CD,".."` will set the current directory to the one above.
(you cannot go above / (root)).

|CD,"../stuff"` translates to: 'move up 1 to parent, then go into stuff'

All references to files will assume the file is in the current directory
unless a directory path is specified in the filename.

If no directory_name is given, RODOS will change to a default directory which
is the directory and drive last changed to with
`|DRIVE` or `|A`, `|B` or `|C`

Example:

`|CD`

`|CD,"B:/tmp"`