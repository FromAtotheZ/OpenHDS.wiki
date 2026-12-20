This is the install with a picture for each step. The full notes, with the way back and what to do if something
goes wrong, are in **[INSTALL.md](https://github.com/FromAtotheZ/OpenHDS/blob/main/release/INSTALL.md)**.

## You need two files

- **OWON's own `Scope.upp` for your model**: [[Getting OWON's firmware|Getting-OWON-firmware]] shows where to click.
- **The patcher page** `OpenHDS_patcher_build<N>.html` from the
  [latest release](https://github.com/FromAtotheZ/OpenHDS/releases/latest). It holds the patches for every model.

The release's other files: `OpenHDS-Desktop-windows.zip` and `OpenHDS-Desktop-linux-x86_64.tar.gz` are the
[[desktop app|Desktop-app]] (not needed to install),
and `patch-files-for-python_build<N>.zip` holds the same patches for the Python tool (not needed with the page).

Also: a USB cable and a charged battery, and a scope that already runs OWON's current version of its line (V2.5.1,
V4.7.1 or V8.8.2; see [[Models]]). If it shows an older version of the same line, install OWON's own file first, the
same way as in step 2 below. If it shows a newer version of the same line (V4.10.0, for example), tick the page's
box for a forced file and type your scope's version: [what that means](https://github.com/FromAtotheZ/OpenHDS/blob/main/release/INSTALL.md#if-your-scope-shows-a-newer-version-the-forced-file). **Read the warning there first: the screen may stay dark, so have OWON's file of your own version before you start.**

## Step 1: make the patched file

Open the patcher page in Firefox, Edge or Chrome (double-click the file). It works offline and sends nothing
anywhere. It lists the scopes it has patches for and the OWON file each one needs.

Click **Choose File** (1) and choose OWON's `Scope.upp`:

![The patcher page as it opens](https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/patcher_1_open.png)

The page recognises the model and checks the file. When the result is green, click **Save the patched Scope.upp**
(2). The saved file is also called `Scope.upp`: save it in another folder than OWON's, and keep OWON's file (it is
your way back).

![The patcher page after choosing OWON's HDS2202S file](https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/patcher_2_done.png)

**HDS272 V8 file:** the page asks which scope it is for. Pick yours (HDS272, HDS272S with OpenHDS, or HDS272S with
OWON's own firmware); the Save button comes after that. The same goes for the **HDS242 V8 file** since build 30469525:
HDS242, Hanmatek HO52 with OpenHDS, or HO52 with OWON's own firmware.

![The page asks which scope OWON's HDS272 V8 file is for](https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/patcher_3_choice.png)

**Red "Not done":** the file is not one the page has a patch for (another model, an older version, or a file that is
already patched). It makes nothing and lists the files it does patch.

![The page refuses a file it has no patch for](https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/patcher_4_not_done.png)

## Step 2: put it on the scope

1. **Copy off** what you want to keep from the scope's drive. An update empties the drive and resets the settings,
   as any OWON update does.
2. **Arm the update.** Connect the scope to the PC and hold **System** for about 4 seconds. The scope shows up on the
   PC as a USB drive and will install an update at its next start.

   Or with OWON's menu: press **System**, turn to page 2/2 with *1/2*, and press **USB** (1) until it shows **MSC**.
   **Do not press Default or Auto Calibration** (red): *Default* is the factory reset and erases the calibration.

   ![OWON's System menu, page 2/2: USB set to MSC](https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/owon_arm_usb.png)

   Then turn back to page 1/2, press *System*, turn to its page 2/2 and press **Upgrade** (2):

   ![OWON's System menu, its page 2/2: Upgrade](https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/owon_arm_upgrade.png)

3. **Copy** the patched `Scope.upp` to the top folder of the scope's drive. The name has to be `Scope.upp`.
4. **Restart:** eject the drive on the PC, switch the scope off and on, and leave it alone for about 15 seconds.

Three beeps and the scope starts as before: it refused the file and changed nothing (see [[FAQ]]).

## Step 3: check

Press **System**. With OpenHDS the menu opens as a list at the side of the screen:

![The System list of OpenHDS](https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/scope_system.png)

The pictures of the scope's screen come from the project's emulator, which shows the menus without traces.

## Updating to a newer build

The same steps, with the new release's patcher page and the same OWON file.

## Going back

Install OWON's own `Scope.upp` the same way. If the keys misbehave, start in safe mode first: hold **Back** while
switching on and keep it down for 10 seconds.

## With Python instead of a browser

Unzip `patch-files-for-python_build<N>.zip`, then
`python tools/fwpatch.py apply Scope.upp patches/<the file for your model>` writes `patched/Scope.upp`. Each file is
named after the model and the OWON file it needs, for example `HDS3202S_build<N>_needs-OWON-HDS3202S_V2.hdspatch`.
