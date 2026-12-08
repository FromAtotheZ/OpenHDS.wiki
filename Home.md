**OpenHDS gets more out of your OWON HDS200 / HDS300 handheld oscilloscope**: protocol decoding on the scope,
menus as easy lists, a reworked multimeter with sensors and a limit alarm, colour themes, and a desktop app.
Free and open source.

You add it to OWON's own firmware file for your scope with the patcher page, offline in your browser, and install it
like any OWON update. Installing OWON's file again takes you back.

| | |
|---|---|
| <img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/decode_details_dmx.png" alt="Decoded DMX values as a list beside the waveform" width="360"> | <img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/scope_meter_sensor.png" alt="The multimeter screen with a sensor and the limit alarm" width="360"> |
| Decoding on the scope (a real HDS2202S) | The multimeter with a sensor and a limit alarm |
| <img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/scope_system.png" alt="The System menu as a list" width="360"> | <img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/scope_meter_line.png" alt="The multimeter reading as one line on the scope screen" width="360"> |
| OWON's menus as lists | The multimeter's reading while you use the scope |

![The desktop app: a capture with its decoded packets](https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/app_capture.png)

The desktop app on its simulated scope.

## Start here

1. **[[Models]]**: is your scope one of them.
2. **[[Getting OWON's firmware|Getting-OWON-firmware]]**: downloading OWON's own file for your model, step by step.
3. **[[Installing]]**: the patcher page and the update, in short.
4. **[[Using OpenHDS|Using-OpenHDS]]**: what changes on the scope, and where to read more.
5. **[[FAQ]]**: three beeps, slow keys, safe mode, the way back.

Also: the **[[Desktop app|Desktop-app]]** and **[[Building and contributing|Building-and-contributing]]**.

## Before you install

- **Developed and used on the HDS2202S, and working on an HDS242S** by a user's [report](https://github.com/FromAtotheZ/OpenHDS/issues/2). The other
  models run the same program and should work: a report from yours helps.
- **Going back** is installing OWON's own file; **safe mode** (hold Back while switching on) starts the scope without
  OpenHDS. Should an install ever leave a scope dark, it can be written back with a debug probe
  ([RECOVERY.md](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/RECOVERY.md)).
- OpenHDS is an independent project, not made or supported by OWON, and comes as is
  ([disclaimer](https://github.com/FromAtotheZ/OpenHDS#disclaimer)).

## Questions and reports

- Questions and ideas: [Discussions](https://github.com/FromAtotheZ/OpenHDS/discussions)
- Something does not work, or you tried it on your model:
  [new issue](https://github.com/FromAtotheZ/OpenHDS/issues/new/choose)

The full documentation lives in the repository ([README](https://github.com/FromAtotheZ/OpenHDS#readme),
[docs/](https://github.com/FromAtotheZ/OpenHDS/tree/main/docs)); this wiki is a short guide that points into it.
