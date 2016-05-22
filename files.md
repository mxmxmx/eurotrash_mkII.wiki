# wav files, using SPI flash, etc

## wav / SD

- best to use a **class 10 card**. sandisk ultra works fine, for instance. not all class 10 cards are made equal -- if you get glitches, try with another card; sometimes older (non-class-10) cards give good results, too. (if you'd like, you can compare different cards (ie read/write speeds) with Examples > Audio > HardwareTesting > SdCardTest) 

- format can be either Fat16 or Fat32. 

- put some .wav files into its top level directory. the file limit is 128 files (can be changed in the firmware), everything else will be ignored.

- presently, the file requirements/restrictions are: **16 bit, 44.1KHz stereo or mono**; if stereo, the left channel will be panned hard left; the right channel hard right. ie: use of mono files is preferred. file **names should comply to the 8.3 standard**, meaning they shouldn’t have names containing more than 8 characters (excluding the '.wav' extension). for example `test1234.wav`, `1.wav` or `abc.wav` are ok, `file12345.wav` and `prettylongfilename.wav` are not. typically, you'd also want to normalize your files as there's no volume control (could be added to the firmware very easily though, if one needed it). 

- put the SD card into the socket. Power up the board. when powering up, eurotrash searches through the SD root directory for valid .wav files. if everything went ok, you should see the first file name appear on the display (in the order they were put onto the SD card).  

## SPI flash

- the module supports use of a 16 MB serial flash memory IC, specifically Winbond W25Q128FV.

- to use it, we use two additional libraries: `SerialFlash` and 
`play_serialflash_raw`. the firmware tries to use the flash by default; if it can't detect one, the second bank will be disabled.

- if you haven't used the flash before, best **erase** it first. 

    - you can do that by using EraseEverything.ino, which comes with the SerialFlash library: open the arduino IDE, go to examples>SerialFlash>**EraseEverything**, compile and download the sketch (EraseEverything) to the board. 

    - now, open the serial monitor. you should see a few messages coming up telling you that the flash is being **erased** (if not, double-check your **CS pin** define, it should default to pin # 6). 

    - once done (erasing will take a while), upload the eurotrash mk2 firmware again. this needs to be done just *once*, ie prior to use. 

- **getting files onto the spi flash presently works like so** (remember it's only 16MB):  
     
      -  1) prepare the files. these should be 16 bit 44.1kHz mono **with no header**, filenames again should be 8.3 (ie max 8 characters + the filetype) and *end in .RAW*. easiest to use say audacity and export to RAW. (`file > export > format: other uncompressed files. options: RAW (header-less), Encoding: Signed 16 bit PCM`). or use, say, sox : `sox filename.wav  -r 44100 -c 1 -b 16  filename.raw`

      - 2) copy those RAW files onto the SD card next to the .wav files (ie into the top/root directory). slip the SD card back into the module.

      - 3) final step: **push down the upper tact switch** when powering up the module. if all went well, the display should tell you `Flash ok`, followed by `Files ok`; it'll then start `Flashing`, with the file names displayed as it goes through the files; this will take a little while; once done it should report `A-ok` and return to the regular file select mode.

- in actual use, the module starts up using the SD/.wav bank by default; to enter the flash bank, simply long press the buttons (top: left channel; bottom : right channel). to return to SD, long-press again, etc.



