A PC app for the scope: live view, recordings with DMX / RDM timing and voltage checks, the scope's screen and keys,
multimeter (with a Sensors panel) and generator pages, a Themes page, and firmware updates. It decodes the same
eight protocols as the scope and has a simulated scope, so you can try it without hardware.

![The desktop app: a capture with its decoded packets](https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/app_capture.png)

## Without Python (Windows)

1. Download `OpenHDS-Desktop-windows.zip` from the
   [latest release](https://github.com/FromAtotheZ/OpenHDS/releases/latest) and unzip it anywhere.
2. Start `OpenHDS-Desktop\OpenHDS-Desktop.exe`. Add `--sim` to try it with the simulated scope.
3. For a real scope, install the WinUSB driver once with Zadig, as the
   [app's README](https://github.com/FromAtotheZ/OpenHDS/blob/main/desktop/README.md) describes.

The program is not signed, so Windows warns about an unknown publisher the first time. If it does not start, look
at `logs\OpenHDS-Desktop-start.log` beside the program.

## With Python

From a checkout of the repository: [desktop/README.md](https://github.com/FromAtotheZ/OpenHDS/blob/main/desktop/README.md).

## Models

It works with every model on the [[Models]] page: it shows the model, uses that model's time bases, and leaves out
the generator where there is none. It was checked against one real HDS2202S; the other models only in its simulator.
