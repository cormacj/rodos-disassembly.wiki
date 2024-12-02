## NAME

ACCESS - Set file protection.

## SYNOPSIS

`|ACCESS,"filename",mode_number`

## DESCRIPTION

(RODOS discs)
Changes read and write modes on the given files to mode_number where mode
number is the sum of:

* 1 - Read Permission
* 2 - Write Permission
* 4 - Execute only
* 8 - Read Permission (other users)
* 16 - Write Permission (other users)
* 32 - Execute only (other users)

Note: 
With 4 and 32, Read Permission should also be given (1 or 8).

Read/Write permissions are shown as "R" or "W" during a DIR or CAT.

Execute protect is shown as "X" allowing a program to be loaded or run, but
not listed or dumped. If set on a basic program saved with " P" on the end,
it allows it to be run only. Also note that you must be the owning user in
order to change access on a file.

`|ACCESS,"myfile.bas",27` gives read & write permission to all users
(27 = 16 + 8 + 2 + 1).


`|ACCESS,"myfile*",45` gives all files starting by "myfile" Execute only.
(45 = 32 + 8 + 4 + 1).

## DESCRIPTION (AMSDOS discs)

Changes Read/Only and SYStem status of files. The mode number is:
* 0 - Normal file
* 1 - SYS (System file. not shown in the directory)
* 2 - R/O (Read Only, file cannot be erased)
* 3 - SYS and R/O

See Also: [|DIR](DIR) 

[[Category:RECS]]