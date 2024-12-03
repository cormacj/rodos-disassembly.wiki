## NAME

SAVE - Save a block of memory.

## SYNOPSIS 

`|SAVE,filename,start,length`

`|SAVE,filename,bank`

`|SAVE,filename,bank,start,length`

## DESCRIPTION

The first alternative saves a variable size block of memory to disk.

filename = name of file to save.

start = start address in memory (0 to 65535).

length = number of bytes to save (0 to 65535).

The second form specifies a bank number (16K memory block) to save and is
useful on a 6128 or on an expanded 464 or 664.

Valid bank numbers are:

0 - first 64K bank (4000-7FFF)

1 - second 64K bank 1.

2 - second 64K bank 2.

3 - second 64K bank 3

4 - second 64K bank 4

5+ - further RAM expansions

[[Category:RECS]]]
