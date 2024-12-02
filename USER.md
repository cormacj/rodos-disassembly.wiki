## NAME

`USER` - Sets user number.

## SYNOPSIS

`|USER,number`

`|USER`

## DESCRIPTION

As CPM USER command (see Amsdos Manual - CPM)

Note: RODOS supports user numbers 0-65535, Amsdos only 0-15. While RODOS
displays all files in a directory, Amsdos only displays those owned by the
correct user.

User numbers entered by `|USER` have &ff00 added to them, so only numbers 0 to
255 can be entered.

(other user ID's are reserved for further expansion & logins)

The user number entered is logically added with &0F and passed to the CPM `|USER`.

`|USER` without a number is equivalent to `|USER,0`