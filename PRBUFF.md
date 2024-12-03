## NAME

PRBUFF - Sets up a printer buffer.

## SYNOPSIS

`|PRBUFF`

`|PRBUFF,bank`

`|PRBUFF,start,end`

`|PRBUFF,start,end,bank`

## DESCRIPTION

This command sets up a printer buffer which allows printing without holding up
the computer. A listing can be sent to the printer, then while it is being
printed you can work on something else.

`|PRBUFF` on its own creates a default printer buffer which is 16K (one 16K
bank).

NOTE: If formatting a silicon disc, PRBUFF should be done first, otherwise the
silicon disc will take all the RAM.

When only one number is specified, it is taken as the memory bank number to be
used as the print buffer (the whole 16K bank is used).

When two parameters are specified, these are taken as the start and end
addresses of the printer buffer in normal RAM (464/664 use).

When three parameters are specified, the addresses given by 'start' and 'end'
are taken to be addresses within the given bank.

Note: Addresses greater than #3FFF (16383) overlap into the next bank.

I.e. `|PRBUFF,0.65535,1` will set up a 64k printer buffer on the 6128.
For example:
```
10 MEMORY 33000
20 |PRBUFF,33000,40000
```

See Also: [|PRINT](PRINT), [|TDUMP](TDUMP)