# Polo G40 Digifant Wiki

A collation of technical information about the supercharged polo G40 and its Digifant-1 controller.

- [G40 ECU Info](#g40-ecu-info)
- [G40 Tuning Info](#g40-tuning-info)
- [Digifant Modders](#digifant-modders)
- [Technical Documentation](#technical-documentation)
- [Troubleshooting](#troubleshooting)
  - [Fuel pump primes but no spark when cranking - fried TC1 Transistor](#common-g40-ecu-fault---no-start)
  - [Digifant Error Codes](#digifant-error-codes)
  - [VCDS Reading Groups](#vcds-reading-groups)
- [Data Logging](#data-logging)
  - [K-line](#k-line)
  - [KDA's Logging tools](#kda's-logging-tools)
- [G40 ECU Binary Decompiling](#g40-ecu-binary-secompiling)
  - [Map Locations](#map-locations)
  - [Ignition](#ignition)
  - [RPM Limiter](#rpm-limiter)
  - [RPM Scalar map](#rpm-scalar-map)
  - [Load](#load)
  - [Boost reduction by ISV](#boost-reduction-by-isv)
  - [G60 Triple Timing Maps Mods - Digilag, OpenLoop Lambda, ISV disable](g60-triple-timing-maps-mods---digilag-openloop-lambda-isv-disable)
  - [SNS G60 Digilag removal analysis](#sns-g60-digilag-removal-analysis)
  - [SNS G40 Digilag custom code](#sns-g40-digilag-custom-code)


# G40 ECU Info 
 - G40 Stock ecu uses a 27C256 Eprom 28 pin DIP. 
 - It can only be erased by shining UV light on its glass window (that should be covered by a sticker) on top of the chip. 
 - The eprom connects to two other chips that are motorolas the're model numbers are: MC68HC11A1 and MC68HC25
 - Original Bin File 
    - http://www.chip-tuner.hu/original_ecu_files/files/VW/VW%20Polo%20G40%20022c-0261.200.330-ori.rar
 - I use a TL866II programmer via usb connection to a laptop to read the eproms available cheaply from online retailers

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



## Map Locations

```
Ignition 	x4004->x4103
Fuel 	x4104->x4203
RPM Scalar 	x420C->x422B
Coil Dwell Time	x422C->x423B
Maximum Advance	x423C->x424B
Knock Multiplier	x424C->x425B
Knock Retard Rate 	x425C->x426B
Knock Decay Rate	x426C->x427B
Minimum MAP for Knock Retard 	x428C->x429B
Advance vs Coolant Temp 	x429C->x429C
Idle Advance Time	x42AD->x42BC
Idle Ignition Low Limit	x42CD->x42DC
Idle Ignition High Limit	x42BD->x42CC
Choke / Warmup Enrichment	x42DD->x42EC
ECT Temperature Compensation 1 	x42FF->x430E
IAT Temperature Compensation	x42EE->x42FD
ECT Temperature Compensation 2	x4310->x431F
Startup Enrichment 	x4321->4330
Startup Enrichment vs ECT	x4332->x4341
Battery Compensation 	x4343->x4352
Antilog - Injector Delay	x4354->4363
Accel Enrichment Minimum Delta Map 	x4365->x4374
Accel Enrichment vs ECT	x4375->x4384
Accel Enrichment Adder vs ECT 	x4386->x4396
Accel Enrichment Adder vs ECT 2	x4397->x43A7
Pressure Raise Enrichment vs ECT	x43A8->x43B8
Ignition_Related1	x43B9->x43C8
Hot Start Enrichment	x43C9->x43D9
Lambda Upswing	x43DA->x4319
Lambda Downswing 	x441A->x4459
Startup ISV vs ECT	x446a->x4479
Coolant Temperature vs Idle 	
Lambda Delay	x445A->x4469
Boost Cut (No Knock) 	x450F->x4519
Boost Cut (Knock) 	x4520->x4530
ISV Boost Control 	x4531->x4540
WOT Initial Enrichment 	x4541->x4551
Idle Ignition 	x4478->x449A
CO Adjustment vs MAP 	x4562->x4572
Rev Limit	x5BC2->x5BC3
	
```

## Ignition

A PG engine has 6.0 deg btdc at idle, VW sources state greatest advance angle is 32 degrees.

```

This gives us the following hex values
C1h at idle which means 6 deg btdc
77h at maximum which is 32deg btdc
giving us 74 hex values for 26 degrees
so one value in map means around 2.86 degrees.
one zero point is C1h - 6*2.86 approximately D2h or 210 in decimal
So approximate formula is : Advance in degrees btdc = (210 - value in map)/2.86

```

## RPM Limiter
```
This is a 16-bit word, hi byte first (first change byte than search 4bf2)
formula: rpm = 30000000 / value
```

## RPM Scalar Map
```
0x420C

1x16 table, reverse order, 16bit words, hi-byte first.
formula: rpm = 15000000 / value
```

In older DF1 versions without detection by the knocking map there are only 2 limiters (one for testing procedure of the the G-Lader - in case of deconnected air-temp and water-temp sensors and one for the normal cycle). 
In newer Software versions there is at least one more limiter.
If the rev limit is raised, the rpm scalar map must be updated as this is referenced by several other tables to provide an rpm-axis.

## Load
```
Load is taken as a percentage from the load sensor.
0..5V range of output from sensor is divided in 16 equal slices.
So you just divide 200kPa by 16 and get values in kPa.
If you change the map sensor i.e. to an 250kpa one, the ecu still reads boost values from 0 to 255. But now a boost value of 255 means 1,5 bar of boost instead 1 bar. :)
So you have to adjust all maps which are indexed by boost.
The most important ones are the WOT and main fuel maps.
```

## Boost reduction by ISV
```
The ISV allows the ability to bleed off boost, at lower RPM.
In triple map file 636 it lives at x481C. It is RPM vs MAP signal and controls the allowed boost with knock (There is also a map for boost cut with knock at x482D). There is also additional ISV boost control stored at x483E, I still need to work out what this is for.
Apparantly in 3 map versions of the software, boost is reduced as at high-rpms along with fuel reduction to help the G-lader from destruction as the air oscillates.
```


## SNS G40 Digilag custom code

The same principle used in the G60 code, is used on the G40.

The digi-lag feature will delay the activation of the WOT switch for a random amount of time (around 4 seconds) before switching to the WOT fuelling maps. The code below will skip this check and instead allow the activation of the WOT fuelling map by MAP sensor value. 
```
x593D 59(stock) 77(tuned) 
x593E A7(stock) 50(tuned)
x59E5 25(stock) 01(tuned)
x59E6 05(stock) 01(tuned)
x6470 6A(stock) 77(tuned)
x6471 20(stock) 01(tuned)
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

WOT Intial Enrichment table is modified :-
```
x450B-4516 - address location
3A 40 6C 88 B0 B3 B6 BC C8 D0 D6 DE E9 FB FF FF (stock)
3A 40 8C E6 EB EE F1 F4 F7 FA FC FE FF FF FF FF (greater enrichment than stock from 2900rpm)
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
