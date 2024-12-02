## NAME
COPY - Copy a file

## SYNOPSIS

`|COPY,"newfile","oldfile"`

## DESCRIPTION

This command reads one file and writes it to another.

Eg. `|COPY, "-TAPE-DOCUMENT.BAK","B:PAGES"` will copy the file "PAGES" from drive B
to tape under the name of “DOCUMENT.BAK"

If a wildcard is used in the name, all the names matching the filename with
wildcards are copied, and the file name found is added to the end of the new
name. This allows across drive copying.

Eg. `|COPY,"B:","*.DOC"` or `|COPY,"-TAPE-","*"`

Note: when copying lots of files, it is recommended to use `|OPT,1,255` first, as this
will display a list of the files as it copies them.

Also, when using `|COPY`, RODOS uses memory from &8000 to &9000 as buffers, any
existing data in these areas will be lost.