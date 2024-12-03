## NAME

READSECT - Read a physical sector.

## SYNOPSIS 

`|READSECT,address,drive_number,track,sector`

## DESCRIPTION

READSECT allows the direct reading of a physical sector on a disk into memory.
It enables you to read disks formatted under other operating systems such as
MSDOS. Use cautiously!

address = memory location of 512 byte buffer to hold the sector

drive_number = physical drive number (appendix A)

track = physical track (0-160)

sector = physical sector number (+256 for the other side)

See Also: [|WRITESECT](WRITESECT), [|OPT](OPT)