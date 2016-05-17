# build the thing

- populating the board should be straight-forward. the values are printed on the pcb, **except around the SOIC-8 op amp: as per BOM, use R_fb = 33k, R_gnd = 22k.** solder the ICs first, followed by resistors, caps, regulators etc; then the through hole parts. also make sure to look at the info **re preparing your teensy** at the bottom of this page.

- **ignore the LM4040-2v5**, it's not needed in this application. if used, note some of the other values around the MCP6004 have to be changed as well, as the ADC range will then be 2v5 (rather than 3v3).

- pads labelled `fb` and `gnd`: see [here](https://github.com/mxmxmx/eurotrash_mkII/wiki/hardware#audio-out) for details.

- here's the silkscreen for orientation: 

      <img src="https://c1.staticflickr.com/1/754/20810556950_e6668029cb_o.png" width="75%">.

- typically, you'd do the ICs etc first:

![](https://c1.staticflickr.com/1/635/21578592622_353618e521_b.jpg)

- followed by the passives:

![](https://c1.staticflickr.com/1/775/21563741656_6f7d17ea95_k.jpg)

- .. and the backside components (ignore the 1x3 socket for the teensy (AREF, A10, A11), it's not needed):

![](https://c2.staticflickr.com/6/5786/21402135358_d2de9e4c0e_z.jpg)

- **jacks, encoders, OLED**: 

     - the jacks share the ground pin: 

          ![](https://farm1.staticflickr.com/613/20972494466_5d49f655c5_b.jpg)
     
     - the bourns encoders aren't very tall; don't try to push it into the holes (which are too small), but align it with the jacks, as it was done here:

          ![](https://camo.githubusercontent.com/55f441820e812da5e84b26b2fc648da89c16c5e5/68747470733a2f2f6661726d382e737461746963666c69636b722e636f6d2f373438312f31353834303037393839305f643762663739613339665f622e6a7067)

     - for the OLED, make sure to use a **LOW-PROFILE** socket, you'll have difficulties fitting it under a/the panel otherwise. you might have to snip off a few mm off the OLED pins, too; ie to make things fit:

          ![](https://c1.staticflickr.com/1/607/20948812294_23a511c447_b.jpg)

     - alternatively, if you do not intend to reuse the display, directly solder the display onto the board; depending on how tall your electrolytics are (and/or how nicely you soldered them), **it will make sense to tape them off**, ie insulate them from the OLED; there will only be a few millimeters clearance in between the OLED and the caps underneath.

     - **ALSO: make sure to snip off the pins on the top of the OLED, so they won't touch the panel, ie if using an aluminium panel. you don't want them to touch the panel:** 

          ![x](https://c2.staticflickr.com/6/5640/21384782529_36005df325_c.jpg)


- finally. prepare the teensy: **you have to cut one trace (Vusb)** AND **remove the onboard SMD LED**, otherwise the button that's attached to pin 13 won't work. (don't worry, your teensy will be ok). the LED is really largely superfluous. this is the trace:

![xx](http://www.teensypi.com/wp-content/gallery/teensy3-0/teensy3_0cut.png)

- you can easily identify the LED, it's near pin 14/A0. just snip it off with the tip of your iron.

- this is how things should look, when done (minus the 4 oled pins, which should be snipped off, as noted.):

![xxx](https://farm1.staticflickr.com/323/20034807340_c180ecfdca_b.jpg)

