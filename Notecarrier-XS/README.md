# Notecarrier XS

  - Schematics
  - Bills of material
  - PCB layouts and Gerber files
  - Dimensioned drawings
  - 3D models
  - KiCad design files ([v1.2/KiCad_format](v1.2/KiCad_format)) — **with a
    source-fidelity disclaimer**: the port was made from the closest
    available design-house source (the post-v1.2 development state), not the
    exact released v1.2 snapshot. Known, reviewed differences (silk reads
    V1.3; the production-DNP jumper R4 sits on the opposite side) are
    documented in
    [Porting-Notes.md](v1.2/KiCad_format/documentation/Porting-Notes.md).

> **Note:** on page 6 of the v1.2 schematic print
> (`v1.2/100426_notecarrier-xs_Rev-11.PDF`), 22 pins of the Starnote
> connector J6 carry Notecard signal names (`SIM_*`, `AUX1`–`AUX4`,
> `RTX`/`CTX`, `ATTN_P` and others). The Starnote datasheets define these
> pins as NC, and they are unconnected on the board. The KiCad design files
> name them `NC<pin>`.
