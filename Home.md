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


