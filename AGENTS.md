<!-- Keep this one-view brief at every project stage. Fill it from verified
     repository facts as the design develops; omit sections that do not yet
     apply instead of adding plans or placeholders.

     Keep the section order identical in every OpenDrone repo, so a reader and an
     agent find the same thing in the same place anywhere. Delete a section that
     does not apply rather than leaving it empty. If a section grows past a
     screen, the detail belongs in the schematic, not here. Never drop a board
     fact only to make the file shorter. State current fact only. No plans, no TODOs, no history outside Revisions.

     Shared rules live in "Board rules" at the end of this file. Every board
     repository carries a byte-identical copy of that section, so it works
     standalone; its .github/workflows/agents-rules.yml checks the copy against
     this file. Edit the section here, then copy it into the boards with
     agents_section_sync.py --section "Board rules" from the hardware-tooling
     repository. A board's own sections hold only what differs for that board
     and do not repeat the copy, with one exception: Environment and By task
     give the commands with the board's real file names, ready to paste.

     KiCad boards only: Board rules assumes KiCad. A mechanical or
     documentation-only repository (frame, motor, no .kicad_pro) does not carry
     it: it starts from the mechanical-repository template in the
     hardware-tooling repository, and the sync tool lists it as excluded and
     flags a stray Board rules section there. -->

# <Board>

<What the board is, in three sentences at most. Topology and the load-bearing
ICs. What it is not, if a reader would otherwise assume it.>

Incutec team agents: read `~/Incutec/AGENTS.md` (or `$INCUTEC_WORKSPACE/AGENTS.md`) first.

## Architecture

<The signal and power chain, block by block, in prose. Roughly ten lines. Say
why, not just what: the parts of the design a reader could not infer from the
schematic. Sub-sheet names in backticks so a reader can open the right one.>

## Power

```
<ASCII tree: source, each regulator with its part and output, and what each
rail feeds. One block, no prose.>
```

## Key parts

| Function | Ref | Part | LCSC | Note |
|---|---|---|---|---|
| <MCU> | U1 | | | |
| | | | | |

## Connectors and I/O

| Connector | Ref | Part | Function |
|---|---|---|---|
| | | | |

<Pinout table or pin map, only where the pinout is not visible from the
schematic sheet name.>

## Layout rules

<Only constraints a future editor would break by accident: keep-outs, RF
clearances, thermal copper, differential pairs, antenna keepouts, current paths
that must stay short. Delete the section if the board has none.>

## Firmware

<Which firmware, which target, how it gets on the board the first time. Link
upstream. Do not restate upstream documentation.>

## Repo

| | |
|---|---|
| Maintainer | <GitHub team or handle> |
| KiCad project | `hardware/<name>.kicad_pro` |
| Root schematic | `hardware/<name>.kicad_sch` <plus sub-sheets, listed> |
| Board | `hardware/<name>.kicad_pcb`, <N> layers, <thickness> |
| Design rules | `hardware/<name>.kicad_dru`, canonical block plus <board-specific rules, or none> |
| Board setup | <clearance, track, via and drill minimums from the board file> |

<!-- Mechanical repos: replace the KiCad rows with the CAD tool. -->

## Environment

```sh
# schematic and board checks
kicad-cli sch erc hardware/<name>.kicad_sch
kicad-cli pcb drc --schematic-parity --refill-zones hardware/<name>.kicad_pcb

# netlist, for scripted analysis
kicad-cli sch export netlist --format kicadsexpr -o /tmp/<name>.net hardware/<name>.kicad_sch
```

<Replace `<name>` with the real file names. Then the scripts in
`hardware/tools/`, one line each on what they do; delete this note if the board
has none.>

## Rules

The [Board rules](#board-rules) at the end of this file apply, a CI-checked copy of the [hardware-template](https://github.com/OpenDrone-hw/hardware-template/blob/main/AGENTS.md#board-rules) section. Only what differs for this board is listed here.

## Revisions

| Rev | Date | Change |
|---|---|---|
| <rev1> | <YYYY-MM-DD> | First release. |

## By task

- Render the board for the README: `$KPY <hardware-tooling>/hardware/kicad/render_board.py hardware/<name>.kicad_pcb --outdir images`, KiCad closed.

<Replace `<name>` with the real file name and add the tasks only this board
has.>

## Board rules

The same in every board repository, checked in CI. Edit only in
[hardware-template](https://github.com/OpenDrone-hw/hardware-template/blob/main/AGENTS.md#board-rules).

- **Never text-edit** `.kicad_sch`, `.kicad_pcb` or `.kicad_dru`. Use KiCad or
  the pcbnew API. kicad-skip loses KiCad 10 content: use a full S-expression
  parser, `kicad-cli sch upgrade --force`, then an ERC and netlist diff.
- **Close KiCad** before a script writes: it overwrites files on save and
  reads the library tables only at start.
- **Agents edit metadata only** (part numbers, datasheet links, text
  variables). They never change nets, wiring, routing, placement, footprints
  or a value that changes the circuit: a person does that by hand.
- **One person holds a layout at a time.** KiCad files do not merge: claim it
  on Discord first.
- **Run ERC and DRC** before every pull request, DRC with
  `--schematic-parity --refill-zones`. A new finding type or a higher count
  needs review before merge.
- **Project-local libraries only.** Place parts from `hardware/KiCad-Library`
  first (`PARTS-USED.md`), else import into `hardware/lib` with
  `<hardware-tooling>/hardware/kicad/import_part.py`, never raw `easyeda2kicad` output. A library update is its own reviewed commit, then DRC.
- **No suppliers, prices or quotes** in a repository.

On macOS `kicad-cli` is in `/Applications/KiCad/KiCad.app/Contents/MacOS/` and
`KPY`, KiCad's Python, is
`/Applications/KiCad/KiCad.app/Contents/Frameworks/Python.framework/Versions/Current/bin/python3`.
`<hardware-tooling>` is a checkout of Incutec hardware tooling.
Full guide: [CONTRIBUTING](https://github.com/OpenDrone-hw/.github/blob/main/CONTRIBUTING.md).
