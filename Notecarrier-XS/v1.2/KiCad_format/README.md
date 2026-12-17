# Notecarrier-XS — KiCad format

This directory contains the design files for the Blues **Notecarrier-XS**
in **KiCad 9** format, ported from the internal Altium Designer sources
(project `100426_notecarrier-xs`, Byte Lab Grupa d.o.o. for Blues) and
validated against the shipped production BOM and the published v1.2
fabrication package — see
[`documentation/Porting-Notes.md`](documentation/Porting-Notes.md) and
[`validation/`](validation/).

> **⚠️ Disclaimer:** the exact Altium snapshot that produced the published
> v1.2 fabrication package was never captured in version control, so this
> port was made from the closest available source — the post-v1.2
> development state. It differs from the published v1.2 board in two
> reviewed, documented ways: the silkscreen reads **V1.3** (with legend text
> repositioned), and **R4** — a production-DNP 0R jumper for the optional
> GPS-power path — sits on the opposite board side. Copper, mask, paste and
> drill are otherwise exact against the published fab package, and the
> netlist matches the source design 57/57. Details in
> [`documentation/Porting-Notes.md`](documentation/Porting-Notes.md).
>
> Since publication the port has additionally been checked against the
> **released build's** pick-and-place file: all 44 placed parts match the
> shipped boards on side and rotation.
>
> The design house's October 2026 "Rev-11" snapshot turned out to be the
> **v1.1** board, not v1.2, so this disclaimer remains (the Notecarrier-X and
> -XM ports were regenerated from their Rev-11 snapshots and no longer carry
> one). See the Porting-Notes update.

## Contents

| Path | Description |
|---|---|
| `Notecarrier-XS.kicad_pro` / `.kicad_prl` | KiCad project |
| `Notecarrier-XS.kicad_sch` | Root schematic sheet |
| `Notecarrier-XS_IO-Connection.kicad_sch` | IO connection sheet |
| `Notecarrier-XS_Notecard-Connection.kicad_sch` | Notecard connection sheet |
| `Notecarrier-XS_Power.kicad_sch` | Power sheet |
| `Notecarrier-XS_Starnote-Connection.kicad_sch` | Starnote connection sheet |
| `Notecarrier-XS.kicad_pcb` | 2-layer board (zone fills preserved from the Altium import — do not refill) |
| `Notecarrier-XS.kicad_wks` | Drawing sheet (shared Blues template) |
| `Notecarrier-XS-altium-import.kicad_sym` / `.pretty/` | Project libraries captured during the import |
| `sym-lib-table` / `fp-lib-table` | Library tables |
| `documentation/` | Porting notes (incl. the source-fidelity disclaimer) and plotted PDFs |
| `manufacturing/Notecarrier-XS_RevA.zip` | KiCad-exported gerbers + drill |
| `validation/` | Validation-gate artifacts (ERC/DRC/BOM reports, per-layer gerber diffs, kicanvas renders) |

The schematic references the shared Blues symbol/footprint library via the
`BLUES_KICAD_LIB_DIR` path variable
([blues-kicad-lib](https://github.com/blues/blues-kicad-lib)), with all
symbols and footprints used by this design also embedded in the project
libraries above, so the project opens standalone.

## Provenance

Ported from Altium Designer sources with KiCad 9.0.9's importer and the
validation harness in
[`_Tools/kicad_validation/`](../../../_Tools/kicad_validation/). The original
Altium sources are internal and are not part of this repository; the
published v1.2 fabrication package (`../2200-914__2024-06-06.zip`), BOM
(`../BOM-3000-789-002.xlsx`) and drawings in the parent folder remain the
manufacturing ground truth for the shipped product.

## Revision History

| Revision | Date | Author | Notes |
|---|---|---|---|
| A | 2026-07-31 | Blues Inc | Initial port of Notecarrier-XS v1.2 from Altium Designer sources (post-v1.2 development state, see the disclaimer), KiCad 9.0.9 |
| B | 2026-12-17 | Blues Inc | Starnote connector J6: pins the Starnote datasheets define as NC renamed from Notecard signal names to `NC<pin>` (already unconnected; no electrical change). J6 now has its own library symbol. See the Porting-Notes. |
