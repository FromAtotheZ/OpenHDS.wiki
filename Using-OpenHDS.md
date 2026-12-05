A map of what OpenHDS changes on the scope, with links to the full descriptions in
[docs/USING.md](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/USING.md) and
[docs/DECODING.md](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/DECODING.md).

## List menus

Trigger, CH, Hori, Measure, Save and System open a list at the side of the screen in place of OWON's bar. Up / down
move, left / right change a value, right on a row ending in `>` opens a second list, Back closes.
[More](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/USING.md#the-list-menus)

![The System menu as a list](https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/scope_system.png)

## Decoding

DMX512 with RDM, UART / RS485, LIN, I2C, SPI, CAN, WS2812 and NEC infrared, decoded from the capture memory. The
decoder sits in the Save menu. The result is one line at the bottom edge of the plot; Details opens the values as a
list beside the waveform. A packet hunt repeats captures until a packet matches; a packet log keeps what went by.
[DECODING.md](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/DECODING.md)

## The multimeter

- **The meter screen**: a large reading, minimum / average / maximum, a bar, a trend and a log to a file, with its
  own list (METER) on any arrow key.
  [More](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/USING.md#the-multimeter-screen)
- **Sensors**: thermocouple, RTD, current clamp or shunt, dB, 4-20 mA loop, or Scale in your own unit.
  [More](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/USING.md#sensors)
- **Limit alarm**: above, below or outside two limits; red reading, badge, beep.
  [More](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/USING.md#the-limit-alarm)
- **On the scope screen**: Measure > Multimeter shows the reading as one line under the plot while you use the
  scope. [More](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/USING.md#the-multimeter-on-the-scope-screen)
- The meter's COM jack and the probes' ground are not connected inside the scope.

![The multimeter with a sensor and the limit alarm](https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/scope_meter_sensor.png)

## Themes

Eight built-in colour themes and up to eight of your own (`THEME1.TXT` to `THEME8.TXT` on the scope's drive), made
with the [theme editor](https://github.com/FromAtotheZ/OpenHDS/blob/main/tools/theme_editor.html) or the desktop
app. [More](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/USING.md#themes)

## Screen memory: Full or Strips

System list, Screen memory. **Strips** frees about 28 KB for features that need it (slow-time-base decoding, the
byte lane) but redraws the whole screen on every change, so keys feel slower. Use **Full** for everyday work.
[More](https://github.com/FromAtotheZ/OpenHDS#screen-memory-full-or-strips)

## Safe mode

Hold **Back** while switching on and keep it down for 10 seconds: OpenHDS stays off until the next power-off.
Safe mode also puts Screen memory back to Full and Menus back to List.

## Over USB

The whole sample memory (`:MEMory?`), the screen as a picture (`:SNAP?`), the decoder's report (`:DECode?`), the
multimeter's sensor and alarm (`:DECode SENsor ...`, `:DECode? S`), themes, remote keys and firmware updates. The
[[Desktop app|Desktop-app]] uses all of these.
