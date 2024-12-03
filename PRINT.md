## NAME
PRINT - Screen output redirection.

## SYNOPSIS
```
|PRINT,n
|PRINT
```

## DESCRIPTION

Sets normal screen output according to n, where n is the sum of the following:

+1 - screen output to current open file.

+2 - screen output to printer.

+4 - screen echo disabled.

These values can be added together in any combination. For example:
```
|PRINT,2
CAT
```
gives a hard copy of the files on the disk or tape.
```
|PRINT,6:REM 2+4 = All screen output to printer.
```
`|PRINT` on its own is the equivalent of `|PRINT,0` - i.e. it resets screen output
to its normal state.

See Also: [|PRBUFF](PRBUFF), [|TDUMP](TDUMP), [|SPOOL](SPOOL)

[[Category:RECS]]