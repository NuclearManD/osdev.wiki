# Welcome to the CNOS wiki!
## what is CNOS?
CNOS is an operating system written in assembly operating in Real Mode. In the future it will be working in Protected Mode and be mainly coded in c++. It has some basic functions but what makes it unique compared to other home-made operating systems is that it has its own compiler written in Python. see the [OSD](https://github.com/NuclearManD/osdev/wiki/OSD) page for more.
##software data
you can access memory to 0xFFFFF. the kernel loads at 0x2000. to get the end of the kernel use the function end (see [writing programs for cnos](https://github.com/NuclearManD/osdev/wiki/writing-programs-for-cnos)). memory 0x6000 to 0x8000 can be used to load programs. 0x8000 to 0x10000 is for files, giving a max file size for loading 8192 bytes. 