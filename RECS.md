Whether you use RODOS or not (and you should!) you have at your disposal a set of
powerful commands in the ROM Extended Command System (RECS for short). These varied
commands extend the operating system to provide flexible control over the printer,
screen, RAM and ROMs. These commands include printer buffer, ROM command aliasing,
ROM priority shuffling, individual ocommand priority changes, text screen dumps,
redirection of screen output to printer or file or both!

No longer will 464 owners have to struggle with assigning string variables for ROM
commands. SHIFT & FUNCTION-ENTER puts you straight into the superb Command Line
Interpreter. 

For example on the 464, renaming a file can be a tiresome prospect:

```
n$="newfile"
o$="oldfile"
|REN,@n$,@o$
```

But in the CLI....
```
SHIFT & FUNCTION-ENTER (1 press to enter the CLI)
REN newfile oldfile
```
Ever had this problem?
```
10 input a$
20 IF a$="CAT" THEN CAT
30 IF a$="TAPE" THEN |TAPE
40 IF a$="DISC" THEN |DISC
50 IF a$="A" THEN |DRIVE,"A"
60 etc.
9999 GOTO 10
```

Why not use the |DO command of RECS:
```
10 input a$
20 |DO,a$
```
(Plus the RECS version can take parameters!)

With RECS you can make more of your machine!

## RECS Commands
The same conventions are used as for RODOS:

NAME

- name of command

SYNOPSIS

- command usage with parameters

DESCRIPTION 

- what it does

See Also

- other related commands

FILENAME
- These are names up to 16 characters long. If a full stop is
used the name is split into 12 characters, '.' and a 4
character extension.

PATH
- A prefix of sub-directories, showing the path to the required
file or directory.

DIRECTORY
- A directory name has the same format as a file name.

WILDCARD
- A wildcard filename will match the FIRST matching entry only
(unless otherwise specified). All filenames may include
wildcards unless the entry is being created on the disc.

Also: 
* Holding SHIFT and pressing CAPS LOCK will do a SHIFT LOCK.
* Holding SHIFT and CONTROL will pause any screen output.

If a disc with a program called DISC is present in drive "A" or “B". RECS will
automatically run it at switch on or reset (unless SPACE is pressed during the
reset, or any key is pressed in the first few seconds).

[[Category:RECS]]