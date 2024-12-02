## NAME

`EXEC` - Execute a batch command file.

## SYNOPSIS
```
|EXEC,"filename"
|EXEC
```

## DESCRIPTION
This loads and executes an ASCII file as a series of bar commands.

Any line in the file starting with a bar character are passed to CLI
(see [|CLI](CLI,-DO)). 

Lines without a bar at the start are sent to the screen.

Here is a simple example of a startup command file:
```
|CLS
|PRBUFF
|ALIAS,H,HELP
Setting up Silicon Disc
|FORMAT,2,8
|DRIVE,"A",8
|A
Working in Silicon disc (drive A).
Set-up Done!
```

Note: If any of the Bar commands open a file for input, such as |List, the
EXEC will stop. This is because there is only one file input channel, which
would have just been closed.

It is useful to [|ALIAS](ALIAS) a bar command to `|EXEC` a particular file. For example: 

`|ALIAS,"S","EXEC startup-file"`

Any parameters given on the alias could be picked out in the exec file as @1
to @9.

See Also: [|CLI](CLI,-DO)

[[Category:RECS]]