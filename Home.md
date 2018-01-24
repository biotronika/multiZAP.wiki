## Supported bioZAP commands

**freq** \<frequency> \<period_sec> - Generate signal eg. **freq 783** = 7.83Hz, **freq 100000** = 1kHz. Period in seconds 120 = 2min.

**rec** - Similar to freq

**sin** - Similar to freq

**ls** \< |-n> - List therapy script. -n switch shows commands list with memory addresses

**mem** - Save instructions to EEPROM memory. Return from memory mode by @

**rm** - Remove script therapy from EEPROM memory

**wait** \<milliseconds> - Wait milliseconds eg. **wait 1000** = 1s.

**beep** \<milliseconds> - Use voice signal.

**off** - Turn off

**bat** - Get battery voltage

???**cbat** \<voltage> - Calibrate battery  - TO REMOVE

**pbar** \<percent> \<left_time_sec>- Setup program progress bar on LCD screen.

### VERSION: 2018-01-21

**:<label_number>** \<counter| > - Label number 1..9 and its jump counter. Label without counter supports unlimited jumps quantity.

**jump** \<label_number> - 1..9 number of label

### VERSION: 2018-01-28

TODO: **vmin** \<50..400> - Calibrate vmin voltage: 0.5 - 4V

TODO: **vampl** \<100..800> - Calibrate pk-pk voltage: 1 - 8V

**pin3** < |0|1|in> - Change state or mode of soket pin3 0=off/out-mode (0V), 1=on/out-mode (5V), none=reverse state, in=change pin to input. See: jump3, njump3

TODO: **jump3** \<label_number> - Jump to label when pin3 is in high state (5V). Label counter must be great then 0 or -1.

TODO: **njump3** \<label_number> - Do not jump to label when pin3 is in high state (5V). Label counter must be great then 0 or -1.

TODO: **scan**

