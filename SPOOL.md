## NAME

SPOOL

## SYNOPSIS 

`|SPOOL,"filename"`

`|SPOOL`

## DESCRIPTION

`|SPOOL` will close the file and reset the screen output to normal. With a
filename, `|SPOOL` opens a file with that name (for output) and sets the screen
output to printer ( see `|PRINT,2` ). Further screen output will be copied into
the file.

Note: DIR and CAT close the output file and therefore SPOOL will Not work with them.
Use |LS instead (RODOS-only)

See Also: [|PRINT](PRINT)

[[Category:RECS]]
