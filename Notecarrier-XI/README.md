# Notecarrier XI

  - Schematics
  - Bills of material
  - PCB layouts and Gerber files
  - Dimensioned drawings
  - 3D models
  - KiCad design files ([v1.4/KiCad_format](v1.4/KiCad_format), converted from the original sources and validated against the shipped fabrication outputs)

> **Note:** page 6 of the v1.4 schematic print
> (`v1.4/SCH + BOM/Schematic Print/Schematic Prints.PDF`) was corrected in
> December 2026. 24 pins of the Starnote connector J6 carried Notecard signal
> names (`XP_ENABLE`, `SIM_*`, `AUX1`–`AUX4`, `RTX`/`CTX`, `ATTN_P` and
> others). The Starnote datasheets define these pins as NC, and they are
> unconnected on the board. The print, like the Altium and KiCad design
> files, now names them `NC<pin>`. The labels were edited in the PDF; it was
> not re-exported from Altium.
