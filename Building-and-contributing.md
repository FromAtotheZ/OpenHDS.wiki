## Building it yourself

- [docs/SETUP.md](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/SETUP.md): from a fresh checkout to a built
  package, the tests, the emulator and the app. The build takes the stock program from your own copy of OWON's
  file; the repository holds none of it.
- [docs/TOOLS.md](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/TOOLS.md): what each tool is for and how
  to start it.
- [docs/CONTINUING.md](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/CONTINUING.md): how the patch is put
  together, what is known about the scope, the rules that keep a scope alive, and what is still open.
- The emulator ([tools/emu/](https://github.com/FromAtotheZ/OpenHDS/tree/main/tools/emu)) boots the firmware on
  the PC and shows its screen. Every build was run there before it went on a scope.

  <img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/emulator_window.png" alt="A picture from the emulator, with its note strip" width="480">

  The emulator draws the scope's menu layer; a plain dotted grid stands in for the traces, and the strip at the
  bottom says so.

## Contributing

- **Reports from your model** help most right now: the
  [model report form](https://github.com/FromAtotheZ/OpenHDS/issues/new?template=model_report.yml).
- **Bugs**: the [bug form](https://github.com/FromAtotheZ/OpenHDS/issues/new?template=bug_report.yml).
- **Ideas and questions**: [Discussions](https://github.com/FromAtotheZ/OpenHDS/discussions).
- **Pull requests** are welcome. Please run the host tests (`python fw/test/run_tests.py`) and, for the app, its
  tests, and say whether you tried the change on a scope (which model) or only in the emulator.

Please never add OWON's firmware or anything taken from it: no update files, images, patched images, decompiled
code or dumps of its texts. Recordings of a real bus with real device IDs do not belong here either.
