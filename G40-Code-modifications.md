## Skip Lambda Fuel Correction at a specified boost pressure

At x646F, stock code would call the MainLambdaCount function. 
In modified code versions, a new function is created, here called 'SkipLambdaIfBoostPressureReached'

```
RESERVED:6469 loc_6469:                               ; CODE XREF: TinjCount+23j
RESERVED:6469                 jsr     PressUsr16      ; Jump to subroutine
RESERVED:646C                 jsr     TinjWOT         ; Jump to subroutine
RESERVED:646F                 jsr     SkipLambdaIfBoostPressureReached ; Jump to subroutine
RESERVED:6472                 jsr     TinjCOcount     ; Jump to subroutine
RESERVED:6475                 jsr     LoadAntiLogTable ; Jump to subroutine
RESERVED:6478                 jsr     TinjAdjustByBatteryVoltage ; Jump to subroutine
RESERVED:647B                 jsr     modePXX         ; Jump to subroutine
RESERVED:647E                 ldd     wTinj           ; Load double accumulator
RESERVED:6480                 tst     bInjTcolStartDop ; Test for negative or zero
RESERVED:6483                 bne     loc_6490        ; Branch if not equal
RESERVED:6485                 brset   byte_A1 4 loc_648D ; Branch if bit (n) in memory set
RESERVED:6489                 ldaa    #$1E            ; Load accumulator from memory
RESERVED:648B                 staa    byte_53         ; Store accumulator in memory
```

In this function, the Boost_Pressure_MAP value is loaded and compared against 0x74. 
If Boost_Pressure_MAP is greater, we call skipMainLambdaCount and return back to the TinjCount function (in the code block above), otherwise we continue to load the MainLambdaCount, as we want this corrective fuelling at lower boost levels.

```
RESERVED:771F ; =============== S U B R O U T I N E =======================================
RESERVED:771F
RESERVED:771F
RESERVED:771F SkipLambdaIfBoostPressureReached:       ; CODE XREF: TinjCount+30P
RESERVED:771F                 ldaa    Boost_Pressure_MAP ; Load the MAP sensor value
RESERVED:7721                 cmpa    #$74 ; 't'      ; Compare the MAP sensor value with the constant 0x74
RESERVED:7723                 bcc     skipMainLambdaCount ; Go to "skipMainLambdaCount" if "Boost_Pressure_Map" > "Constant"
RESERVED:7725                 jmp     MainLambdaCount ; Jump
RESERVED:7725 ; ---------------------------------------------------------------------------
RESERVED:772D ; ---------------------------------------------------------------------------
RESERVED:772D
RESERVED:772D skipMainLambdaCount:                    ; CODE XREF: SkipLambdaIfBoostPressureReached+4j
RESERVED:772D                 rts                     ; Return back to TinjCount, without calling MainLambdaCount
RESERVED:772D ; End of function SkipLambdaIfBoostPressureReached ;
RESERVED:772D                                         ; Ie, switch to WOT enrichment & fuelling, once a certain boost limit is reached
RESERVED:772D ; ---------------------------------------------------------------------------

```

## Remove delay when idle switch engaged

There is a delay induced when the idle switch is engaged (throttle closed) shown in the following code excerpt
```
RESERVED:59CF IdleSwitchOrPartLoadCheck:              ; CODE XREF: Switches_XX_and_FTj
RESERVED:59CF                 bclr    RPRIZN_24 8     ; Reset flag RPRIZN_24: 3 (Full Throttle mode)
RESERVED:59D2                 bclr    RPRIZN_1E 8     ; Reset flag RPRIZN_1E: 3 (Full Throttle mode steady supercharged)
RESERVED:59D5                 brset   8,y 16 Part_Load ; Unless IDLE mode, the link
RESERVED:59DA                 bset    RPRIZN_1E 16    ; 1E:4 (16) -Throttle 1 closed
RESERVED:59DD                 ldaa    #32             ; Load accumulator from memory
RESERVED:59DF                 staa    byte_B0         ; Store accumulator in memory
RESERVED:59E1                 ldaa    bDelay_IdleMode ; Counter delay before turning on closed throttle mode
RESERVED:59E3                 cmpa    #$18            ; Compare accumulator with memory
RESERVED:59E5                 bcs     IdleSwitchDelayActivate ; nop this operation to remove the delay invoked after idle switch is activated
RESERVED:59E7                 bset    RPRIZN_24 4     ; Set bit in memory
RESERVED:59EA                 bra     loc_59EF        ; Branch always
RESERVED:59EC ; ---------------------------------------------------------------------------
RESERVED:59EC
RESERVED:59EC IdleSwitchDelayActivate:                ; CODE XREF: Switches_XX_and_FT+3Ej
RESERVED:59EC                 inc     bDelay_IdleMode ; Counter delay before turning on closed throttle mode
```
By removing the compare value and branch if carry set instructions, the idle switch mode is engaged instantly rather than waiting on a counter.
```
RESERVED:59E5                 nop                     ; No Operation
RESERVED:59E6                 nop                     ; No Operation

```

