> Remember that all the sequence below is a sort of reverse-engineering. There is no garantuee that everything will work fine, you will need to try and experiment a bit!


## Manual mapping

Steps by step:

1. Install via Python or docker this project `viessmann-optolink2mqtt`. Check the [README](https://github.com/f18m/viessmann-optolink2mqtt/blob/main/README.md) for more details. 

2. Run the `read-register` helper on the address `0x00F8`:

```
$ optolink2mqtt read-register 0x00F8 8
```

or 

```
$ docker run --rm --device=/dev/ttyUSB0 \
    ghcr.io/f18m/optolink2mqtt:latest \
    python -m src.main read-register --serial-port /dev/ttyUSB0 0x00F8 8
```

You will get an output like:

```
Serial port
  device:              /dev/optolinkUSB -> /dev/ttyUSB0
  settings:            4800 baud, 8E2 (8 data bits, even parity, 2 stop bits)
  exclusive lock:      acquired
  VS2 protocol:        initialized
  VS2 statistics:      100.0% of 1 Optolink VS2 frames correctly decoded, 0 errors

Register
  address:             0x00F8 (248)
  length:              8 byte(s)
  signed:              False
  scale factor:        1
  byte filter:         none
  read result:         Success (code 1)
  read duration:       85 ms

Raw data
  hex:                 20 4d 04 0b 00 00 04 28
  bytes:               index  hex  unsigned  signed  binary
                           0  0x20        32      32  00100000
                           1  0x4D        77      77  01001101
                           2  0x04         4       4  00000100
                           3  0x0B        11      11  00001011
                           4  0x00         0       0  00000000
                           5  0x00         0       0  00000000
                           6  0x04         4       4  00000100
                           7  0x28        40      40  00101000

Decoded value
  with the given parameters: 2883429661608791328

Other interpretations of the raw data
  unsigned little-endian:      2883429661608791328  (x0.1 = 2.88343e+17, x0.01 = 2.88343e+16)
  signed little-endian:        2883429661608791328  (x0.1 = 2.88343e+17, x0.01 = 2.88343e+16)
  unsigned big-endian:         2327521027711566888  (x0.1 = 2.32752e+17, x0.01 = 2.32752e+16)
  signed big-endian:           2327521027711566888  (x0.1 = 2.32752e+17, x0.01 = 2.32752e+16)
  ASCII:                       ' M.....('

Configuration snippet for 'registers_poll_list' (adjust name and sampling period)
  - name: register_0x00f8
    sampling_period_seconds: 60
    register: 0x00F8
    length: 8
    signed: false
    scale_factor: 1
```

3. Look at the "Raw data" section and specifically at the first two bytes; in example above they are `0x204D`.
Then look them up in [philippoo66 datapoint mapping file](https://github.com/philippoo66/ViessData21/blob/master/DataPoints.txt) and you will know what "model" you need to look at in the Excel file of the next step. In my case `0x204D` maps to `CU401B_S`

4. Then open the [Excel of Viessmann registers](https://github.com/f18m/viessmann-parameters-english/blob/main/Viessmann_Parameter_Adresses_EN_translated.xlsx) and find the sheet for your model (e.g. `CU401B_S`).

Use `Search` of your Libreoffice/Excel software to find whatever you might be interested to, e.g.:

* target temperatures for "normal/reduced" modes
* energy consumption 
* water supply/return temperatures
* DHW settings

etc

5. You can configure such registers in the `registers_poll_list` of viessmann-optolink2mqtt to get them exposed over MQTT / to HomeAssistant.



## AI-assisted mapping

AI can be a very good assistant for mechanical tasks like reading a register and inspecting its value to see if it makes sense according to its description.

Suggested setup for AI-assisted register mapping is:

1. Grab the [Excel of Viessmann registers](https://github.com/f18m/viessmann-parameters-english/blob/main/Viessmann_Parameter_Adresses_EN_translated.xlsx). This will be the starting point for the AI-assisted research/validation.

2. Define what you want to read/write for your Viessmann device and write down your "register wishlist".

3. Annotate for each register in your wishlist what is the current value shown by the physical display. This will help your AI agent to validate the content of the candidate registers.

4. Make the Raspberry/SingleBoardComputer/whatever-you-use-to-run-optolink2mqtt accessible via SSH passwordless. This requires running an SSH daemon on that Linux and allow an SSH key with e.g. `ssh-copy-id`. There are plenty of references online.
Stop the optolink2mqtt daemon you're running there, if any. Make sure nothing is using the serial port for communicating with your Viessmann device.

5. Install the optolink2mqtt Python program there. I suggest you to use the [PIP way](https://github.com/f18m/viessmann-optolink2mqtt#pypi-package) cause optolink2mqtt will need to be restarted several times by your AI agent and the Pypi approach is faster than Docker for that use case.

Finally run a prompt like the following one on your agent:

```
You are a skilled reverse engineer. 
I need to inspect/validate registers for my Viessmann device <DETAILS ABOUT YOUR DEVICE>.
This is the list of registers I want to inspect using the https://github.com/f18m/viessmann-optolink2mqtt/ project:
* <wishlist goes here; for each register specify what's the value you see in the physical display>

I have the register mapping file that should be valid for my device, but be prepared that the mappings it contains might not always be 100% accurate: [path for your downloaded copy of Viessmann registers Excel](https://github.com/f18m/viessmann-parameters-english/blob/main/Viessmann_Parameter_Adresses_EN_translated.xlsx).

Find out which registers really work for my device.
You can test each register with this procedure:
1. log over SSH to the device which has a serial port connected to the Viessmann heatpump, using `ssh -i <your-key> <IP-address-of-your-Raspberry/Linux-device>`
2. use the `source optolink2mqtt-venv/bin/activate && optolink2mqtt read-register --help` to learn how to read a register

You can browse Viessmann forums (https://community.viessmann.de/) to search for additional information.
```

With approach above I was able to map all registers I needed in a matter of few minutes !!! Amazing!