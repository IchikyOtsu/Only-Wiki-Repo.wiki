# Basics
`ls` : List of the content of the current directory

`ls --color=no`/`ls --color=yes`/`ls --color=auto` : Colorized option 

`clear` : clear the console

# Arguments

* `-` One dash informs the system that we will pass one letter arguments.
* `--` Two dashes means that argument will contqin more than one letter.

`ls -l` means long listing format : 
* Permissions 
* Number of hard links, 1 by default
* Owner of the object, not de creator but who owns it qt this moment
* Groups : Owner belongs to the group (of users)
* Size in bytes of the file
* date and time of the last modification 
* file name

`ls -n` command. This works like `ls -l`, but it changes the user-friendly names to UIDs and GIDs.

# List all files

`ls -a` : Listing all the files of the directory and the "dotfiles" (Hidden files)

`.` means the current directory 
`..` means the parent directory