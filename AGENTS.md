<!-- One-view technical brief of the board. State verified current facts only:
     no plans, TODOs or history outside Revisions. Keep the section order;
     delete a section that does not apply. Detail beyond a screen belongs in
     the schematic. Mechanical repos drop the KiCad rows and commands. -->

# <Board>

<What the board is, in three sentences at most. Topology and the load-bearing
ICs. What it is not, if a reader would otherwise assume it.>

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

The [OpenDrone board rules](https://github.com/OpenDrone-hw/.github/blob/main/CONTRIBUTING.md#board-rules) apply. Only what differs for this board is listed here.

## Revisions

| Rev | Date | Change |
|---|---|---|
| <rev1> | <YYYY-MM-DD> | First release. |

## By task

<Tasks only this board has, with the real file names.>