## Set WOT flag without delay

Stock code calls the function 'Switches_XX_and_FT' at line 593C

```
RESERVED:593C                 jsr     Switches_XX_and_FT ; Definition mode on Switch Closed Throttle and WOT                          
```

This call is replaced to a new function called 'EngageWOTifBoostPressureReached', which will call a subroutine within 'Switches_XX_and_FT' when a specified boost level is met.

```
RESERVED:593C                 jsr     EngageWOTifBoostPressureReached ; Definition mode on Switch Closed Throttle and WOT
RESERVED:7750 ; =============== S U B R O U T I N E =======================================
RESERVED:7750
RESERVED:7750
RESERVED:7750 EngageWOTifBoostPressureReached:        ; CODE XREF: HOLEon:loc_593CP
RESERVED:7750                 ldaa    Boost_Pressure_MAP ; MAP sensor in the intake manifold (PE1/AN1)
RESERVED:7752                 cmpa    #$74 ; 't'      ; Compare accumulator with memory
RESERVED:7754                 bcc     end_            ; Go to "setWOTswitch" if "Boost_Pressure_Map" > "Constant"
RESERVED:7756                 jmp     Switches_XX_and_FT ; Jump
RESERVED:7756 ; ---------------------------------------------------------------------------
RESERVED:7759                 fcb   1
RESERVED:775A ; ---------------------------------------------------------------------------
RESERVED:775A
RESERVED:775A end_:                                   ; CODE XREF: EngageWOTifBoostPressureReached+4j
RESERVED:775A                 jmp     setWOTswitch    ; Jump
RESERVED:775A ; End of function EngageWOTifBoostPressureReached
RESERVED:775A
RESERVED:775A ; ---------------------------------------------------------------------------

```

Idle & WOT Switch code

We see here that stock code would go to 59A7, the modified code will aswell, if map sensor level is under the specified value.

If it is above, we call 59AC, here named setWOTswitch. I think there needs to be some additional nop's here in order to fully eliminate the delay

```
RESERVED:59A7 ; =============== S U B R O U T I N E =======================================
RESERVED:59A7
RESERVED:59A7
RESERVED:59A7 Switches_XX_and_FT:                     ; CODE XREF: EngageWOTifBoostPressureReached+6J
RESERVED:59A7                 brset   bPress_usr1,y 4 IdleSwitchCheckAndDelay ; branch if WOT switch isn't engaged
RESERVED:59AC
RESERVED:59AC setWOTswitch:                           ; CODE XREF: EngageWOTifBoostPressureReached:end_J
RESERVED:59AC                 bset    RPRIZN_24 8     ; set full throttle switch pressed to true
RESERVED:59AF                 bclr    RPRIZN_1E 16    ; clear throttle closed flag
RESERVED:59B2                 clr     byte_B0         ; Clear
RESERVED:59B5                 bclr    RPRIZN_24 4     ; Clear bit in memory
RESERVED:59B8                 clr     bDelay_IdleMode ; Counter delay before turning on closed throttle mode
RESERVED:59BB                 ldd     wDelay_WOT      ; 
RESERVED:59BD                 beq     loc_59C6        ; Set flag RPRIZN_1E: 3 (a sign FullThrotle + Counter boost time = 0 (ie, pressurization established))
RESERVED:59BF                 subd    #1              ; Subtract 16 bit
RESERVED:59C2                 std     wDelay_WOT      ; Boost cut pressure
RESERVED:59C4                 bra     end_            ; Branch always
RESERVED:59C6 ; ---------------------------------------------------------------------------
RESERVED:59C6
RESERVED:59C6 loc_59C6:                               ; CODE XREF: Switches_XX_and_FT+16j
RESERVED:59C6                 bset    RPRIZN_1E 8     ; Set flag RPRIZN_1E: 3 (a sign FullThrotle + Counter boost time = 0 (ie, pressurization established))
RESERVED:59C9                 ldaa    #$FF            ; Load accumulator from memory
RESERVED:59CB                 staa    bLambdaOnDelay  ; Store accumulator in memory
RESERVED:59CD
RESERVED:59CD end_:                                   ; CODE XREF: Switches_XX_and_FT+1Dj
RESERVED:59CD                 bra     end             ; Branch always
RESERVED:59CF ; ---------------------------------------------------------------------------
```

# Reduce boost cut by ISV?

ISV related, top stock, modified bottom
```
x450B->x451F - address location
 01 01 01 04 0C 0E 13 18  1D 23 28 30 3A 40 6C 88
 01 01 01 04 0C 0E 13 18  1D 23 28 30 3A 40 8C E6
```
Boost cut without knock, top stock, modified bottom
```
x450F->x4516
 B0 B3 B6 BC C8 D0 D6 DE E9 FB FF FF FF FF FF FF
 EB EE F1 F4 F7 FA FC FE FF FF FF FF FF FF FF FF
```