## NAME

WRITESECT - Write a physical sector.

## SYNOPSIS 

`|WRITESECT,address,drive_number,track,sector`

## DESCRIPTION

This powerful command allows direct writing to physical sectors on a disk. As
with Readsect, other format disks can be written to.

Address = memory location of a 512 byte buffer containing the data to be
written.

drive_number = physical drive number (appendix A)

track = physical track (0-160)

sector = physical sector number (+256 for the other side)

_**WARNING: This command can destroy file information and directories and as a result**_
_**make normal use of the disk impossible. Use with care!**_

See Also: [|READSECT](READSECT), [|OPT](OPT)

[[Category:RECS]]