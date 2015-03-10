#writing programs for cnos
first you must choose a language, assembly or OSD. some things are common for both so continue reading.

##common kernel functions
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
 -        jmp end      ; 0027h  kernel 1