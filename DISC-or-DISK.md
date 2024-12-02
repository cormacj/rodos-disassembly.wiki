## NAME

`DISC` or `DISK` - Select disk filing system for input and output (as opposed to tape etc.)

`DISC.IN` or `DISK.IN` - Select disk filing system for input (output unchanged - eg. tape for input, disk for output.)

`DISC.OUT` or `DISK.OUT` - Select disk filing system for input and output.

## SYNOPSIS

`|DISK`

`|DISK.IN`

`|DISK.OUT`

## DESCRIPTION

`|DISK` selects disk as the current filing system for input & output.

`|DISK.IN` selects disk as the filing system for input. The former filing system remains in use for output.

Eg. 

`|TAPE`

`|DISK.IN`

This sets the filing system to tape, then resets input for disk allowing input from
disk and output to tape.

`|DISK.OUT` selects disk as the filing system for output. The former filing
system remains in use for input.

Eg. 

`|TAPE`

`|DISK.OUT`

This sets the filing system to tape, then resets output for disk, allowing input
from tape and output to disk.