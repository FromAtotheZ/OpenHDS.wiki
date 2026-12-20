A map of what OpenHDS changes on the scope, with links to the full descriptions in
[docs/USING.md](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/USING.md) and
[docs/DECODING.md](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/DECODING.md).

## List menus

Trigger, CH, Hori, Measure, Save and System open a list at the side of the screen in place of OWON's bar. Up / down
move, left / right change a value, right on a row ending in `>` opens a second list, Back closes.
[More](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/USING.md#the-list-menus)

Since build 30214084 **Hori**, **CH** and **Trigger** give you the arrows first: one tap, and the arrows change the time
base and position, a channel's position and volts per division, or the trigger level, with the plot in full view.
Tapped again, Hori and Trigger open their list and CH changes to the other channel; **held** for half a second, each
opens its list. The System list's row **Menu keys** (List first) brings back the list at the first press.
[More](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/USING.md#hori-ch-and-trigger-arrows-first)

![Hori tapped once](https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/scope_menu_keys.png)

<img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/scope_system.png" alt="The System menu as a list" width="480">

The pictures without traces come from the project's emulator, which shows the menus only.

### F1 to F4 without a list

The four soft keys are quick keys on the plain scope screen (since build 30018518).

With cursors off: **F1** switches the cursors on, **F2** puts the time base and the horizontal position on the arrows
(up to build 30214084 the two were the other way round) and **F4** steps the trigger sweep (Auto, Normal, Single). The four names show on the bottom edge of the plot
for three seconds.

With cursors on (since build 30054796) the bottom edge shows the **cursor bar**, which stays: the cursor type and
the readings `A:`, `B:` and `d:` (the difference), each above its key. **F1** steps the type (CH1 voltage, CH2
voltage, time, off); **F2**, **F3** and **F4** give the arrows to cursor A, cursor B or both. **Back** switches the
cursors off, and F1 brings them back with the same type (since build 30469525).

![The cursor bar](https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/scope_cursor_bar.png)

More: [USING.md](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/USING.md#without-a-list-f1-to-f4).

## Decoding

DMX512 with RDM, UART / RS485, LIN, I2C, SPI, CAN, WS2812, NEC infrared and Modbus RTU, decoded from the capture
memory. The decoder sits in the Save menu. The result is one line at the bottom edge of the plot; Details opens the values as a
list beside the waveform. A packet hunt repeats captures until a packet matches; a packet log keeps what went by.
[DECODING.md](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/DECODING.md)

| | | |
|---|---|---|
| <img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/decode_line.png" alt="A decode result: one line at the bottom edge of the plot" width="260"> | <img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/decode_bar.png" alt="The Decode soft keys" width="260"> | <img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/decode_details_dmx.png" alt="Details: the values as a list beside the waveform" width="260"> |
| The result: one line, the waveform stays clear | The Decode soft keys | Details: the values as a list |

These three are from a real HDS2202S decoding a DMX test frame from its own generator.

- **DMX frames** (Screen memory = Strips): the refresh rate on the result line (`122.0Hz`), the frame's length and the
  time from break to break over USB; more than 512 slots and breaks under 1196 µs apart are marked.
- **Glitches**: pulses shorter than half a bit are counted ("3 glitches").
- **Time from the trigger** for every packet (Screen memory = Strips): in the Details title (`PACKET 2/3 -320us`)
  and in front of each packet line over USB and in DECODE.TXT (`trig=-320us`). A DMX capture that begins inside a
  frame is no longer read upside down now and then.
- **CAN** finds its polarity, so CANH on CH1 and CANL on CH2 (Source CH1-CH2) works; each bit is read at 75 %.
- **Analysis modes**: Meas marks values it cannot vouch for (`~` too few periods, `>` clipped); FFT has a Blackman
  window, THD and the five strongest peaks.
- **Tried on a real scope**: every one-wire protocol, played by the scope's own generator (`tools/gen_protocol_test.py`).

<img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/decode_fft_details.png" alt="FFT Details: the peak, THD and the five strongest peaks" width="480">

## Saving a waveform to a file

Since build 29977833 the file from **Save** > **File type** Wave > **Save file** (`wave1.csv` ... `wave4.csv`) holds
the capture as it was taken. OWON's own export loses two samples at every 600th row and ends in rows left over from
an earlier capture; OpenHDS writes every sample and stops where the capture ends: 3968 rows at 4K, 7968 at 8K.

To get the file onto the PC, switch **System** > **USB** to MSC, or leave the scope as it is and run
`python tools/usb_file.py wave1.csv`, or use the desktop app: Device dialog > Files > Fetch files…. More:
[USING.md](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/USING.md#saving-a-waveform-to-a-file).

## A spectrum and a Bode plot, each on its own screen

Since build 29930842. Open the Horizontal list (**Hori** held, or tapped twice) and step the row **XY / FFT / Bode**: Off is the scope screen, XY is OWON's XY
mode, and **FFT** and **Bode** open a plot that takes the whole screen. **Back** leaves it. The four soft keys under
the plot are its own: Run / Stop, Marker, Details, Settings.

| | |
|---|---|
| <img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/plot_fft.png" alt="The FFT screen: a spectrum with its peaks numbered" width="400"> | <img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/plot_bode_marker.png" alt="The Bode screen: gain and phase of a low-pass with a marker on its corner" width="400"> |
| **FFT**: the spectrum, live while it runs. Marker, scale, window and an average are in its settings. | **Bode** (models with a generator): gain and phase over frequency. Wire Gen Out to the circuit's input and CH1, the circuit's output to CH2, and press Run twice: the first press says that the generator's output goes on. |

On the Bode screen, with a marker on, the **up** arrow sweeps the decade around it in finer steps (or from marker A
to marker B), **down** sweeps the whole range again, and **Refine = Auto** in its settings adds points by itself
where the curve bends.

Since build 30025360 the Decode list's **Input** row says which channel has Gen Out and the circuit's input: CH1 (the
usual way) or CH2, with the output on the other one. A sweep that finds nothing on the output's channel now says
"no signal on CH2 (the output)" instead of showing that channel's noise as a curve.

The Bode screen has been tried with a plain wire as the circuit and with computed circuits in the emulator (the two
pictures are from the emulator), not yet on a real filter. [All of it, with the limits](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/DECODING.md#the-plot-screens-fft-and-bode).

## The multimeter

- **The meter screen**: a large reading, minimum / average / maximum, a bar, a trend and a log to a file, with its
  own list (METER) on any arrow key.
  [More](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/USING.md#the-multimeter-screen)

  | | |
  |---|---|
  | <img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/scope_meter.png" alt="The multimeter screen" width="320"> | <img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/scope_meter_list.png" alt="The METER list with the sensor and alarm rows" width="320"> |
  | The meter screen | Its METER list |

- **Sensors**: thermocouple, RTD, current clamp or shunt, dB, 4-20 mA loop in your own range and unit (with a loop
  warning), or Scale in your own unit. Numbers and units are typed on the scope with an on-screen keypad.
  [More](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/USING.md#sensors)

  | | |
  |---|---|
  | <img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/scope_keypad.png" alt="The number keypad" width="320"> | <img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/scope_keyboard.png" alt="The letter keyboard" width="320"> |
  | The keypad for numbers ([how](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/USING.md#typing-a-value-on-the-scope)) | The keyboard for a unit |

- **Limit alarm**: above, below or outside two limits; red reading, badge, beep.
  [More](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/USING.md#the-limit-alarm)
- **High-voltage warning**, on by default: from 60 V DC or 30 V AC (both settable) the reading turns red and the
  header says HIGH V; an overload in V counts too.
  [More](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/USING.md#the-high-voltage-warning)

  <img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/scope_meter_hv.png" alt="The meter at 123.40 V DC with the high-voltage warning" width="320">
- **On the scope screen**: Measure > Multimeter shows the reading as one line under the plot while you use the
  scope. [More](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/USING.md#the-multimeter-on-the-scope-screen)

  | | | |
  |---|---|---|
  | <img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/scope_measure_list.png" alt="The Measure list: Multimeter is the first row" width="260"> | <img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/scope_multimeter_list.png" alt="The MULTIMETER list" width="260"> | <img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/scope_meter_line.png" alt="The reading as one line on the scope screen" width="260"> |
  | Measure key: Multimeter is the first row, right arrow opens it | The MULTIMETER list: Show on screen, function, input, range | The reading at the bottom of the plot |

- The meter's COM jack and the probes' ground are not connected inside the scope.

<img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/scope_meter_sensor.png" alt="The multimeter with a sensor (Scale, in bar) and the limit alarm" width="480">

## Themes

Eight built-in colour themes and up to eight of your own (`THEME1.TXT` to `THEME8.TXT` on the scope's drive), made
with the [theme editor](https://github.com/FromAtotheZ/OpenHDS/blob/main/tools/theme_editor.html) or the desktop
app. [More](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/USING.md#themes)

| | |
|---|---|
| <img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/scope_theme1.png" alt="The Matrix theme" width="320"> | <img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/scope_theme2.png" alt="The Synthwave theme" width="320"> |
| Matrix | Synthwave |
| <img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/scope_theme3.png" alt="The Vaporwave theme" width="320"> | <img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/scope_theme4.png" alt="The Game Boy theme" width="320"> |
| Vaporwave | Game Boy |

All 15 themes, the eight built in and seven presets to load as your own:

<img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/themes/all_themes.png" alt="All themes" width="720">

How to put a preset on the scope: [themes/README.md](https://github.com/FromAtotheZ/OpenHDS/blob/main/themes/README.md).

<img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/theme_editor.png" alt="The theme editor in a browser" width="640">

The theme editor (a page in your browser): pick the colours and see them on a preview of the scope's screen, then save the theme as a file for the scope.

## Screen memory: Full or Strips

System list, Screen memory. **Strips** frees about 28 KB for features that need it (slow-time-base decoding, the
byte lane) but redraws the whole screen on every change, so keys feel slower. Use **Full** for everyday work.
[More](https://github.com/FromAtotheZ/OpenHDS#screen-memory-full-or-strips)

| | |
|---|---|
| <img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/scope_memory_full.png" alt="Screen memory: Full" width="320"> | <img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/scope_memory_strips.png" alt="Screen memory: Strips" width="320"> |
| Full | Strips |

## Safe mode

Hold **Back** while switching on and keep it down for 10 seconds: OpenHDS stays off until the next power-off.

Without a key held, the OpenHDS start screen shows until the scope is ready (since build 30153717; before, OWON's own
screens were up for the first ten seconds):

![The start screen](https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/start_screen.png)
Safe mode also puts Screen memory back to Full and Menus back to List.

## Over USB

The whole sample memory (`:MEMory?`), the screen as a picture (`:SNAP?`), the decoder's report (`:DECode?`), the
multimeter's sensor and alarm (`:DECode SENsor ...`, `:DECode? S`), themes, remote keys and firmware updates. The
scope also says what it has (`:DECode? C`), lists its menus' rows (`:DECode? R`), backs up its whole flash without
a probe (`:MEMory? F`, or `tools/usb_backup.py`), and plays a waveform from the PC in its generator (`:DECode GEN L`).
A malformed command no longer switches it off. The [[Desktop app|Desktop-app]] uses all of these; every command is in
[SCPI.md](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/SCPI.md).
