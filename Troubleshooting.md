# Troubleshooting

### Common G40 ECU Fault - No start
   - https://www.clubpolo.co.uk/topic/110223-g40-ecu-problem/?tab=comments#comment-1053151

The ECU primes the fuel pump when it is first powered up so that means the processor and 'chip' are working OK. (It also means that both relays associated with the ECU are OK). 
There are various drive transistors and interface chips for the sensors inside the ECU. The only things that should stop the ignition firing are a problem with the connection/interface from the hall sensor or the drive to the coil/amp. I think it would still run if any of the other sensors have problems as the ECU can detect that. The hall sensor triggers the ECU to fire the injectors and fire the ignition. To check the hall sensor is OK see if the injectors are opening when you crank the engine over - easiest to see if there is fuel in the cylinders after you've cranked it over for a while. If that works it's hopefully just the drive transistor for the coil/amp unit.

The transistor to change is marked TC1 on the circuit board (it's a D shaped black thing with 3 wires). The transistor type is BC337.


### Digifant Error Codes
```


0523   Intake air temp sensor
0521   CO Fuel Trim Pot
0522   Engine coolant Temp sender
0519   Manfold absolute pressure sensor
0537   Oxygen sensor regulation
0525   Oxygen sensor
0524   Knock sensor

```

### VCDS Reading Groups
```


display group 01
1 coolant temp (blue temp sensor)
2 engine speed (RPM, from the hall sensor)
3 lambda signal
4 injection period

02

1 coolant temp (blue temp sensor)
2 engine speed (RPM, from the hall sensor)
3 not for service dept (seems to be ignition advance, units in BTDC anyway)
4 engine load (map sensor)

03

coolant temp (blue temp sensor)
engine speed (RPM, from the hall sensor)
not for service dept (this appears to be inlet temp)
c0 pot voltage

04 the same as 03
coolant temp
not for service dept (seems to be inlet temp)
not for service dept (seems to be a temperature but not sure what)
not for service dept (seems to be battery voltage)

```
