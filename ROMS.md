## NAME

ROMS - ROM priority.

## SYNOPSIS 

`|ROMS`

`|ROMS,rom_number [,rom_number]...`

`|ROMS,rom_number [,rom_number]...,"start up string"`

## DESCRIPTION
This command "Turns On" the given ROMS. The normal ROM priorities are
overidden by the ordering given in the list of ROM numbers. Any ROMS in
sockets that are not in the given list are turned off.

`|ROMS` on its own disables all ROMS except CPM ROM (if in socket 7).

NOTE: |ROMS restarts the current language and any program is lost.

|ROMS with a start up string will cause the start up string to be typed after
the reset. For example: `|ROMS,2,3,"F"+chr$(13)` will type "F" and press return after resetting the
machine and initialising Roms 2 and 3.

464 USERS!: RECS allows 15 ROMS to be used (numbers 0 to 14). When the 464 is
initialised ROMS 14-8 are initialised before RODOS.

See Also: [|ZAP](ZAP), [|HELP](HELP)

[[Category:RECS]]