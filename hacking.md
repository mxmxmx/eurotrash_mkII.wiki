# ... hacking

## basic operation.

- each channel (L, R) is an instance of the struct `audioChannel`; and keeps two instances of the (same) .wav respectively .raw file (`uint16_t swap`) (= four total: `*wav[4] = {&wav1, &wav2, &wav3, &wav4};` for both channels).
- the instances are streamed alternatingly, ping-pong style. so there's some basic cross-fade thing going on:

  ![](https://c2.staticflickr.com/8/7630/27093458286_99b2c05cb0_o.png)

- NB: opening and closing the file is done separately from triggering the file (`wav[_numVoice]->seek(_startPos>>9)`): 

  `wav[_id]->open_and_parse(_file_name)`. that's to avoid the delay involved in accessing the uSD card and opening the file; adding CV over file selection,  while easy to do, thus adds a penalty (increased latency).

## notes: 

- because of the OLED (to drive it somewhat efficiently), the audio API has to include `i2c_t3.h`, not `Wire.h`