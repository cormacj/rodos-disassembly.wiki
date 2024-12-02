## NAME

`FS` - Filing System.
## SYNOPSIS

`|FS`

## DESCRIPTION
Adds the option of using a filing system specified in front of a file name while still in a different filing system (eg. Tape).
For example:
```
|TAPE
|FS
LOAD "-disc-game"
```
will load game from disc while remaining in the tape filing system.

Note: This is automatically done by `|DISC` or `|DISK`, but not `|TAPE`, etc.

See Also: [|DISC](DISC-or-DISK), [|DISK](DISC-or-DISK)

[[Category:RECS]]