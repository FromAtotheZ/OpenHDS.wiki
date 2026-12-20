OpenHDS is applied to **OWON's own update file for your model**, so you need that file first. This page shows how to
find it on OWON's site (as the site looks in December 2026), and how to check you have the right one.

## 1. Check your scope

On the scope, open the **About** page: press *System*, then the soft key *System*, turn to page 2/2 with *1/2*, and
press **About** (1). Note the **model** and the **version**, for example HDS2202S, V2.5.1.

![OWON's About page: model and version](https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/owon_about.png)

(The picture comes from the project's emulator; the serial number is hidden here. Please don't post yours.)

The first number of the version (2, 4 or 8) is the line your scope belongs to; it decides which file you
download. If your version is not on the [[Models]] page, OpenHDS does not support your scope.

## 2. Find the file on OWON's site

Open **[en.owon.com.cn/download.html](https://en.owon.com.cn/download.html)** and scroll down to **Exact Search**.

![OWON's download page with the boxes filled in for an HDS2202S](https://raw.githubusercontent.com/FromAtotheZ/OpenHDS/main/docs/img/owon_download.png)

1. First box: **Digital Oscilloscope**.
2. Second box: **Handheld Oscilloscope**.
3. Third box: **your model**, from the table below.
4. Last box: **type the version from the table, and only that**: `V2`, `V4` or `V8` (lower case works too). A full
   name such as `HDS272_V8` or `V2.5.1` finds nothing.
5. Open the tab **Latest Firmware**. It shows one entry, for example `HDS2202S_V2`.
6. Click the **download button** at the right of that entry.

| Your scope | 3: model to choose | 4: type | 5: the entry | Version inside |
|---|---|---|---|---|
| HDS2202S | HDS2202S | `V2` | HDS2202S_V2 | V2.5.1 |
| HDS3202S | HDS3202S | `V2` | HDS3202S_V2 | V2.5.1 |
| HDS2202 | HDS2202 | `V2` | HDS2202_V2 | V2.5.1 |
| HDS2102S | HDS2102S | `V4` | HDS2102S_V4 | V4.7.1 |
| HDS2102 | HDS2102 | `V4` | HDS2102_V4 | V4.7.1 |
| HDS310S | HDS310S | `V4` | HDS310S_V4 | V4.7.1 |
| HDS242S | HDS242S | `V8` | HDS242S_V8 | V8.8.2 |
| HDS242 | HDS242 | `V8` | HDS242_V8 | V8.8.2 |
| HDS272 | HDS272 | `V8` | HDS272_V8 | V8.8.2 |
| HDS307S | HDS307S | `V8` | HDS307S_V8 | V8.8.2 |
| HDS272S, **only if it shows V8.x** | **HDS272** | `V8` | HDS272_V8 | V8.8.2 |
| Hanmatek HO52, **only if it shows V8.x** | **HDS242** | `V8` | HDS242_V8 | V8.8.2 |

OWON has no V8 file for the HDS272S, and Hanmatek offers none for the HO52. The patcher page makes them from the file in
the table and asks which of the two scopes yours is.

**An older version (the experimental builds):** OWON names the entries of the older versions otherwise, for example
`HDS2102S_v2.0.4`, `HDS242SV3` or `HDS242Sv5.7.1`; [Models](Models) lists all of them. Their `Scope.upp` has another size
than the files above: [release/models.md](https://github.com/FromAtotheZ/OpenHDS/blob/main/release/models.md) lists each
file's size and SHA-256.

## 3. Unpack it

The download is a zip named after the entry, for example `owon_hds2202s_v2.zip`. Unpack it. Inside is a folder,
for example `OWON_HDS2202S_V2`, with the file **`Scope.upp`** (1,201,321 bytes for every model above).

**Keep this file.** You give it to the patcher page now, and it is also your way back to OWON's firmware.

## 4. Check it (optional)

The patcher page checks the file itself and refuses anything else, so this is only if you want to be sure before
you start. Compare the file's SHA-256 with the one for your model in
[release/models.md](https://github.com/FromAtotheZ/OpenHDS/blob/main/release/models.md):

- Windows (PowerShell): `Get-FileHash Scope.upp`
- macOS: `shasum -a 256 Scope.upp`
- Linux: `sha256sum Scope.upp`

## If something does not match

- **No entry under Latest Firmware:** check the model in the third box, and that the last box holds only the version
  (`V2`, `V4` or `V8`).
- **Your scope shows an older version of the same line** (for example V2.3.0): install this OWON file first, the
  same way as an OpenHDS update, then make the patched file. See [[Installing]].
- **Your scope shows a newer version of the same line** (for example V4.10.0 where the table says V4.7.1): OWON's
  page has no file of that version; take the one from the table. The scope would refuse the patched file as too
  old, so make a forced file in the patcher page: [how, and what to know first](https://github.com/FromAtotheZ/OpenHDS/blob/main/release/INSTALL.md#if-your-scope-shows-a-newer-version-the-forced-file). **Read the warning there first: the screen may stay dark, so have OWON's file of your own version before you start.**
- **The patcher page says "Not done"** although you followed these steps: OWON may have put out a newer file than
  the one this release was made for, and the patch does not fit it. Please
  [open an issue](https://github.com/FromAtotheZ/OpenHDS/issues/new?template=bug_report.yml) with the entry's name
  and the file's SHA-256.

Next: **[[Installing]]**.
