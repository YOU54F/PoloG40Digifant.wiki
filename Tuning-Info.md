# G40 Tuning Info

- A nice document describing how to use TunerPro for mapping.
  - https://datenpdf.com/download/custom-mapping-digifant-1-throttle-fuel-injection_pdf
- To use TunerPro effectively, you need to create a definition file. There is one available here for free the Polo G40 (but you will need to be signed into the forum to download)
  - http://www.ecuconnections.com/forum/viewtopic.php?f=25&t=83
 - Live Eprom Emulation via Moates Ostrich v2.0
   - available via h-tune in the uk for £199 
   - https://h-tune.co.uk/moates-ostrich-2-0-emulator-honda-obd1-ecu-p28-p30-civic-integra/
   - This will plug directly into the 28 pin chip socket on the g40 ecu and allow to you connect to your laptop via USB and emulates the G40 eprom, allowing you to tune on the fly. 
   - When you open a particular table ie fuelling or ignition, which are mapped via load sites ( rpm vs map value ), you can set address tracing and see which lookup value the ecu is referencing at any point.. Once you are happy with a map, you save the bin file and write it to a chip and voila one home mapped G40.
- Twin maps can be written to a 27SF512 chip, and referenced on the fly using a Moates TwoTimer
   - https://h-tune.co.uk/moates-2timer/
   - TwoTimer: 27SF512 (00000/0FFFF), 2x256kbit/32kbyte slots, idles in “high position”
   - 8000/FFFF (initial position)
   - 0000/7FFF (when switch is grounded)
