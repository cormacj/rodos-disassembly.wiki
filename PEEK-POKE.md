## NAME

`PEEK` - Peeks a byte from memory.

`POKE` - Pokes a byte into memory.

## SYNOPSIS 
```
|PEEK,bank,address,@integer_variable
|POKE bank,address,integer
```

## DESCRIPTION

PEEK peeks the contents of the memory location given by 'address' and 'bank',
and places it in the 'integer variable'.

POKE pokes the value of 'integer' into the memory location given by 'address'
and 'bank'. The address in both commands is the address within the bank (0000
- 3FFF).

This is useful only for the 6128 or for 464/664 with extra memory.

[[Category:RECS]]