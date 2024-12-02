## NAME

`OPT` - Sets options.
## SYNOPSIS 

`|OPT,option_number,value`

## DESCRIPTION
This powerful command allows you to set several RODOS defaults:

1,n - loading messages (on/off)

2,n- case sensitivity on file names (on/off)

3,n- cassette loading messages {(on/off)

4,n - overwrite file. n=0, 1 or 2
* 0 - ask
* 1 - erase (overwrite)
* 2 - create backup

5.n - disk read error retry count (default=16)

6,n - disk error messages (on/off)

7,nn - motor on time in 1/50 sec. (default=11 sec)

8,nn - motor off time in 1/50 sec. (default=7 sec)

9,n - drive tracking speed in ms. (default=12)

10.n - head load delay in ms. (default=1)

11,n - head unload delay in ms. (default=1)

12,nn - extra external disk drives port number

13,n - enables 40 track disk to be read on 80 track drive in double step (on/off)

14,n - head settle time in ms (default 15)

Values:

n = single byte value (0-255)

nn = double byte value (0-65535)

on = 255

off= 0

[[Category:RECS]]