## NAME
`TITLE`

## SYNOPSIS

`|TITLE,“name"`

`|TITLE`

## DESCRIPTION

This sets a disk title/label on the disk (RODOS format only).

The name can be up to 16 characters and include control characters.

For example, `|TITLE,"Games Disk"` or `|TITLE,chr$(12)+"Fancy Dir"`

If no name is given, one is asked for. If the name is "" then the title is set
to all spaces.

See Also: [|FORMAT](FORMAT)