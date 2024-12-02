## NAME

`MD` or `MKDIR` - Make directory.

## SYNOPSIS

`|MKDIR,"directory"`

`|MKDIR`

`|MD, "directory"`

`|MD`

## DESCRIPTION

`|MD` is a short version of `|MKDIR`.

Creates a new sub-directory with the given name.

Eg. `|MKDIR,"project"` creates the sub-directory 'project' in the current
directory.

The name may include the path name.

Eg. `|MKDIR,"project/old"` will create a sub-directory 'old' in the sub-
directory 'project' which is in the current directory.

NOTE: Both MKDIR and MD will only work on disks using the RODOS format. if no
name is given, one will be asked for.

See Also: [|CD](CD), [|ERADIR](ERADIR)