## NAME
`DIR` - List a directories contents.

## SYNOPSIS

`|DIR`

`|DIR,"filename"`

`|DIR,"directory/ [directory/][filename]"`

## DESCRIPTION
On its own, `|DIR` will list the files (and sub-directories) of the current
directory.

With the optional filename, it lists all the files matching the specified name.
The filename may include a directory path (see CD).

Eg. `|DIR,"letters/jimmy.doc"` lists the file 'jimmy.doc' in the sub-directory
'letters', if it exists.

`|DIR,"letters/jimmy.*"` lists all files starting with "jimmy"in the-directory
called letters.

With a directory name, it lists the files (and sub-directories) in that
directory. The last directory name must end with character '/' to show it is a
directory and not a file name.

Eg. `|DIR,"/games/adventures/"` lists files in the sub-directory 'adventures',
which is found in the sub-directory 'games'

See Also: [|CD](CD), [|CAT](CAT), [|DRIVE](A-B-C-DRIVE)