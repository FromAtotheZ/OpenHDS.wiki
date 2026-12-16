A PC app for the scope: live view, recordings with DMX / RDM timing and voltage checks, the scope's screen and keys,
multimeter (with a Sensors panel) and generator pages, a Themes page, and firmware updates. It decodes the same
nine protocols as the scope (Modbus RTU too) and has a simulated scope, so you can try it without hardware.

![The desktop app: a capture with its decoded packets](https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/app_capture.png)

## The pages

All pictures are of the app on its simulated scope (start it with `--sim`); the bus, the device IDs and the readings
are made up by the simulator.

**Oscilloscope** (called Bench before December 2026): a capture loop with the bytes under the waveform and the packet list (above), and statistics of timing
and voltage against the limits, with the latest reply opened:

<img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/app_stats.png" alt="The Oscilloscope page: timing and voltage statistics against the limits" width="720">

**Remote**: the scope's own screen and keys. Each key you press goes to the scope, and a new picture of its screen
follows. (On the simulated scope the picture is the simulator's own drawing.)

<img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/app_remote.png" alt="The Remote page: the scope's screen and keys" width="720">

**Multimeter**: the reading, MIN / AVG / MAX, a trend and a log to a file; on the right the meter's function, input
and range, Hold and Relative, and the **Sensors** panel that sets the scope's sensor and limit alarm (here Scale,
2 × reading in bar, alarm outside 1 to 3). For a 4-20 mA sensor it has the scope's rows: Range low, Range high,
Unit, Low current and High current. Its Scope screen section switches Show on screen (the meter's reading on the
scope screen) on and off:

<img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/app_meter.png" alt="The Multimeter page with the Sensors panel" width="720">

**Generator**: waveform and parameters with their limits, the output switch, a drawing of what is set, and the
DMX / RDM test frames of the patched firmware:

<img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/app_generator.png" alt="The Generator page" width="720">

**Themes**: the scope's own theme slots and the built-in themes, an editor with readability warnings, a preview of
the scope's screen, and Preview / Save to the scope:

<img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/app_themes.png" alt="The Themes page" width="720">

**Spectrum**: the capture's spectrum with windows, averaging, a peak table, THD, SINAD and ENOB.

**Bode plot**: a frequency sweep with the scope's generator (CH1 its output, CH2 the circuit's), gain and phase, the
corner or notch frequency and the margins. It asks before switching the generator on and puts every setting back. The plot keeps still while the
points come in (the frequency axis is the sweep's whole span from the first point).

**Compact mode**: *Compact* at the bottom left makes a small window. Its *Show* menu picks what each page keeps:
the multimeter's reading alone makes a small voltage display; the Oscilloscope page keeps its controls, picture or
packet line, the Generator its output or preview, the Bode plot its gain or phase. The choice is kept per page.

**Multimeter, more**: HOLD that the app keeps (Delayed, Stable, Auto) and a log that writes on a change, stops after a
set time, and ends with a summary line.

**Device dialog**: besides the update, *Scope menus* (every list of the scope as it shows it), *Backup* (the scope's
whole flash, read twice, kept on your PC: do not share it) and *SCPI bridge* (a local port, 127.0.0.1:5025, for pyvisa
and your own scripts, through the app's own safety checks; off until you switch it on).

**Firmware update** (*Device* at the bottom left, then *Update firmware*): installs a `Scope.upp` over USB. It checks the package, makes the
scope a drive, copies the file, waits for the restart and compares the build number:

<img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/app_update.png" alt="The firmware update dialog" width="720">

## Without Python (Windows)

1. Download `OpenHDS-Desktop-windows.zip` from the
   [latest release](https://github.com/FromAtotheZ/OpenHDS/releases/latest) and unzip it anywhere.
2. Start `OpenHDS-Desktop\OpenHDS-Desktop.exe`. Add `--sim` to try it with the simulated scope.
3. For a real scope, install the WinUSB driver once with Zadig, as the
   [app's README](https://github.com/FromAtotheZ/OpenHDS/blob/main/desktop/README.md) describes.

The program is not signed, so Windows warns about an unknown publisher the first time. If it does not start, look
at `logs\OpenHDS-Desktop-start.log` beside the program.

## Without Python (Linux)

For a 64-bit PC with Ubuntu 22.04, Debian 12, Fedora 36 or newer.

1. Download `OpenHDS-Desktop-linux-x86_64.tar.gz` from the
   [latest release](https://github.com/FromAtotheZ/OpenHDS/releases/latest) and unpack it anywhere:
   `tar xf OpenHDS-Desktop-linux-x86_64.tar.gz`
2. In the folder `OpenHDS-Desktop`, run `./install.sh` once. It asks for your password and installs the USB rule,
   without which only root may open the scope, and puts the app into the menu. Plug the scope in again afterwards.
3. Start `./OpenHDS-Desktop`. Add `--sim` to try it with the simulated scope; that needs no step 2.

It has been tried with a simulated scope on a virtual USB bus, the firmware update included, but **not yet with a real
scope on a Linux PC**. If you do, please
[say how it went](https://github.com/FromAtotheZ/OpenHDS/discussions).

## With Python

From a checkout of the repository: [desktop/README.md](https://github.com/FromAtotheZ/OpenHDS/blob/main/desktop/README.md).

## Models

It works with every model on the [[Models]] page: it shows the model, uses that model's time bases, and leaves out
the generator where there is none. It was checked against one real HDS2202S, and a user has reported it
working with an HDS242S; the other models only in its simulator.
