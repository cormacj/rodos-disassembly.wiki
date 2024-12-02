## NAME

RANDOM - declare a random access file

## SYNOPSIS 

`|RANDOM`

## DESCRIPTION

Opens a currently open INPUT file for writing. Any output to the file (ie
print #9) will overwrite part of the existing file (or add to the end).
CLOSEOUT will return the file to an input file, and write any changes out to
disc. CLOSEIN will write any changes to the disc and close the buffer.

For example:

```
10 OPENIN "datafile"
20 |RANDOM
30 INPUT "record number ";rec%
40 |POINT,rec%*7
50 INPUT#9,d$:PRINT "old data ":d$
60 INPUT "new data":n$
70 IF LEN(n$)>5 THEN 60
80 IF LEN(n$)<5 THEN n$=n$+" ":GOTO 80
90 |POINT,rec%*7
100 PRINT#9,n$
110 GOTO 30
```

This will allow changes in the middle of a file with entries made up of up to 5
characters in length (total length of 7 including CR and LF).

See Also: [|POINT](POINT), [|BGET](BPUT-BGET), [|BGET](BPUT-BGET)