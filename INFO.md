## NAME

INFO - File information.

## SYNOPSIS

`|INFO,"filename"`

`|INFO`

`|INFO,"filename" ,@t%,@S%, &L%, x%`

Where:

> t% = type

> S% = start

> L% = length

> x% = execute address

## DESCRIPTION

Gives information on files in the form:

name type load_address + size x execute_address

Where:

name = filename

type = one of the following special characters:

> `$` - unprotected BASIC file.

> `%` - protected BASIC file.

> `*` - ASCII file.

> `&` - Binary file

load_address = load address in hex

\+ size = size (in bytes)

x execute_address = execute address (in hex)

If no filename is specified, all files will be used. If followed by 4 variable addresses, it puts info on the file into these variables.

See Also: [|DIR](DIR), [|CAT](CAT), [|DUMP](DUMP), [|LIST](LIST)