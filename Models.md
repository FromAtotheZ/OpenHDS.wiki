OWON's current firmware files for these models are basically one file under different names. The program inside
is the same in all of them, byte for byte, and each scope works out at start which model it is. Within one version
line (V2, V4 or V8) the files differ only in the model name; between the lines only the part for the scope's signal
hardware (its FPGA) differs, and OpenHDS leaves that part as it is. So OpenHDS is the same on every model, the
patcher page makes it from OWON's own file for yours, and it should work on all of them.

| Model | OWON's current firmware | Status |
|---|---|---|
| HDS2202S | V2.5.1 | **tested**: developed and used on one of these |
| HDS3202S, HDS2202 | V2.5.1 | should work: the same file as the HDS2202S's but for the name |
| HDS2102S | V4.7.1 | **works**: installed by a user, who reported back ([report](https://github.com/FromAtotheZ/OpenHDS/issues/21)) |
| Hanmatek HO102S (an HDS2102S inside) | V4.7.1 (the HDS2102S's file) | **works**: installed by its owner, who reported back ([report](https://github.com/FromAtotheZ/OpenHDS/issues/24)) |
| HDS2102, HDS310S | V4.7.1 | should work: the same file as the HDS2102S's but for the name |
| HDS242S | V8.8.2 | **works**: installed by a user, who reported back ([report](https://github.com/FromAtotheZ/OpenHDS/issues/2)) |
| HDS242 | V8.8.2 | **works**: installed by a user, who reported back ([report](https://github.com/FromAtotheZ/OpenHDS/issues/13)) |
| HDS272 | V8.8.2 | **works**: installed by a user, who reported back ([report](https://github.com/FromAtotheZ/OpenHDS/issues/22)) |
| HDS307S | V8.8.2 | should work: the same file as the HDS242S's but for the name |
| HDS272S, only one that already shows V8.x | V8.8.2 (made from the HDS272's file) | should work: the same file as the HDS272's but for the name |
| Hanmatek HO52, only one that already shows V8.x | V8.8.2 (made from the HDS242's file) | **works**: installed by its owner, who reported back ([report](https://github.com/FromAtotheZ/OpenHDS/discussions/18)) |

**Check your version** on the About page of the System menu. Its first number must be the one in the table (2, 4
or 8). If it is an older version of the same line (for example V2.3.0), install OWON's own current file first.
If it is a newer version of the same line (for example V4.10.0), the patcher page can make a
[forced file](https://github.com/FromAtotheZ/OpenHDS/blob/main/release/INSTALL.md#if-your-scope-shows-a-newer-version-the-forced-file). **Read the warning there first: the screen may stay dark, so have OWON's file of your own version before you start.**

<img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/owon_about.png" alt="OWON's About page: model and version" width="480">

The patcher page lists the same scopes, each with the OWON file it needs, and picks the right patch by itself:

<img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/patcher_1_open.png" alt="The patcher page lists the scopes and OWON's files" width="560">

**Another scope sold under another brand's name?** Give the patcher page (build 30469525 or newer) the update file of your own seller. If it
is one of OWON's files under another name, the page makes the OpenHDS file with your scope's name in it; if not, it says so
and shows what to put in a report.

**Experimental:** builds for the newer board with 1 MB of flash. The one for the HDS242S on V11.0.0 works on one,
installed by its owner ([report](https://github.com/FromAtotheZ/OpenHDS/issues/10)); the one for the HDS320S on
V6.1.0 has run in an emulator only. A failed install needs a debug probe to recover, so they are for someone who has
one and has read out the scope's flash first. The HDS242S V11.0.0 entry also needs a
stock package made from a flash backup, because OWON offers no V11 file. See
[INSTALL.md, "Which scopes"](https://github.com/FromAtotheZ/OpenHDS/blob/main/release/INSTALL.md#which-scopes).

**Experimental: older firmware.** Scopes still on an older version run an older program, and a scope takes only files
of its own first version number, so they cannot move to V8. Since 2026-12-20 the patcher page also patches OWON's files
for these versions:

| Scope | Version on its About page | OWON's file (entry on OWON's download page) |
|---|---|---|
| HDS2102S, HDS2102 | V1.5.1 | HDS2102Sv1.5.1, HDS2102v1.5.1 |
| HDS2102S, HDS2102 | V2.0.4 | HDS2102S_v2.0.4, HDS2102_v2.0.4 |
| HDS242S, HDS242, HDS272S, HDS272 | V3.3.3 | HDS242SV3, HDS242V3, HDS272SV3, HDS272V3 |
| HDS242S, HDS242, HDS272S, HDS272 | V4.6.1 | HDS242SV4, HDS242V4, HDS272SV4, HDS272V4 |
| HDS242S, HDS242, HDS272S, HDS272 | V5.7.1 | HDS242Sv5.7.1, HDS242v5.7.1, HDS272Sv5.7.1, HDS272v5.7.1 |
| HDS242S, HDS242, HDS272S, HDS272 | V6.1.0 | HDS242Sv6.1.0, HDS242v6.1.0, HDS272Sv6.1.0, HDS272v6.1.0 |

All of these have run in an emulator only; nobody has installed one. A failed install needs a debug probe to recover, so
they are for someone who has one and has read out the scope's flash first. The PC app does not know these versions yet.
Details: [INSTALL.md, "Which scopes"](https://github.com/FromAtotheZ/OpenHDS/blob/main/release/INSTALL.md#which-scopes).

**Not supported:** versions that OWON offers no download of, such as the HDS272S on V7.x: the patcher page needs OWON's
own file of exactly the version the scope runs. An HDS272S on V6 refuses the V8 files ("upgrade error 4") and stays as
it is; for it, use the V6.1.0 entry above.

**The HDS272S on V8:** for OWON's HDS272 V8 file the patcher page asks which scope it is for: the HDS272 with
OpenHDS, the HDS272S with OpenHDS, or the HDS272S with OWON's own firmware (the way back).

**The Hanmatek HO52** is an OWON inside (`HDS252_1`). For OWON's HDS242 V8 file the patcher page (build 30469525 or
newer) asks which scope it is for: the HDS242, the HO52 with OpenHDS, or the HO52 with OWON's own firmware V8.8.2. If
your HO52 shows an older V8.x, install that last one first.

## Tried it on another model?

Please tell us, good or bad, with the
[model report form](https://github.com/FromAtotheZ/OpenHDS/issues/new?template=model_report.yml). Reports are
listed under the [model report](https://github.com/FromAtotheZ/OpenHDS/issues?q=label%3A%22model+report%22)
label.

How to download OWON's file for your model: [[Getting OWON's firmware|Getting-OWON-firmware]]. The exact file each
patch needs: [release/models.md](https://github.com/FromAtotheZ/OpenHDS/blob/main/release/models.md).
