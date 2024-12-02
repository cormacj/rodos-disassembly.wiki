RODOS is fully compatible with Amsdos. Normal BASIC command words such as LOAD, SAVE,
OPENIN etc. use RODOS. RODOS will work with Amsdos formatted disks as per normal use
(RODOS is transparent to the Amsdos disk user), although many of the features of
RODOS, such as directories will not be available while using Amsdos formatted disks.
Disks formatted under RODOS open up a whole range of features normally found on only
larger, more expensive machines. Plus the added bonus of faster access and more
efficient use of disk space.

## Directories
A directory is a group of files on a disk. Under Amsdos a disk may be split into
'user' sections, which are separate directories. These are somewhat awkward to use
and impossible to structure in any way.

RODOS gives a fully structured hierarchical directory with directories and their sub-
directories. Each directory has a name, in much the same way as a file. The main
directory is called the root directory and has a special name '/'. This corresponds
to the one and only directory you have when you do a {DIR on an Amsdos disk. In
RODOS, you may create further directories (sub-directories) in the main directories.
Consider a disk of BASIC games. There are many types of game on the disk and they are
mixed together in storage order when doing a |DIR.

![image](https://github.com/user-attachments/assets/65374a5c-208b-440d-9338-63488548de27)

(The RW indicates the file is a read/write file.)

It is unclear which games are adventures, strategy or arcade style.

With RODOS command MKDIR you can create three sub-directories: arcade, adventure, and
strategy and place the games in the appropriate ones.

Doing a |DIR (under RODOS) you get

![image](https://github.com/user-attachments/assets/cfc3fb7c-1c13-4df9-b97b-4c0994b5956f)

You can now use the |DIR command in a new way, to look at the contents of these sub-
directories.

`|DIR,"/strategy/"`

Gives us:

![image](https://github.com/user-attachments/assets/6efc2d33-2d4c-44a3-8e23-6290b8231db6)

You can also load files by prefixing their names with the directory path (a path leads through all sub-directories to the file).

`LOAD "/strategy/oxo"`

If you intend spending a lot of time looking at files in a directory we can 'move
into' the directory, making it your current directory:

`|CD,"/strategy"`

(or `|CD,"strategy"` if default directory is already root).

Files can now be loaded or saved in this directory without needing a path prefix.

To move back to the root directory you can use one of two methods:

`|CD,"/"` will set the current directory to root.
`|CD,".."` will set the current directory to the one above this one
(you are assumed to go 'down' when entering a directory).