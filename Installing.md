This is the short version. The full steps, with the table of OWON files and the risks, are in
**[INSTALL.md](https://github.com/FromAtotheZ/OpenHDS/blob/main/release/INSTALL.md)**: read it before your first
install.

## You need

- OWON's own `Scope.upp` for your model, from [OWON's download page](https://en.owon.com.cn/download.html):
  **[[Getting OWON's firmware|Getting-OWON-firmware]]** shows where to click.
- The patcher page `OpenHDS_patcher_build<N>.html` from the
  [latest release](https://github.com/FromAtotheZ/OpenHDS/releases/latest), and Firefox, Edge or Chrome.
- A USB cable and a charged battery.

## Steps

1. **Current OWON version first.** The scope must already run OWON's current version of its line (V2.5.1, V4.7.1
   or V8.8.2). The patch replaces the main program only, not the FPGA part.
2. **Make the patched file.** Open the patcher page (it works offline and sends nothing anywhere), choose OWON's
   `Scope.upp`, save the result in another folder. Keep OWON's file: you need it to go back.
3. **Copy off** what you want to keep from the scope's drive. An update empties the drive and resets the
   settings, as any OWON update does.
4. **Arm the update:** connect the scope to the PC and hold **System** for about 4 seconds. The scope shows up as a
   USB drive.
5. **Copy** the patched file to the top folder of that drive, named `Scope.upp`.
6. **Restart:** eject the drive, switch the scope off and on, and leave it alone for about 15 seconds.
7. **Check:** press **System**. With OpenHDS the menu opens as a list at the side of the screen.

Three beeps and the scope starts as before: it refused the file and changed nothing (see [[FAQ]]).

With Python instead of a browser: `python tools/fwpatch.py apply Scope.upp <the .hdspatch for your model>`.

## Updating to a newer build

The same steps, with the new release's patcher page and OWON's same file.

## Going back

Install OWON's own `Scope.upp` the same way. If the keys misbehave, start in safe mode first: hold **Back** while
switching on and keep it down for 10 seconds.
