A map of what OpenHDS changes on the scope, with links to the full descriptions in
[docs/USING.md](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/USING.md) and
[docs/DECODING.md](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/DECODING.md).

## List menus

Trigger, CH, Hori, Measure, Save and System open a list at the side of the screen in place of OWON's bar. Up / down
move, left / right change a value, right on a row ending in `>` opens a second list, Back closes.
[More](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/USING.md#the-list-menus)

<img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/scope_system.png" alt="The System menu as a list" width="480">

The pictures without traces come from the project's emulator, which shows the menus only.

## Decoding

DMX512 with RDM, UART / RS485, LIN, I2C, SPI, CAN, WS2812 and NEC infrared, decoded from the capture memory. The
decoder sits in the Save menu. The result is one line at the bottom edge of the plot; Details opens the values as a
list beside the waveform. A packet hunt repeats captures until a packet matches; a packet log keeps what went by.
[DECODING.md](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/DECODING.md)

| | | |
|---|---|---|
| <img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/decode_line.png" alt="A decode result: one line at the bottom edge of the plot" width="260"> | <img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/decode_bar.png" alt="The Decode soft keys" width="260"> | <img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/decode_details_dmx.png" alt="Details: the values as a list beside the waveform" width="260"> |
| The result: one line, the waveform stays clear | The Decode soft keys | Details: the values as a list |

These three are from a real HDS2202S decoding a DMX test frame from its own generator.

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
Safe mode also puts Screen memory back to Full and Menus back to List.

## Over USB

The whole sample memory (`:MEMory?`), the screen as a picture (`:SNAP?`), the decoder's report (`:DECode?`), the
multimeter's sensor and alarm (`:DECode SENsor ...`, `:DECode? S`), themes, remote keys and firmware updates. The
[[Desktop app|Desktop-app]] uses all of these.
