## SNS G40 Digilag custom code

The same principle used in the G60 code, is used on the G40.

The digi-lag feature will delay the activation of the WOT switch for a random amount of time (around 4 seconds) before switching to the WOT fuelling maps. The code below will skip this check and instead allow the activation of the WOT fuelling map by MAP sensor value. 
```
x593D 59(stock) 77(tuned) 
x593E A7(stock) 50(tuned)
x59E5 25(stock) 01(tuned)
x59E6 05(stock) 01(tuned)
x6470 6A(stock) 77(tuned)
x6471 20(stock) 1F(tuned)
x6515 03(stock) 01(tuned)
x651A 03(stock) 01(tuned)
x7F01 73(stock) 64(tuned)
x7F07 62(stock) 63(tuned)
x771F-x772D (stock all 41's)
x772E-x774F (stock all 41s)
x7750-x775c (stock all 41s)
x771f-x775c - Custom code in hex - 9601817424087E6A20736E7339393939393939636F707972696768742032303033
20736E7374756E696E672E41414141419601817424047E59A7017E59AC
```

stock code branches to 59A7 (Switches_XX_and_FT), think this is to check that the idle switch isn't pressed (check!)

tuned code branches to 7750(sns digi code) to compare MAP sensor value with a pre-defined value (allows WOT enrichment at user set pressure level) :-
```
593D 59(stock)  / 77(tuned) 
593E A7(stock) / 50(tuned)
```

stock goes to loc_59EC, a loop which makes the ecu wait for a pre-determined amount of time before setting the full throttle switch closed byte, this code will bypass the loop and set the full throttle closed switch straight away.
```
59E5 25(stock) 01(tuned)
59E6 05(stock) 01(tuned)
```

stock code branches to subroutine   sub_6A20

tuned code branches to subroutine   sub_771F (custom code), to provide a comparison against map sensor vs pre-defined value before jumping to sub_6A20.
```
6470 6A(stock) 77(tuned)
6471 20(stock) 01(tuned)
```

Reads from MAP sensor instead of Idle Switch
```
6515 03(stock) 01(tuned) 
ldd     #byte 3 ;idle switch (stock)
ldd     #byte_1 ;map sensor (tuned)
```

Not entirely sure what the above does, believe these to either be a set of 16 bit values, as 7F00 is called in the code, may just be for diagnostics. 
``````
7F01 73(stock) 64(tuned)
7F07 62(stock) 63(tuned)
```

Custom code to provide comparison checks against MAP pressure.
```
771F-772D ( digilag branch code ) - compare $74 against MAP sensor value and jump to loc_6A20 when MAP value is greater
774E (copyright mark SNS)
7750-775A (Digilag branch code) -  compare $74 against MAP sensor value and jump to loc_59A7 when MAP value is greater
```

Decompiled code
```
RESERVED:771F sub_771F:                               ; CODE XREF: sub_643F+30P
RESERVED:771F                 ldaa    byte_1 (Get MAP sensor value)
RESERVED:7721                 cmpa    #$74 ; 't' (Compare MAP sensor value with specified)
RESERVED:7723                 bcc     locret_772D (if its not equal or above, got the 772D)
RESERVED:7725                 jmp     loc_6A20 (calls 6A20 which was originally invoked in the stock code)
RESERVED:772D locret_772D:                            ; CODE XREF: sub_771F+4j
RESERVED:772D                 rts (return back to the calling function )
RESERVED:772D ; End of function sub_771F

RESERVED:7750 sub_7750:                               ; CODE XREF: sub_5841:loc_593CP
RESERVED:7750
RESERVED:7750                 ldaa    byte_1  (Get MAP sensor value)
RESERVED:7752                 cmpa    #$74 ; 't' (Compare MAP sensor value with specified)
RESERVED:7754                 bcc     loc_775A
RESERVED:7756                 jmp     loc_59A7 (calls 59A7 which was originally invoked in the stock code, to check idle switch?)
RESERVED:775A loc_775A:                               ; CODE XREF: sub_7750+4j
RESERVED:775A                 jmp     loc_59AC (need to check what 59AC does, i assume it will just jump back to the original routine, as we havent met the required pressure)
RESERVED:775A ; End of function sub_7750
```
