## Skip Lambda Fuel Correction at a specified boost pressure

At x646F, stock code would call the MainLambdaCount function. In modified code versions, a new function is created, here called 'SkipLambdaIfBoostPressureReached'

'''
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
'''

In this function, the Boost_Pressure_MAP value is loaded and compared against 0x74. If Boost_Pressure_MAP is greater, we call skipMainLambdaCount and return back to the TinjCount function (in the code block above), otherwise we continue to load the MainLambdaCount, as we want this corrective fuelling at lower boost levels.

'''
RESERVED:771F ; =============== S U B R O U T I N E =======================================
RESERVED:771F
RESERVED:771F
RESERVED:771F SkipLambdaIfBoostPressureReached:       ; CODE XREF: TinjCount+30P
RESERVED:771F                 ldaa    Boost_Pressure_MAP ; Load the MAP sensor value
RESERVED:7721                 cmpa    #$74 ; 't'      ; Compare the MAP sensor value with the constant 0x74
RESERVED:7723                 bcc     skipMainLambdaCount ; Go to "skipMainLambdaCount" if "Boost_Pressure_Map" > "Constant"
RESERVED:7725                 jmp     MainLambdaCount ; Jump
RESERVED:7725 ; ---------------------------------------------------------------------------
RESERVED:7728                 fcb $73 ; s
RESERVED:7729                 fcb $6E ; n
RESERVED:772A                 fcb $73 ; s
RESERVED:772B                 fcb $39 ; 9
RESERVED:772C                 fcb $39 ; 9
RESERVED:772D ; ---------------------------------------------------------------------------
RESERVED:772D
RESERVED:772D skipMainLambdaCount:                    ; CODE XREF: SkipLambdaIfBoostPressureReached+4j
RESERVED:772D                 rts                     ; Return back to TinjCount, without calling MainLambdaCount
RESERVED:772D ; End of function SkipLambdaIfBoostPressureReached ;
RESERVED:772D                                         ; Ie, switch to WOT enrichment & fuelling, once a certain boost limit is reached
RESERVED:772D ; ---------------------------------------------------------------------------

'''

