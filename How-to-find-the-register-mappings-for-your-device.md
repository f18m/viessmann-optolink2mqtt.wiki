# How to find all registers for your Viessmann device

Remember that all the sequence below is a sort of reverse-engineering. There is no garantuee that everything will work fine, you will need to try and experiment a bit!

Steps by step:

1. Install via Python or docker this project `viessmann-optolink2mqtt`. Check the [README](https://github.com/f18m/viessmann-optolink2mqtt/blob/main/README.md) for more details. 

2. Run the `read-register` helper on the address `0x00F8`:

```
$ optolink2mqtt read-register 0x00F8 8
```

or 

```
docker run --rm --device=/dev/ttyUSB0 \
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

