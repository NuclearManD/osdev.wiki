#writing programs for cnos
first you must choose a language, assembly or OSD. some things are common for both so continue reading.

##common kernel functions
these are some functions for the kernel.
before I give you the list I will give you some notes on the functions. cls stands for clear screen. open loads a files contents into registers 8000h to 10000h. read gives you the pointer to the file data. sstart starts serial communication. sin receives a byte from the serial port. sout prints a string to the serial port. end returns a pointer to the end of the kernel, which starts at 2000h. later I will give more info on these functions. 
name     : location
 - print    : 0003h
 - cursor   : 0006h
 - cls      : 0009h
 - waitkey  : 000Ch
 - tone     : 000Fh
 - run      : 0012h 
 - open     : 0015h
 - read     ; 0018h
 - sstart   ; 001Bh
 - sin      ; 001Eh
 - sout     ; 0021h
 - eject    ; 0024h
 - end      ; 0027h