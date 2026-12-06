OWON's current firmware for the whole HDS200 / HDS300 family runs one and the same program; each scope decides
at run time which model it is. OpenHDS patches that program, so the patcher page makes it for each model from
OWON's own file for that model.

| Model | OWON's current firmware | Status |
|---|---|---|
| HDS2202S | V2.5.1 | **tested**: developed and used on one of these |
| HDS3202S, HDS2202 | V2.5.1 | not tested; the same FPGA design as the HDS2202S |
| HDS2102S, HDS2102, HDS310S | V4.7.1 | not tested; 100 MHz board with its own FPGA design |
| HDS242S, HDS242, HDS272, HDS307S | V8.8.2 | not tested; older board generation with its own FPGA design |
| HDS272S, only one that already shows V8.x | V8.8.2 (made from the HDS272's file) | not tested; OWON offers no HDS272S V8 file |

**Check your version** on the About page of the System menu. Its first number must be the one in the table (2, 4
or 8). If it is an older version of the same line (for example V2.3.0), install OWON's own current file first.

<img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/owon_about.png" alt="OWON's About page: model and version" width="480">

The patcher page lists the same scopes, each with the OWON file it needs, and picks the right patch by itself:

<img src="https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/patcher_1_open.png" alt="The patcher page lists the scopes and OWON's files" width="560">

**Not supported:** scopes still on older firmware (HDS2102(S) V1.x or V2.0.x, HDS242/272 V3 to V6). A scope takes
only files of its own first version number, so these cannot move to V8 either. An HDS272S on V6 refuses the files
("upgrade error 4") and stays as it is.

**The HDS272S on V8:** for OWON's HDS272 V8 file the patcher page asks which scope it is for: the HDS272 with
OpenHDS, the HDS272S with OpenHDS, or the HDS272S with OWON's own firmware (the way back).

## Tried it on a model that is not tested?

Please tell us, good or bad, with the
[model report form](https://github.com/FromAtotheZ/OpenHDS/issues/new?template=model_report.yml). Reports are
listed under the [model report](https://github.com/FromAtotheZ/OpenHDS/issues?q=label%3A%22model+report%22)
label.

How to download OWON's file for your model: [[Getting OWON's firmware|Getting-OWON-firmware]]. The exact file each
patch needs: [release/models.md](https://github.com/FromAtotheZ/OpenHDS/blob/main/release/models.md).
