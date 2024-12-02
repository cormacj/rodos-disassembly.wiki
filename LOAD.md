## NAME

`LOAD` - Load a file

## SYNOPSIS

`|LOAD."filename"`

`|LOAD, "filename",bank`

`|LOAD,"filename",start,length`

## DESCRIPTION

Given just a file name the file loads at its normal load address.

With a bank, the file name is loaded, starting at the base of the given bank.

With a start and length, the file is loaded, starting at the memory address
given by 'start'.

See Also: [|SAVE](SAVE)