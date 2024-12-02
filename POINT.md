## NAME

`POINT` - move file pointer

## SYNOPSIS

`|POINT,position_number`

`|POINT ,number ,@integer_variable`

## DESCRIPTION

Moves the current read position in a file (and the write position if random
access).

If `|POINT,1,@a%` is used, a% will return the current place in the file - This can
be used after `|POINT,65535` to get the length of a file.

For example:
```
10 OPENIN "datafile"
20 |POINT,20
30 a%=0: |BGET,@a%
40 PRINT "The 20th byte of the file is ";a%
```

If the position number is past the end of the file, the read/write position
will move to the file end. This can be used to move to the end of a file - and
by using `|RANDOM` add extra things to it.

For example: 
```
10 OPENIN "datafile"
20 |POINT,65535: REM **past the end of the file**
30 |RANDOM
40 PRINT#9,"add this data"
50 CLOSEIN
```
Note: This will only work with RODOS format discs.

See Also: [|RANDOM](RANDOM), [|BGET](BPUT-BGET), [|BGET](BPUT-BGET)