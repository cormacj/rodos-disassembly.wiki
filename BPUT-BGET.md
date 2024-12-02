## NAME
`|BGET` - Get a byte from an open file: to an existing
variable (integer type.)

`|BPUT` - Put a byte to the open file.

## SYNOPSIS
`|BGET,@integer_variable`

`|BPUT,character_number`

## DESCRIPTION
BGET One byte is fetched from the file and placed in the given integer variable.

Eg. |BGET,@a% The variable used must already exist and be an integer. If
a number less than zero is returned there will be an error message (such
as end of file).

BPUT Writes the given character to the open file.

Eg. |BPUT,asc("B") will put a "B" into the file.

See Also: |POINT, |RANDOM