# hardware basics

- eurotrash mk2 is (still) a fairly simple incarnation of the pjrc ‘audio adapter’ (https://www.pjrc.com/store/teensy3_audio.html) as a eurorack module, fully compatible with the pjrc audio API (https://github.com/PaulStoffregen/Audio). 

- As far as usage of the API is concerned, **the only differences pertain to the (somewhat better) codec being used: PCM5102a** not SGTL5000. the PCM5102a doesn’t need to be initialised, so, when writing code, you can safely ignore any (i2c) code relating to the SGTL5000 par (as does the example/default firmware); otherwise, pin usage is identical.

- The remaining circuitry mainly consists in what’s required to turn this into a eurorack module; being a digital module, that’s all fairly boring and generic (more info below). 

- over and above the "audio adapter", the board provides some basic i/o. pin usage here is as follows:

    - digital inputs/ext interrupts:    pins 5, 8

    - CV inputs: 		        pins A2, A3 (ADC0/ADC1)*; and A6, A1 (ADC0) (†)

    - encoder:		                pins 1, 2 (switch: 0)	
	
    - tact switches: 		        pins 21, 13



(†) eventually, either A2 and/or A3 (ADC1) might be used, alternatively, as a not-so-hifi DC coupled-audio input; the signal is centred at ~1.65 V. currently the AudioInputAnalog object doesn't work for ADC1 (yet), however; nor does it work in stereo (yet). 
 