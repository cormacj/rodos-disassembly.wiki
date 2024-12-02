## NAME

`FORMAT` - Format a disk

## SYNOPSIS

`|FORMAT,type`

`|FORMAT,type,drive_number`

`|FORMAT,type,drive_number,tracks`

`|FORMAT,type,drive_number,tracks,sides`

## DESCRIPTION

Formats a disk in one of the standard formats given by type:

> 0 - IBM (Amstrad version)

> 1 - CPM (Amstrad version)

> 2 - RODOS format

> 3 - DATA (Amstrad version)

The optional drive number is the physical drive to format (see Appendix for
drive numbers). Otherwise the default drive is assumed.

'tracks' refers to the number of tracks on the disk (1-80).

'sides' refers to the number of sides on the disk (1-2).

When formatting the silicon disc, the default number of tracks takes ALL of
the unused memory banks. If less memory is required then the number of tracks
can be calculated: each track consists of 10 sectors of 512 bytes each, i.e.
each track requires 5K.

NOTE: Printer buffer must be set before formatting the silicon disc if to be
used in the extra Ram, so that the silicon disc can take all the memory UP-TO
the printer buffer. without any memory clash.9

## TECHNICAL INFO

When the type is 0,1 or 3 (i.e. normal formats) only 40 tracks should be used
(numbered 0-39), The AMSDOS system assumes this number, and can only access
side 0. RODOS allows for any number of tracks 1-255, and can use both sides.
All four formats use sectors of 512 bytes, but RODOS has 10/20 sectors per
track [numbered #81-#8A (single sided) or #81-#94 (double sided)], where CPM
and DATA formats have 9 [i.e. numbered #41-#49(CPM format) or #C1-#C9 (Data
format), and IBM has 8 (numbered #01-#08)].

(See appendix C for information layout on the disc.)

The sectors are numbered from #81 to #8a on side one of a disc, and #8B to #94
on side two of the disc. Tracks are numbered 0-39 on a 40 track disc, and 0-79
on an 80 track disc.

Please note that with RODOS, a disc can be formatted to any number of tracks
(1 to 255) and NO checks are made that the disc actually has this number. Note
also that most disc drives actually allow up to 2 or 3 more tracks than they
specify, ie 42 tracks on a 40 track disc, or 82 tracks on an 80 track disc.

`|FORMAT,2,0` formats 40 tracks (0-39), on one side (sectors #81 to #8A) [200k]

`|FORMAT,2,1,82,2` formats 82 tracks (0-79), on two sides (sectors from #81 to
#8a on side one, and #8F to #94 on side two) [820k]