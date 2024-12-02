# ROM Installation

_This manual covers RODOS versions 2.15 and above_

Please refer to the instructions for your ROM board for installation.

RODOS may be installed in any socket with higher priority than CPM (if present), i.e.
1,2,3,4,5 or 6; it must be a 16K socket.

Note :
1.  Holding down the D key while the ROMS are initialised will stop RODOS from
initialising - if for any reason it needs to be disabled. (Not 464's)
2. Holding down the R key while the ROM is initialised will reset all internal
settings which are normally preserved through a reset.
3. Holding down the SPACE bar will stop auto-boot.
(Typing anything will also stop auto-boot on V2.15 and above )

## Using RODOS and RECS

RODOS and RECS bar commands:
```
A
ACCESS
BPUT
C
COPY
DIR
DISK.IN
DISK.OUT
ERA
ERADIR
INFO
LIST
MKDIR
MOTOR.OFF
POINT
PRINT
RM
RMDIR
TDUMP
TITLE
ALIAS
CAT
DISC
DO
EXEC
LOAD
MOTOR.ON
PRBUFF
RODOS.OFF
USER
ASKRAM
CD
DISC.IN
DRIVE
FORMAT
LINK
OPT
RANDOM
ROMS
WRITESECT
B
CLI
DISK.OUT
DUMP
FS
LS
PEEK
READSECT
SAVE
ZAP
BGET
CLS
DISK
EB
HELP
MD
POKE
REN
SPOOL
```
All RODOS and RECS commands are accessed by placing a bar '|' in front of the
command, eg. |DIR

Numbers 0-9 can be placed between the bar and the command (no spaces). This number is the ROM number (found using the !HELP command) to which you want the command to go.

This allows you to send commands to ROMs which would normally be intercepted by ROMs with higher priorities.

Example: You have a Utility ROM in socket 6 and RODOS in socket 5. The Utility ROM
has a command `|PRINT` which you wish to use, but RODOS has also got a `|PRINT` command
and has a higher priority (lower socket No.) and therefore the RODOS !PRINT will
always be chosen. If the command `|6PRINT` is given, then the Utility ROMs `|PRINT` will
be selected (it is ROM number 6). 

Further modifications of ROM priorities are
possible with RECS by using alias.

Example : `|ALIAS,"HELP","5HELP"`
This sets `|HELP` to do `|HELP` on ROM 5, regardless of any other ROM priorities.
See Also: `|ALIAS`