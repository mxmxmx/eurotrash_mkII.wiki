# firmware 


- the following steps assume you have cut the Vusb trace on the teensy board - **unless, that is, you have one of the first run black proto boards**.

- to get the firmware onto teensy, you can either use the [teensy loader application](https://www.pjrc.com/teensy/loader.html) + precompiled hex file ([from here](https://github.com/mxmxmx/eurotrash_mkII/archive/master.zip)) (in ~/eurotrash_mkII/soft/) (†), or ....

------------------------

## compile it yourself:

- 1) If you don’t have it already, you need to install the [Arduino software (1.6.x)](http://arduino.cc/en/Main/Software) as well as **teensyduino** 1.2x (http://www.pjrc.com/teensy/td_download.html). Make sure you install the latest version as well as the Audio library (you’ll be prompted on install to choose from several available libraries). You can also get it from [github](https://github.com/PaulStoffregen/Audio) (recommended). in that case, download the zip (bottom right of the page), unzip it, and rename the folder: it should be called 'Audio' (rather than 'Audio-master'). next, move the folder into the/your arduino/libraries folder or use the library manager. (see [here](http://arduino.cc/en/Guide/Libraries) for further instructions)

- 2) From the eurotrash_mk2 github, download the [zip](https://github.com/mxmxmx/eurotrash_mkII/archive/master.zip) and unzip it, say onto your desktop (or check out with git). this contains the sketch and a bunch of other libraries that are needed: **u8glib**, **RotaryPlus**, and **i2c_t3** (ie these [libraries.](https://github.com/mxmxmx/eurotrash_mkII/tree/master/soft/libraries/)); move **RotaryPlus** into your Arduino/libraries folder, as above (see step 1); also move **SerialFlash** into the libraries folder; and **u8glib**. 

- 3) in real life, we can’t use the official pjrc audio API (yet) unfortunately, because it doesn’t support everything we need. **so we need to change a few things**:

     - go to the ~.eurotrash_mkII/soft/libraries folder. there's several folders in there, here we need the stuff in 'Audio':

     - there's two files in ~/Audio called `play_sd_wav.cpp` and `play_sd_wav.h`. you have to copy them into your **Audio library folder**, that is: replace the two existing play_sd_wav files in that folder (wherever it lives / you put it); also move / replace `play_serial_raw.h` and `play_serial_raw.cpp`.

     - close and restart the Arduino app. from within the app, open the eurotrash_mk2.ino sketch located in ~./eurotrash_mkII/soft/eurotrash_mk2. things should look somewhat like so:

![](https://farm6.staticflickr.com/5714/20376662584_a83921f4ec_k.jpg)


- 4) You should now be able to compile + upload the eurotrash firmware. again,  **make sure you have selected “Teensy 3.1” in the Tools>Boards tab**. also select "CPU Speed: "96Mhz optimized (overclocked)"" (in Tools>CPU Speed); or better yet "CPU Speed: "120Mhz optimized (overclocked)"; to do so, you have to first find and edit the file called boards.txt ; uncomment the line that says `teensy31.menu.speed.120opt=120 MHz optimized (overclock)`. (on osx, boards.txt can be found in your Arduino.app folder: eg /Applications/Arduino_XXXX.app/Contents/Java/hardware/teensy/avr/boards.txt ; that'll be different on other OSs)

- 5) upload

--------------------------

(†) i haven't tried this myself lately; if the stand-alone app doesn't work, install the arduino IDE and teensyduino; this will also install a working loader application. simply open the IDE, choose `Board: Teensy 3.1`, and press compile, which will open the loader app. in the app, go to `File > open HEX File`. open eurotrash_mkII.cpp.hex and upload.