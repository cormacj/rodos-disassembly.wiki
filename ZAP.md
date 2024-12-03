## NAME

ZAP - Disables ROMs

## SYNOPSIS 

`|ZAP`

`|ZAP,rom_number [,rom number]`

`|ZAP,rom_number,...,"startup"`

## DESCRIPTION

This disables the ROMs in the given list. All other ROMs are enabled in normal
priority order.

`|ZAP` on its own disables all ROMS.

NOTE: `|ZAP` restarts the current language.

`|ZAP` with "startup" will cause "startup" to be typed at reset. For example:

`|ZAP,3,"RUN"+CHR$(34)+"PROG"+CHR$(13)` will disable Rom 3 and run a program
called PROG.

See Also: [|RODOS.OFF](RODOS.OFF), [|ROMS](ROMS), [|HELP](HELP)