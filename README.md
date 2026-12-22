# Baggage Height Sorter

PLC + SCADA project inspired by airport baggage handling. Bags run on a conveyor, two sensors check their height, and tall bags are pushed off the line. Both bag types are counted and everything is shown live on a SCADA screen with alarms.

![Demo](screenshots/demo.png)

## Setup

- **Factory I/O**: 3D conveyor scene (sensors, belts, pusher, start/stop/reset panel)
- **CODESYS V3.5**: soft PLC, ladder logic
- **Ignition Maker**: SCADA screen with counters, status lamps and alarm table
- **OPC UA**: CODESYS is the server, Factory I/O and Ignition connect to it

## How it works

A bag is tall when the low and the high sensor see it at the same time. The PLC stores this in a memory bit, because the bag has already left the sensors when it reaches the pusher.

A timer (2.7 s) waits for the bag to travel to the pusher. Then the belt stops, the pusher pushes the bag off, and the belt only starts again when the pusher is back.

Two counters count tall and small bags. Reset on the panel sets both back to 0.

Start/Stop uses a latch. The Stop button is normally closed, so a broken wire stops the line.

## SCADA

The Ignition screen shows the large and small bag counters, belt and pusher status lamps, and an alarm table for oversize bags (acknowledge and shelve).

## I/O

| Name | Type | Device |
| --- | --- | --- |
| Start, Stop, Rst | Digital in | Panel buttons (Stop is NC) |
| LOW_SNS, HIGH_SNS | Digital in | Height sensors |
| Pusher_Back, Pusher_Front | Digital in | Pusher end limits |
| Belt | Digital out | Entry conveyor |
| Belt_1, Belt_2, Belt_3 | Digital out | Curved conveyors and exit |
| Push | Digital out | Pusher |

Internal: Moving (run latch), Big and Oversize (tall bag memory), Delay (TON timer), C_Tall and C_Small (CTU counters)

## Used in the program

- **Latch (seal-in)**: keeps the line running after Start is released
- **Set / Reset coils**: remember a tall bag until it is pushed off
- **TON timer**: waits for the bag to reach the pusher
- **CTU counters**: count tall and small bags
- **Interlock**: belt only runs when the pusher is back
- **OPC UA**: links the PLC with Factory I/O and Ignition
- **Tag alarm**: shows oversize bags in the SCADA alarm table

## Applications

- Airport baggage handling (oversize and out-of-gauge bags)
- Parcel and logistics sorting
- Package size checks on production lines

## Screenshots

**Factory I/O scene**

![Factory I/O](screenshots/factoryio_scene.png)

**Ladder logic (PLC_PRG)**

![Ladder logic](screenshots/ladder_logic.png)

**Variables**

![Variables](screenshots/variables.png)

## Files

- `codesys/` CODESYS project
- `factoryio/` Factory I/O scene
- `screenshots/` screenshots
- `video/` demo video

Demo video: [video/Height_Sorter_demo.mp4](video/Height_Sorter_demo.mp4)
