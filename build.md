# build the thing

- populating the board should be straight-forward. the values are printed on the pcb, **except around the SOIC-8 op amp: as per BOM, use R_fb = 33k, R_gnd = 22k.** solder the ICs first, followed by resistors, caps, regulators etc; then the through hole parts. 

- **ignore the LM4040-2v5**, it's not needed in this application. if used, note some of the other values around the MCP6004 have to be changed as well, as the ADC range will then ben 2v5 (rather than 3v3).


- here's the silkscreen (proper pics to follow): 

![](https://farm1.staticflickr.com/754/20810556950_68a79eb2b1_o.png)

