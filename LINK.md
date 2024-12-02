## NAME

LINK - Duplicate a directory entry

## SYNOPSIS

`|LINK,"path/filename"`

## DESCRIPTION

Given a filename (which does not exist in the current directory), this will
put a duplicate entry in the current directory. NOTE this is not another copy
of the file BUT THE SAME FILE in the same place on the disc, and thus not
taking up any more disc space. The link CAN be to a different drive, and if
so, the drive number 0-255 is stored in the entry: to use the file, the
original disc must be in the same place.

Erasing a linked entry will not erase the original file.

Erasing the original file will invalidate all its links.

WARNING - the new entry holds the position on the disc of the file, so if it is
deleted (from its original entry), or saved over, then the positional
information will be wrong, and the linked entry will not be valid. It is
therefore recommended to use links with care,
such as from the silicon disc to your files on your drives.

A good use for this command is to set up a silicon disc as a main working
drive, and then link in such things as a utilities directory from a normal
drive, thus giving you your utilities inside your silicon disc (like putting
one disc inside another).

Example of use

`|CD,"C:"` (switch to drive C)

`|LINK,"A:/utils/assembler"`

this puts a file entry called "assembler" on your C drive, which when loaded
will refer to your A drive file.