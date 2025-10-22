# basic commands
these are just basic commands that dont fit into a ""package"" (commands that serve the same purposes)
## help
displays each command and whatever arguments they accept if any

## filehelp
displays all file extensions and how they are used within the OS

## specs
displays your current version, build name (build name is slightly defunct), and connected drivers

## config
allows you to configure your operating system. currently only asks how many drivers you have connected. although this information is only used in specs, im planning to add some safeguards to stop you from accidentally bricking the system by running cd 4 with 3 drives connected.

## dir
displays all files in the current directory. sadly lf3x doesnt support directories but im hoping theyll add them soon.

## clear
clears the terminal

## cd (drive number)
sets the current drive to the specified driver number

## su (rootpassword)
logs the user into the root account. you can just type su to exit it. the root password is available at the top of the source code. please remember logging in as root bypasses ALL system restrictions. YOU ARE ABLE TO DEGRADE YOUR SYSTEM VERY EASILY

## debug
enables a debug mode intended for inio devs. displays all errors in the command prompt.

## fontsize (font size)
sets font size to the number given in font size

# file suite
this is the package of commands to manage files (dir doesnt count dont question me)
## mkfile (filename)
creates a file with the specified filename. an extension is REQUIRED. .txt is for text files, .exe is for lua executables, .rsm is for inio rossembly, .hdql is for high level database querying language, .min is for minio (macro inio courtesy to lw_vm for the name) files, and .sys is for system files dont touch them.

## readfile (filename)
prints the contents of the specified filename in the terminal

## editfile (filename)
enters the user into the built in text editor for the specified filename

## loadfile (filename)
loads the specified file by its extension. for example it prints .txt files and loadstring()s .exe files. .rsm, .hdql, and .min are currently nonfunctional.

## rmfile (filename)
removes the specified file from both filememory and the drive.

## filesize (filename)
fetches the size of the specified file in bytes.

# rfd package
rfd is short for referenced, since most of the rfd system works through a reference of urls.

## rfdlist
lists all rfd packages you are able to install

## rfdinstall (package name)
installs the specified package onto your system

## urlinstall (url, filename)
installs code from a github RAW link into a file the user has specified. if the specified file doesnt exist, it will create its own.



