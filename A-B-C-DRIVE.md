## NAME:

`|DRIVE` - select current default drive

`|A` - select drive A

`|B` - select drive B

`|C` - select drive C

## SYNOPSIS:

`|DRIVE,"drive_letter"`

`|DRIVE,"drive_letter",drive_number`

`|A`

`|B`

`|C`

## DESCRIPTION

With a drive letter (in quotes - both upper or lower case) sets the given
drive as the default drive.
Eg. `|DRIVE,"B"` sets the default drive to drive B.

With an additional drive number, this command sets a 'logical' drive letter to
a 'physical' drive. i.e. the drive given by the drive number will be accessed
by the drive letter given.

Eg. `|DRIVE,"B",0` sets "B" to refer to the physical drive 0 (the built-in
drive of a 6128 or 664 - see Appendix A for a list of drive numbers, see
Appendix B for drive letter to number initial values).

Commands `|A` `|B` `|C` are shorthand versions of `|DRIVE,"drive_letter"`: they set a
current default drive (`|A` sets default drive to A etc.)
`|A`, `|B`, `|C` ignore any parameters given on V2.15 and above)
See Also: `|DIR`