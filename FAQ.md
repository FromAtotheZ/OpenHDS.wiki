### Does this contain OWON's firmware?

No. The patcher page and the `.hdspatch` files hold only what OpenHDS adds. You supply OWON's own update file, and
the page checks that it is exactly the file the patch was made for.

### Which files do I download from a release?

Only `OpenHDS_patcher_build<N>.html`. With OWON's own `Scope.upp` for your model, that is all you need: the page
holds the patches for every model. `OpenHDS-Desktop-windows.zip` and
`OpenHDS-Desktop-linux-x86_64.tar.gz` are the PC app (optional), and
`patch-files-for-python_build<N>.zip` holds the same patches for the Python tool (not needed with the page).

### Where do I get OWON's firmware?

From OWON's download page; [[Getting OWON's firmware|Getting-OWON-firmware]] shows it step by step.

### The scope beeped three times and started as before.

It refused the file: a wrong model, a wrong version or a damaged copy. Nothing was changed. Check the model and
version on the About page against [[Models]], and make the file again from OWON's matching `Scope.upp`.

<img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/owon_about.png" alt="OWON's About page: model and version" width="420">

### The patcher page says "Not done".

It tells you what is wrong with the file you chose and makes nothing. Usually it is another model's or another
version's file. It lists the files it does patch.

<img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/patcher_4_not_done.png" alt="The patcher page refuses a file it has no patch for" width="480">

### Keys and menus feel slow.

Screen memory is probably set to **Strips**: then every change redraws the whole screen, close to a second from key
to picture. Set it back to **Full** in the System list (Screen memory) unless a feature asks for Strips.

<img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/scope_memory_strips.png" alt="The System list: Screen memory set to Strips" width="420">

### A menu or a key misbehaves.

Start in **safe mode**: hold **Back** while switching on and keep it down for 10 seconds. OpenHDS stays off until
the next power-off, and Screen memory and Menus go back to Full and List. Then please
[report it](https://github.com/FromAtotheZ/OpenHDS/issues/new?template=bug_report.yml).

### How do I go back to OWON's firmware?

Install OWON's own `Scope.upp` the same way you installed OpenHDS ([[Installing]]). For an HDS272S on V8 use the
patcher page's third choice for OWON's HDS272 V8 file.

### My files and settings are gone after the install.

An install over OWON's firmware empties the scope's drive and resets the settings, as any OWON update does. Copy off
what you want to keep before installing.

### The screen stays dark after an install.

The main program was not written properly, and this cannot be repaired over USB. It has to be written back with a
debug probe on the scope's SWD pins: [RECOVERY.md](https://github.com/FromAtotheZ/OpenHDS/blob/main/docs/RECOVERY.md),
part 5 A. Please also tell us in an issue.

### Are the multimeter's COM and the probe grounds connected?

No. They are not connected inside the scope. Stay within the voltage ratings printed on the scope.

### Where are the languages other than English?

The patch removes them to make room in the scope's flash.

### Windows warns about the desktop app.

The program is not signed, so Windows warns about an unknown publisher the first time.

### My question is not here.

Ask in [Discussions](https://github.com/FromAtotheZ/OpenHDS/discussions/categories/q-a).
