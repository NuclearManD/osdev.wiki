#OSD - the CNOS program compiler

OSD stands for operating system development and was originally designed to make assembly programs for custom CPUs. It was adapted to make OSD for making the kernel, which failed due to a lack of core asm functions. Now a module (I will explain later) has been added to access the CNOS kernel. This module helps you make programs for the operating system.
##code
in order to code the operating system you must understand modules, basic programming concepts, and the syntax. It currently supports functions, basic if statements (= and !=), Strings, pointers, variables, inline assembly, and a few more small things. I made a readme for the programming language so I will copy most of that.
###commands

####importing modules

import (module)

this command imports a file module from the imports directory. it will use 3 of
the files in the directory. use to add functions. modules are at the end.
example:

`import kern`

####functions
func (function name)"()"
	
  commands

this declares a function in your code. you must have one named main. 
example for the main function (does not compile because no imports):

    func main()
      String hi="hello, world!"
      print*hi
      return

to call a function with args use an asterisk (*) then the string WITHOUT spaces
####miscellaneous functions 
- halt

halt the execution of your code.
example:

`halt`

- in (var)

get the next char in a string and put it in var. use the following function to select a string. This is very good for getting every char in a string using a loop.
example:

    String misc="troll"
    byte char=0
    load misc
    in char

- load (string)

select the string for the in function. see previous example.

- return

return from a jump as if it were only a call
example:
    N return_func()
    func return_func()
      return 

- N (function)

jump to instead of calling a function. if the functon hasn't a return, it will go to the next function down from the one called. example is above.

- bits (bits)

select the number of bits to compile for. just like nasm syntax.

- if (var) (= or !=) (value) (function)

if var (is/isnt) equal to value execute function. pretty simple. note: does not
call function but jumps to it, meaning it WILL NOT RETURN without a return
statement.
example:

    if foo=28 bail
    func bail()
      String p="goodbye cruel world..."
      print*p

- ASM("(assembly)")

execute raw nasm assembly. you cannot use variable names here.
example:

    ASM("mov [26],32")

###syntax

####variables

to declare a variable use the following syntax:

(type) (name)[= (value)]

example for a string:

	String example="Hello World!"

example for a byte:

	byte max=255

to modify an existing variable do the following:

	(name)=(value)

for example I could take the variable max I created and do this:

	max=0

#####pointers

to make a pointer use the type point and select a
value of the location of the variable to be stored. to make this less cryptic I
will give you another example. You want to store a value P in locatio 0xB8960.
you would make a pointer and initialize it as 0xB8960, then set it to P. once a
pointers location has been set, it cannot be changed.
example for the pointer I described:

    point ex=0xB8960
    ex=7

that puts 7 in the stack location 0xB8960

###types
for types there are int, String, byte, and point.

I will not explain pointers for I would repeat myself. 
ints are 2 bytes and go to 65,535. bytes are one byte and go to 255.

Strings are constant and store a c string. they cannot be easily modified once created.

###modules

there are 4 modules but only 3 working ones. they are BIOS, Boot, Kern, and Mode.
Mode is incomplete and does not work.

####boot

Boot makes your file bootable as long as its compiled state WITHOUT Boot is less
than 510 bytes.

####bios

BIOS adds a few functions like print and waitkey for real mode.

####kern

Kern and BIOS are not compatable because Kern shares the same function names,
but instead uses the CNOS kernel. It is useful for making programs for cnos.

###a basic example using the cnos kernel

    import kern
    func main()
      String hello="hello, world!"
      String anykey="any key for more room."
      print*hello
      print*anykey
      waitkey
      eject
      cls
      return

this prints the 2 strings, waits for a key, ejects the disk drive, then clears the screen and exits.