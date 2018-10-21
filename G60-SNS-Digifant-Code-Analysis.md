
## G60 Triple Timing Maps Mods - Digilag, OpenLoop Lambda, ISV Disable


### disable digilag g60 triple timing map :-

```
x4433 change 01 00 to 00 00
x4435 change 03 00 to 00 00
```

Code excerpt - these two operations will be turned in nop (no operation)

```
RESERVED:4433 const_DelayWOT_lt3149rpm:fdb $100       ; DATA XREF: WOTInitialEnrichment+88r
RESERVED:4433                                         ; Delayed entry into full power mode at speeds <3149rpm
RESERVED:4435 const_DelayWOT_gt3149rpm:fdb $300       ; DATA XREF: WOTInitialEnrichment:loc_63C3r
RESERVED:4435                                         ; Delayed entry into the full-power mode when speed> 3149rpm
```

### disable lambda sensor for open loop tuning g60 triple map
```
x6269 change BD 6D 07 to 01 01 01
```

### disable isv - (possibly for boost control)
```
x6287 change BD 66 0C to 01 01 01
```

## SNS G60 Digilag removal analysis

You use the load pressure to skip the switch query. take a look at this jump table: 
```
RESERVED: 624E jsr sub_6336 
RESERVED: 6251 jsr sub_4E01 
RESERVED: 6254 jsr sub_69C6 
RESERVED: 6257 jsr sub_6981 
RESERVED: 625A jsr sub_6916 
RESERVED: 625D jsr sub_6A06 
RESERVED: 6260 jsr sub_6141 
RESERVED: 6263 jsr sub_6A4F 
RESERVED: 6266 jsr sub_579F 
RESERVED: 6269 jsr sub_6D07; here is where the code will be inserted, a seperate branch will be called, and then will return to 6D07 when complete allowing the code to continue 
RESERVED: 626C jsr nullsub_1 
RESERVED: 626F jsr sub_6B28 
RESERVED: 6272 jsr sub_6EAF 
RESERVED: 6275 jsr sub_6A55 
RESERVED: 6278 jsr sub_6B65 
RESERVED: 627B jsr sub_6B84 
RESERVED: 627E ldd byte_54 
RESERVED: 6280 std byte_48 
RESERVED: 6282 bsr sub_628E 
RESERVED: 6284 jsr sub_6C39 
RESERVED: 6287 jsr sub_660C 
RESERVED: 628A jsr sub_62B6 
RESERVED: 628D rts 
```
Updated code:
```
RESERVED: 624B jsr sub_690E 
RESERVED: 624E jsr sub_6336 
RESERVED: 6251 jsr sub_4E01 
RESERVED: 6254 jsr sub_69C6 
RESERVED: 6257 jsr sub_6981 
RESERVED: 625A jsr sub_6916 
RESERVED: 625D jsr sub_6A06 
RESERVED: 6260 jsr sub_6141 
RESERVED: 6263 jsr sub_6A4F 
RESERVED: 6266 jsr sub_579F 
RESERVED: 6269 jsr sub_5D00 change made here 
RESERVED: 626C jsr nullsub_1 
RESERVED: 626F jsr sub_6B28 
RESERVED: 6272 jsr sub_6EAF 
RESERVED: 6275 jsr sub_6A55 
RESERVED: 6278 jsr sub_6B65 
RESERVED: 627B jsr sub_6B84 
RESERVED: 627B jsr sub_6B84 
RESERVED: 627E ldd byte_54 
RESERVED: 6280 std byte_48 
RESERVED: 6282 bsr sub_628E 
RESERVED: 6284 jsr sub_6C39 
RESERVED: 6287 jsr sub_660C 
RESERVED: 628A jsr sub_62B6 
RESERVED: 628D rts
```
jumped out DA: 
```
ldaa byte_1 (charge pressure query) 
cmpa # $ 75; 'u' (comparative) 
bcc locret_5D0C 
jmp loc_6D07; jump to the original routine 
; -------------------------------------------------- ------------------------- 
fcb $ 39; 9 
fcb $ 39; 9; only filling material 
fcb $ 39; 9 
; -------------------------------------------------- --------------------RESERVED: 5D0C rts; CODE XREF: sub_5D00 + 4 j; 'abbreviation' 
```

with cmpa # $ XX you can set the starting MAP pressure from which the lambda is skipped. or with another mapsensor you have to change accordingly. 
