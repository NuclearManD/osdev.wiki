#writing programs for cnos
first you must choose a language, assembly or OSD. some things are common for both so continue reading.

##common kernel functions
name     : location
print    ; 0003h  scrn   1
cursor   ; 0006h  scrn   1
cls      ; 0009h  scrn   1
waitkey  ; 000Ch  kernel 1
tone     ; 000Fh  kernel 1
run      ; 0012h  fs     1
open     ; 0015h  fs     1
        jmp read     ; 0018h  fs     1
        ;jmp create   ; 001Bh  fs    x
        jmp sstart   ; 001Bh  ser    0
        jmp sin      ; 001Eh  ser    0
        jmp sout     ; 0021h  ser    0
        jmp eject    ; 0024h  fs     1
        jmp end      ; 0027h  kernel 1