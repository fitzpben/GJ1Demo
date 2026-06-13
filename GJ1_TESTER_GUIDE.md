# GJ1 — Tester Guide

A hex-grid factory puzzle. Eight levels, **From the Crust, To Orbit** — you start
smelting iron and end by launching a rocket.

## Goal

Each level has **Sources** (item spawners) and **Sinks** (delivery targets).
Build a production chain that turns raw inputs into the items each sink wants.
The sim runs in ticks — every node fires once per tick. Solve cheap, solve fast.

## Loop

1. **Pick a node** from the left palette.
2. **Click a hex** on the board to place it. Use **R / F / E** while hovering to
   rotate / flip / cycle recipes (the ghost preview shows the hint).
3. **Hit Play** in the bottom-bar to run the sim. Watch items flow.
4. If it jams or delivers wrong, you'll see a red flash + failure banner. Hit
   **Rewind** to go back to editing.
5. Win the level by hitting every sink's target count.

---

## Controls

### Mouse

| Action | Result |
|---|---|
| **Left-click** empty hex (with node selected in palette) | Place that node |
| **Left-click** placed node | Select it |
| **Right-click** placed node | Open edit menu (router + arm only) |
| **Right-click** in placement mode | Cancel placement |
| **Mouse wheel** | Zoom |
| **Middle-click drag** | Pan |

### During placement

| Key | Action |
|---|---|
| **R** | Rotate the ghost |
| **F** | Flip A↔B (combiner / refinery) |
| **E** | Cycle recipe (furnace / combiner) |

### Selected node

| Key | Action |
|---|---|
| **Delete / Backspace** | Remove the selected node |

### Global

| Key | Action |
|---|---|
| **Esc** | Cancel arm-waypoint planning / current popup |
| **Ctrl + Z** | Undo last placement |
| **T** | Run internal test suite (dev — prints to console) |
| **P** | Dump current layout as reference-solution JSON (dev) |
| **L** | Toggle sim debug logging (dev) |
| **Ctrl + Shift + R** | Replay the embedded reference solution (dev) |

---

## Nodes

| Node | Cost | What it does |
|---|---|---|
| **Arm** | 3 | Grabs from one tip hex, rotates, drops at another. Programmable. |
| **Buffer** | 2 | Holds up to 3 items per stack (stack up to 3 layers → 9 capacity). FIFO queue. |
| **Conveyor** | 1 | Moves any item one hex per tick toward its arrow. |
| **Router** | 4 | Sorts incoming items into output A or B by type. |
| **Catapult** | 6 | Programmable: Load from input neighbour, Fire to a chosen target hex (range 6). |
| **Furnace** | 5 | 1 input → 1 output. Smelts. |
| **Combiner** | 8 | 2 inputs → 1 output. Two-hex footprint. |
| **Refinery** | 6 | 1 input → 2 outputs simultaneously. |

### Arm programs

When an arm is selected, the **bottom bar** shows its program slots. Click a
slot to pick an instruction (Grab / Drop / Rotate CW / Rotate CCW / Extend /
Retract / Wait / Loop). The **wand** button opens **Plan Route** — click hexes
on the board and the program is generated for you.

### Buffer counter

Buffers always show **X / Y** — current count over total capacity. Yellow when
full (jeopardy). Stack a buffer on itself (click the same hex with Buffer in
the palette) to add a layer and bump capacity by 3.

---

## Mechanics worth knowing

- **Terrain multipliers**: Rocky hexes cost **×2**, craters cost **×1.5**.
  Shown in the cost preview when you hover.
- **Voids**: Black hexes — dropping an item there is instant failure. You
  can't place a node whose input/output points into a void.
- **Failure modes**: Drop onto occupied, two arms grab/drop same hex, output
  blocked, wrong delivery, jammed transit, unrouted router input, no
  progress for too long. Banner tells you which.
- **Buffers as sinks-for-machines**: A buffer behind a furnace / combiner /
  refinery / catapult output absorbs items when the producer would otherwise
  jam. (Producer input side currently doesn't pull *from* buffers — drop
  into the producer's input neighbour directly.)

---

## What I'd love testers to flag

1. **Confusing UI** — popups in the wrong place, hint text overlapping, ghost
   labels you can't parse.
2. **Sim jams that feel unfair** — e.g. you thought item X should land but
   the producer blocked. Tell me the level + roughly what you built.
3. **Levels too hard or too easy** — par_cost / par_cycles tuning is mostly
   eyeballed. If you beat par by miles, or can't get close, I want to know.
4. **The win screen** — does the cost / cycles readout match what you expected?
5. **Anything that crashes or freezes**.

You can also press **P** during a winning run to dump your solution — paste
it back and I can splice it into the level as the new reference solution.

Thanks for playing.
