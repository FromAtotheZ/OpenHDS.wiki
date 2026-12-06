**OpenHDS** is a firmware patch and a set of tools for the OWON HDS200 / HDS300 handheld oscilloscopes: protocol
decoding on the scope, list menus, a reworked multimeter with sensors and a limit alarm, colour themes, a PC app
and an emulator.

It is unofficial: not made, endorsed or supported by OWON. **It contains no OWON firmware.** The patcher page
applies OpenHDS to OWON's own update file, which you download from OWON.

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

- **Only the HDS2202S has been tested.** The other models run the same program, but nobody has tried OpenHDS
  on their hardware yet.
- A failed install can leave the scope dark. It then has to be opened and written back with a debug probe
  ([RECOVERY.md](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/RECOVERY.md)).
- You use it at your own risk; read the
  [disclaimer](https://github.com/FromAtotheZ/OpenHDS#disclaimer).

## Questions and reports

- Questions and ideas: [Discussions](https://github.com/FromAtotheZ/OpenHDS/discussions)
- Something does not work, or you tried it on your model:
  [new issue](https://github.com/FromAtotheZ/OpenHDS/issues/new/choose)

The full documentation lives in the repository ([README](https://github.com/FromAtotheZ/OpenHDS#readme),
[docs/](https://github.com/FromAtotheZ/OpenHDS/tree/main/docs)); this wiki is a short guide that points into it.
