## NAME

ASKRAM - Amount of available RAM.
## SYNOPSIS

`|ASKRAM.@integer_variable`

`|ASKRAM,number,@integer_variable`

## DESCRIPTION

Sets the integer variable to the number of available Kbytes.

For example:
```
10 a%=0
20 |ASKRAM,@a%
30 PRINT "there is ";a%;"k available"
```

Alternatively, If ASKRAM is followed by number 1, the variable is set to the
number of 16K banks.

Note: This Ram count is of extra Ram, and does not include the normal 64K.
(i.e. it would normally give 0 on a 464/664 and 4 on a 6128)

See Also: [|PRBUFF](PRBUFF), [|FORMAT](FORMAT)

[[Category:RECS]]