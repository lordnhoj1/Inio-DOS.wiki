minio is a language i made mostly to automate the creation of files within inio. the name is macro + inio (courtesy to lw_vm for the name). unlike many other languages it lacks a lexer and parser making it either very unstable or very hard to work with. i plan to change this later

sorry about the code snippets being all one line i dont know how to use github wiki

# not documentation
## fun minio rules
unless you are passing an argument, use the * symbol as space (i.e. log*hello world). without the * symbol, the program will break

### commenting
to comment, place a * after your line and add whatever. you MUST and i repeat MUST MUST MUST MUST MUST fill all the arguments for a comment to work THIS DOES NOT WORK WITHOUT A LINE OF CODE it leeches off of a line

snippet:
```
memset* sets the memory what did you expect
```

### interpreter
in the inio home operating system, there is a built in minio interpreter. it will have all the features listed below. the documentation was built around the interpreter so its the most up to date

### compiler
the inio compiler (transpiler) which will soon be released on rfdservice. there are a few differences between compiler and interpreter.

**include**
include is used to add specific library to your file. right now i do not know ALL the libraries that will be included in the minio compiler, but here is one.

snippet:
```
include*memlib
memset
mem*hello world
``` 

# documentation
## memory
i love memory

### memset
should be used at the beginning and the end of the program. this clears memory so the program can easily access memory.

### memstep
takes in 1 argument. this sets which index anything written in memory should be written to. if the number passed exceeds the amount of indexes in memory, i believe it just defaults to the next highest number it can do.

code snippet:

```
memset
memstep*1* though comments do not exist, this wont be passed to the "interpreter" since the function only calls for 1 argument.
```

### mem
takes in 1 argument which is what will be stored at the selected index.

code snippet:

```
memset
memstep*1
mem*hello world* i forgot to add from... support to memory this should be fixed later
```

## file
file stuff
### new
takes in 1 argument. this argument is the name of the file to create.

code snippet:

```
memset
new*helloworld.txt
```

### enter
takes in 1 argument which is the name of the file to enter. basically, this selects a file that ALREADY EXISTS and enters it for editing.

code snippet:

```
memset
new*helloworld.txt
enter*helloworld.txt
```

### type
takes in 1 argument which is what to type in the file. this literally just adds contents. it works exactly like the built in text editor where you can type however much you want, and it wont save until you tell it to.

code snippet:

```
memset
new*log.txt
enter*log.txt
type*program ran successfully* please note how we aren't saving this yet
```

### finish
takes no arguments. saves whatever you typed in ... file to the entered file.

code snippet:

```
memset
new*log.txt
enter*log.txt
type*program ran successfully
type*finished typing
finish*this saves program ran successfully\nfinished typing to log.txt
```

## console stuff & from...
i forgot to add from... to mem command this will be fixed later
### log
takes 1 arg. prints whatever you passed into it onto the console

code snippet:

```
memset
log*Hello, world!
```

### fromMem
takes no args since this is an arg itself. this is a fake variable and represents whatever is stored in memory at memstep index

code snippet:
```
memset
memstep*1
mem*Hello, world!
log*fromMem
```

### fromRand9ID
i forgot the name of it i think its this. it generates an id-like number that is 9 digits long. serves no practical purpose

code snippet:
```
memset
log*fromRand9ID`
```
### fromInput
it could be fromUserInput but idc check the source code. it basically yields until user inputs something. after input is given, it passes that input into whatever its used in

code snippet:
```
memset
log*fromInput* input: hello --> hello
```

### fromRandGUID
generates a random GUID.

code snippet:
```
memset
log*fromRandGUID
```