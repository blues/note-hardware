# AGENTS.md

Guidance for AI coding agents helping someone design a board or enclosure
with these Blues hardware files: Notecarriers, Swan, Cygnet, Mojo, Scoop,
Starnote and more. The repository holds design files, not code. To change the
repository itself, see [Working on this repository](#working-on-this-repository).

- Prefer retrieval to memory. Take every pin number, voltage, current rating,
  dimension and footprint from the datasheet or the design files below, never
  from training data.
- Every `.md` link below also exists as HTML: any dev.blues.io page has a
  markdown twin, made by appending `.md` to its URL.

## What is here

Each board folder (the Notecarriers, Swan, Cygnet, Mojo and Scoop) has a
README, then one folder per revision (`v1.5`, `v2.0`...). The revision folder
name matches the board silkscreen unless the product README says otherwise.
The other folders are laid out as the table says.

| Folder | Holds |
|---|---|
| `Notecard` | Dimensioned drawings (PDF, DXF) and 3D models (STEP) for each Notecard model. No schematics. |
| `Notecarrier-A`, `-CX`, `-F`, `-Pi`, `-X`, `-XI`, `-XM`, `-XP`, `-XS` | Carrier boards: schematic PDF, BOM (XLSX), Gerbers (ZIP), pick-and-place, assembly and dimension drawings, 3D model (STEP). `-XP` has no KiCad port. |
| `Swan`, `Cygnet`, `Mojo`, `Scoop` | Swan, Cygnet, Mojo and Scoop boards, same file types. |
| `Starnote` | 3D models only (Iridium and Skylo variants). |
| `Airnote` | Enclosure 3D models (STEP, Parasolid) and window drawings. |
| `Wireless for OPTA` | One 3D model (STEP). |
| `3D Models for Enclosures` | Community enclosures (STL, STEP) for Notecarrier A and F. Not supported by Blues. |
| `_Legacy Hardware` | Boards no longer sold. Don't start a new design from them. |
| `_Tools` | Scripts that maintain the repository: KiCad validation, and the searchable copies of BOMs and schematics below. |

CAD formats differ by product, so check the product README:

- Most revisions have a `KiCad_format/` folder (KiCad 9: `.kicad_pro`,
  `.kicad_sch`, `.kicad_pcb`) ported from the original design and checked
  against the shipped Gerbers, BOM and pick-and-place. Its `README.md` and
  `documentation/Porting-Notes.md` say what was verified and what was not.
- Original sources are Altium Designer (Notecarrier F, XI, Mojo), Cadence
  OrCAD and Allegro (Swan, Notecarrier A and Pi: `.dsn`, `.brd`). Old Swan
  carrier revisions also ship an Eagle library (`.lbr`). `Swan` has no KiCad
  port.
- The ZIP of Gerbers in each revision is what was manufactured. Treat it as
  the authority over any KiCad port.

## Searching BOMs and schematics

[`_Tools/extract_for_rag/rag-extracted/`](https://github.com/blues/note-hardware/tree/master/_Tools/extract_for_rag/rag-extracted)
holds a text copy of each board's BOMs and schematics, from the newest
revision that has them. Each copy is an HTML page at its source file's path
with `.html` added, such as `Cygnet/v1.2/Cygnet v1.2 BOM.xlsx.html`, and names
that file. Search these before opening an XLSX, a schematic PDF or a
`.kicad_sch` file.

- BOM and KiCad pages are parsed from the files: parts, MPNs, footprints, and
  the nets and labels of each sheet.
- Schematic PDF pages are written by a vision model, page by page. Check a pin,
  net or part number from one against the PDF before you rely on it.
- Drawings, Gerbers, PCB layouts, 3D models, older revisions and
  `_Legacy Hardware` have no copies. Use the source files.

## Datasheets and design guides

Use these for electrical limits, pinouts and layout rules:

- [Datasheets index](https://dev.blues.io/datasheets.md)
- [Notecard](https://dev.blues.io/datasheets/notecard-datasheet.md),
  [Notecarrier](https://dev.blues.io/datasheets/notecarrier-datasheet.md),
  [Starnote](https://dev.blues.io/datasheets/starnote-datasheet.md),
  [Swan](https://dev.blues.io/datasheets/swan-datasheet.md),
  [Cygnet](https://dev.blues.io/datasheets/cygnet-datasheet.md),
  [Mojo](https://dev.blues.io/datasheets/mojo-datasheet.md),
  [Scoop](https://dev.blues.io/datasheets/scoop-datasheet.md),
  [Wireless for OPTA](https://dev.blues.io/datasheets/wireless-for-opta-datasheet.md)
- [Notecard Carrier Board Design Guide](https://dev.blues.io/datasheets/application-notes/notecard-carrier-board-design-guide.md):
  M.2 Key E connector, keep-out areas, power, I2C and UART, antennas, SIM.
- [Starnote Carrier Board Design Guide](https://dev.blues.io/datasheets/application-notes/starnote-carrier-board-design-guide.md)
- [Antenna Guide](https://dev.blues.io/datasheets/application-notes/antenna-guide.md),
  [Low-Power Hardware Design](https://dev.blues.io/datasheets/application-notes/low-power-hardware-design.md),
  [Designing for XP Variants](https://dev.blues.io/datasheets/application-notes/designing-for-xp-variants-of-the-blues-notecard.md),
  [Notecard Real-Time Clock](https://dev.blues.io/datasheets/application-notes/notecard-real-time-clock.md)
- [Certifications by device](https://dev.blues.io/datasheets/certifications/certifications-by-device.md)

## Adapting a reference design

1. Read the Notecard Carrier Board Design Guide. Start from a Notecarrier the
   guide suggests (X or XM for a Notecard-only design) rather than a blank
   board.
2. Pick one revision folder, and take the schematic, BOM, Gerbers and 3D
   model all from that same folder. Use the newest revision unless the user
   has boards from an older one, or needs KiCad and only an older revision has
   a usable port. Check before you choose: Notecarrier A's usable port is
   v2.0, and Swan and Notecarrier XP have none.
3. To edit in KiCad 9, open that revision's `KiCad_format/` project. Read its
   `README.md` and `Porting-Notes.md` first. Without a usable port, work from
   the original sources or the Gerbers.
4. Check every changed net, pin and footprint against the datasheet for the
   Notecard model the user will fit, then against the design guide's
   required items and keep-out areas.
5. Use the `Notecard` drawings and STEP models for mechanical fit.

## Don't

- Don't state a pin number, voltage, current limit, antenna requirement or
  footprint from memory. Read it from the datasheet or the schematic of the
  revision in use, and say which file it came from.
- Don't manufacture from a KiCad port without reading its README and
  Porting-Notes. Known gaps: Cygnet v1.2 does not match the Gerbers on inner
  layer 1, Notecarrier A v2.3 has an incomplete port that is not usable (the
  v2.0 port is the KiCad reference), and Notecarrier XS v1.2 was ported from a
  nearby source state.
- Don't refill copper zones in a KiCad port that says to keep its zone fills.
- Don't mix files from different revisions, such as the v1.3 BOM with the
  v1.5 Gerbers.
- Don't promise that a community enclosure fits or is supported. Check it
  against the `Notecard` and carrier drawings.
- Files are MIT licensed. Keep the copyright and license notice when you
  copy substantial parts of a design into your own repository.

## Docs and tools

- Blues Expert MCP, `https://mcp.blues.io/expert/mcp` (no sign-in). Use its
  `docs_search` tool to find datasheets and design guides.
- Where sources disagree, the datasheet decides electrical limits and
  pinouts, the revision's schematic and Gerbers decide what was built, and
  the design guide decides carrier layout rules.

## Working on this repository

Only when changing this repository's own files:

- Follow [CONTRIBUTING.md](https://github.com/blues/note-hardware/blob/master/CONTRIBUTING.md).
- Don't edit `_Tools/extract_for_rag/rag-extracted/` by hand. A workflow
  regenerates it on each merge to master.
- A new or changed `KiCad_format/` port must pass the checks in
  [_Tools/kicad_validation](https://github.com/blues/note-hardware/tree/master/_Tools/kicad_validation).
