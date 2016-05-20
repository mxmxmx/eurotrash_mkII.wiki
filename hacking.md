# ... hacking

## basic operation.

- each channel (L, R) is an instance of the struct `audioChannel`; and each keeps **two** instances of the **.wav** respectively **.raw** file currently selected (`uint16_t file_wav` (= selected file), `uint16_t swap` (= instance)). So that makes four files total for both channels: `*wav[4] = {&wav1, &wav2, &wav3, &wav4};` and ditto for .raw).
- the instances are streamed _alternatingly_, ping-pong style. that allows for some basic **cross-fading** thing:

  ![](https://c2.staticflickr.com/8/7630/27093458286_99b2c05cb0_o.png)

- channel L is hard-panned left (`mixL`), channel R hard-panned right (`mixR`). if you'd prefer **stereo** output, that'll require a different mixing set-up (see [here](https://github.com/mxmxmx/eurotrash_mkII/blob/master/soft/eurotrash_mk2/eurotrash_mk2.ino#L59-71)).

- NB: unlike the pjrc audio API, **opening and parsing** as well as **closing** the files are separate operations from actually triggering the files to play ( = `wav[_numVoice]->seek(_startPos>>9)`). files are opened/closed **only if/when** a new/different file is selected (via the encoder/switch):

  `wav[_id]->open_and_parse(_file_name)`. that's to avoid the delay involved in accessing the uSD card and opening the file; adding CV over file selection, while easy to do, thus comes with a **penalty** (= increased latency).

- a new 'pre-fetch' buffer (512 bytes = 1 SD sector = 2 sample blocks) is acquired everytime the file-start position changes. the purpose of keeping the pre-fetch buffer also is to **minimize the trigger-to-audio latency**; conversely, modulating the start-position increases the latency. (theoretically, by 2.9ms = 1 sample block)

## notes: 

- because of the OLED (to drive it somewhat efficiently), the audio API has to include `i2c_t3.h`, not `Wire.h`