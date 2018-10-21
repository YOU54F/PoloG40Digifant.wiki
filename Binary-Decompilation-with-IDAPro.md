# How to decompile a Digifant ECU with IDAPro

It uses a Motorola MC68HC11A1 cpu which according to Motorola specs this cpu has disabled built in ROM, so I suspect that 100% of program resides on EPROM along with all maps.

Use IDAPro to disassemble, format and comment the code. 

You can then create an asm file, and use MiniIDE to re-assemble the code into a binary. This will allow you add or modify the code to suit.

You have to tell IDApro where the code sections are (interrupt vectors in 68HC11 architecture): the starting addresses are located at the end of the binary. 

For example, the reset irq vector address is @7FFE: 54AA. 


With the D key, you can switch between 8 and 16 bit data. 

```
RESERVED:7FFE                 fcb $54
RESERVED:7FFF                 fcb $AA ; ¬
```

Change address 7FFE to 16bit value and press Enter.

```
RESERVED:7FFE                 fdb $54AA
```

IDA should now jump to address 54AA. 

Press C to tell IDA that this is code and it will be exposed.

```
RESERVED:54AA ; ---------------------------------------------------------------------------
RESERVED:54AA                 lds     #$1FF
RESERVED:54AD                 ldaa    #$B
RESERVED:54AF                 staa    INIT            ; RAM and I_O Mapping Register
RESERVED:54B2                 ldaa    #8
RESERVED:54B4                 staa    byte_B000
RESERVED:54B7                 ldaa    #$C1 ; '-'
RESERVED:54B9                 staa    byte_B024
RESERVED:54BC                 ldaa    #$90 ; 'É'
RESERVED:54BE                 staa    byte_B039
RESERVED:54C1                 ldaa    #$10
RESERVED:54C3                 staa    byte_B035
RESERVED:54C6                 ldy     #$B000
RESERVED:54CA                 ldaa    #0
RESERVED:54CC                 staa    byte_207
RESERVED:54CF                 ldab    #$F8 ; '°'
RESERVED:54D1                 stab    byte_203
RESERVED:54D4                 ldaa    #$A
RESERVED:54D6                 staa    byte_B008
RESERVED:54D9                 ldaa    #$A
RESERVED:54DB                 staa    byte_B009
RESERVED:54DE                 ldaa    byte_57
RESERVED:54E0                 cmpa    #$16
RESERVED:54E2                 beq     loc_54F5
RESERVED:54E4                 ldx     #$6A4
```

Repeat this for all IRQ vectors. IRQ vectors are located starting from address 7FD6 (in standard 1 ignition file) and are written on 16bit values

```
RESERVED:7FD6                 fdb $4C85
RESERVED:7FD8                 fdb $76DB
RESERVED:7FDA                 fdb $76DB
RESERVED:7FDC                 fdb $76DB
RESERVED:7FDE                 fdb $637E
RESERVED:7FE0                 fdb $76DB
RESERVED:7FE2                 fdb $5CD4
RESERVED:7FE4                 fdb $63A1
RESERVED:7FE6                 fdb $5E52
RESERVED:7FE8                 fdb $76DB
RESERVED:7FEA                 fdb $57C0
RESERVED:7FEC                 fdb $622A
RESERVED:7FEE                 fdb $7E17
RESERVED:7FF0                 fdb $61A1
RESERVED:7FF2                 fdb $76DB
RESERVED:7FF4                 fdb $76DB
RESERVED:7FF6                 fdb $76DB
RESERVED:7FF8                 fdb $76DB
RESERVED:7FFA                 fdb $76DB
RESERVED:7FFC                 fdb $76DB
RESERVED:7FFE                 fdb $54AA

```

ECU Instruction Sheet :- http://www.ele.uri.edu/Courses/ele205/6811-Instructions/index.html