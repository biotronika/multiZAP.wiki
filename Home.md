## Supported bioZAP commands

**freq** \<frequency> \<period>

**rec** - similar to freq

**sin** - similar to freq

**ls** \< |-n> - list therapy script. -n switch shows commands list with memory addresses

**mem** - save instructions to EEPROM memory. Return from memory mode by @

**rm** - remove script therapy from EEPROM memory

**wait** \<milliseconds> - wait 

**beep** \<milliseconds> - Use signal

**off** - Turn off

**bat** - Get battery voltage

???**cbat** \<voltage> - Calibrate battery  - TO REMOVE

**pbar** \<percent> \<left_time_sec>- Setup program progress bar on LCD screen.

### VERSION: 2018-01-21

**:<label_number>** \<counter| > - Label number 1..9 and it's jumps' counter. Label without counter supports unlimited jumps quantity.

**jump** \<label_number> - 1..9 number of label

TODO: **vmin** \<50..400> - Calibrate vmin voltage: 0.5 - 4V

TODO: **vampl** \<100..800> - Calibrate pk-pk voltage: 1 - 8V

TODO: **pin3** <0|1> - Change state of pin3

TODO: **scan**

