## NAME

CLI - Command Line Interpreter.

## SYNOPSIS 
```
|CLI
|CLI,"command_string"
|DO
|DO,"command_string"
```

## DESCRIPTION

Without a string parameter, a bar prompt will be given. Bar commands can be
entered without being preceded by bar and will be executed.

Entering a blank line will exit the CLI. While in the CLI, parameters may have
either a comma or a space as a separator.

Numeric values can be entered in hex preceded by a hash or an ampersand.

Strings (without spaces) may be entered without quotes (provided the first
character is not a numeric. hash or ampersand).

Example:
```
10 REM basic program
20 PRINT "Enter bar commands:"
30 |CLI : REM user terminates with a blank line
40 PRINT "Continuing"
```

A string parameter must hold a valid bar command. The bar command will be
executed once (returns to Basic). For example:

```
10 a$="DIR"
20 INPUT b$
30 c$=a$ + b$
40 |DO,@c$
```

See Also: [|HELP](HELP)

[[Category:RECS]]