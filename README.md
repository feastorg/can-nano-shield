# can-nano-shield

A CAN bus shield for Nano-format boards: an MCP2515 controller on SPI, a TJA1051T/3 transceiver, split
termination and ESD protection. 50 × 18 mm, two layers. The Nano plugs
into the top.

**Board:** KiCad project in [`hardware/`](hardware/) · details in [`grain.yaml`](grain.yaml)

## Status

- Revision: r1, not yet ordered, built or tested. No figure here is a measurement.
- Known issues: [open issues](https://github.com/feastorg/can-nano-shield/issues).

> **Set JP6 before you plug in a 3.3 V Nano.** As made, the board drives SO, INT and CS at up to 5 V, which can
> damage a 3.3 V Nano. Cut JP6's 1-2 side first, then bridge 2-3. Never leave both sides closed: that shorts 5V to
> 3V3. Do not use a 5 V Nano with JP6 at 3V3: its outputs exceed the MCP2515's limit of VDD + 1.0 V.

## Pinout

CAN connector, J4 (JST S3B-XH-A-1; mates with an XHP-3 housing):

| Pin | Signal |
| --- | --- |
| 1 | CAN_H ("H" on the board) |
| 2 | GND |
| 3 | CAN_L ("L" on the board) |

Nano pins used:

| Nano pin | Signal | To free the pin |
| --- | --- | --- |
| D10 | MCP2515 CS, 10k pull-up | cut JP12 |
| D11, D12, D13 | SPI: MOSI, MISO, SCK | shared bus |
| RST | MCP2515 RESET, active low | cut JP5, then drive J3 pin 3 or pull it up to the logic supply (10k) |
| D3 | nothing as made; MCP2515 INT with JP4 closed | leave JP4 open |
| D4 | nothing as made; MCP2515 CS with JP3 closed | leave JP3 open |

RESET has no pull-up of its own and needs 0.85 VDD to read high, so never leave it open after cutting JP5.
R3 (1 kΩ) is in series with RST: when a Nano's auto-reset releases, RST goes to about 9.7 V, and the MCP2515 allows
VDD + 1.0 V. By [`hardware/sim/reset.cir`](hardware/sim/reset.cir), R3 cuts the current into U1 from about 140 mA to 4 mA.

The board also uses the Nano's GND, 5V and 3V3 pins. The rest pass through J1 and J2 unconnected, I2C (A4, A5)
included.

Breakout, J3: 1 INT, 2 CS, 3 RST, 4 SLT. SLT is the transceiver's silent mode: R2 holds it low for
normal operation, and driving it high makes the node listen only. J3 carries no power.

## Firmware

`firmware/` has only a bench test sketch, a PlatformIO project, for the steps of
[`docs/testing.md`](docs/testing.md): it loops, sends or receives numbered frames, and prints the MCP2515's error
counters. It has not run on hardware. For your own firmware:

- Set the driver for CS on D10 and a 16 MHz crystal. D10 is what the examples of
  [arduino-mcp2515](https://github.com/autowp/arduino-mcp2515) and
  [MCP_CAN_lib](https://github.com/coryjfowler/MCP_CAN_lib) use.
- Poll for messages: INT is not connected as made. `mcp2515.readMessage()` polls by itself. In MCP_CAN_lib, use
  `if (CAN0.checkReceive() == CAN_MSGAVAIL)`: the call never returns 0, so do not test it alone. Remove the example's
  lines with `CAN0_INT`: its pin 2 is a Slice's E-stop.
- **Read often enough.** The controller holds two frames. On a full bus, read at least every 0.4 ms at 500 kbit/s and every
  0.2 ms at 1 Mbit/s for 8-byte frames, and every 0.18 ms and 0.09 ms for frames without data. Do not block the loop, and
  set the filters to the messages you need: `MCP_ANY` in MCP_CAN_lib's `begin()` turns them off.
- **Check for lost frames:** the overflow flags are bits 6 and 7 of EFLG, `getError()` in MCP_CAN_lib and
  `getErrorFlags()` in arduino-mcp2515.

## On a BREAD Slice

The shield plugs in between the Nano and the Slice. On a Slice D2 is the E-stop, D3 the bus's INT and D4 its SYNC.
**As made, the shield connects to none of the three.** It must stay so: the MCP2515's INT is push-pull and idles high,
and on D2 it would hold the E-stop of the whole stack at "run".

- **Fits as made**, from the Slices' Nano pins: AQDO, AQEC, AQOR, AQPH, BUCK, IOCT, LVAI, RLAY, SOLR, TEMP_NANO, VCAC and
  VCDC. They leave D10 and D12 free, and D11 and D13 are free or carry SPI.
- **VCAC:** set D7 and D8 HIGH, as outputs, before the first SPI transfer. They select its two gain pots, which share SCK
  and MOSI.
- **IOAC** uses D10 for its ADC. Cut the Slice's SYNC link (its JP4), then cut JP12 here and close JP3: CS is then on D4.
- **PRTO boards:** the same choice, by what you wired to D10.
- **Not on another Slice.** RTDM and THRM_31855 drive D12 all the time, against the MCP2515. On GDHB, DCMT, HEAT, LEPD and
  others D10 to D13 switch loads.
- Close JP4 (INT on D3) only without a Slice, or on one whose INT link is cut: IOAC, IOCT, PRTO_THTA, SERV,
  SOLR, TEMP_NANO and USBP have one. A link does not make a Slice fit: SERV and USBP use D10 themselves.
- I have not checked that a shield and a Nano fit in a Slice's case.

## Setting the jumpers

All are solder jumpers.

- **Logic level, JP6.** As made, pads 1-2 are joined ("5V"): for a 5 V Nano, such as the Arduino Nano,
  Nano Every, [nano-4809](https://github.com/feastorg/nano-4809) or
  [nano-328p](https://github.com/feastorg/nano-328p). Power the nano-328p from VIN: on USB its 5V can sit near
  4.2 V, by its own README, and the TJA1051 needs 4.5 V. For a 3.3 V Nano, cut 1-2 first, then bridge 2-3
  ("3V3"). JP6 feeds the MCP2515, the transceiver's VIO and the CS pull-up, up to about 11 mA from the
  Nano's 3V3 pin. The transceiver's VCC stays on 5V, so a 3.3 V Nano must still supply 5 V on its 5V pin.
- **Arduino's 3.3 V Nanos give no 5 V as delivered, or only on USB:**
  - Nano 33 IoT, Nano 33 BLE and Nano RP2040 Connect: the pin is open until you bridge the VUSB solder jumper, SJ1. It
    then carries USB's 5 V, so there is none when the Nano runs from VIN.
  - Nano ESP32: the pin is VBUS, live only on USB.
  - From Arduino's data sheets ABX00027, ABX00030, ABX00053 and ABX00083, read 2026-12-23. Measure 5 V on the pin
    before you look for a fault on the bus.
- **Termination, JP7 and JP8.** As made, both are closed and the board terminates the bus: 2 × 62 Ω with
  4.7 nF to GND at the middle, the split termination of NXP's AH1014 (62 Ω on pages 74-75 and in §8.5). Keep
  them closed on the two boards at the ends of the bus, and cut both on every board between.
- **CS and INT, JP12, JP3 and JP4.** As made, JP12 is closed (CS on D10) and JP3 (CS on D4) and JP4 (INT on D3) are
  open. Never close JP12 and JP3 together. See [On a BREAD Slice](#on-a-bread-slice).
- **Choke, JP1, JP2 and T1.** As made, JP1 and JP2 are closed and T1 is left off, which NXP allows for this transceiver
  (AH1014 §8.1). With a CAN line on a supply, a choke lifts U2's bus pins each time the node sends: to 55,
  73 and 82 V for a line on 5, 12 and 24 V, against 5, 12 and 24 V without it. Their absolute maximum is ±58 V
  ([`hardware/sim/bus_fault.cir`](hardware/sim/bus_fault.cir)). Fit T1 (Coilcraft 1812CAN-513) and cut JP1 and JP2 only
  if noise on the bus demands it and no supply can reach the CAN lines.

## Ratings

| Item | Limit | Source |
| --- | --- | --- |
| 5V pin | 4.5 to 5.5 V | TJA1051 VCC, NXP datasheet, Table 7 |
| CAN bit rate | 1 Mbit/s, CAN 2.0B, on a short bus with few nodes | MCP2515, Microchip DS20001801K |
| SPI clock | 10 MHz | MCP2515, Microchip DS20001801K |
| CAN_H, CAN_L to GND | ±58 V at the transceiver, absolute maximum | TJA1051, NXP datasheet, limiting values |
| Bus current from 5V | 70 mA while sending, 110 mA with the bus shorted | TJA1051 ICC, NXP datasheet, Table 7 |

- **USB power can be too low.** A Nano on USB feeds its 5V pin through a diode, and the transceiver turns off
  below 3.5 to 4.5 V. Check for 4.5 V or more on the 5V pin with the bus running, or power the Nano from VIN.
- **Bit rate.** Start at 250 kbit/s or less, above all with many nodes. At 1 Mbit/s, keep each stub from the main
  cable to a board under 0.3 m (ISO 11898-2, by AH1014). C4 and C5 (100 pF) are at the edge of what AH1014 §8.2 allows at
  500 kbit/s, and every node adds its own.
- D1 (TI ESD2CAN24-Q1) works to ±24 V and breaks down from 25.5 V, so keep a fault on the bus lines within
  ±24 V. The transceiver's 58 V does not apply to the whole board.
- **The bus is not isolated.** J4 pin 2 is the Nano's ground, and with USB connected it is the laptop's too. Between
  boards on separate supplies, or with a laptop on an earthed charger, current can flow along the bus ground: run the
  laptop from its battery or use a USB isolator.
- **After a CAN line has touched a supply, check Rt1 and Rt2.** With JP7 and JP8 closed, up to 100 mA (the
  transceiver's limit, TJA1051 datasheet, Table 7) then flows through both, about 0.6 W in each. They are 0.125 W
  parts. With the power off and nothing on J4, CAN_H to CAN_L must read about 124 Ω: replace both if it does not.

## Bill of materials

The schematic is the BOM: each fitted part carries `Manufacturer`, `MPN` and `LCSC`, a JLC part number when
JLC places it or `hand` when it is soldered by hand. `just bom` writes `build/bom.csv`.

- JLC places 14 parts, all on the bottom, so the order is a one-sided assembly: C1 to C6, C8, D1, R2, Rt1,
  Rt2, U1, U2 and Y1.
- By hand on the bottom: J3.
- By hand on the top: R1, R3, C7, C9, J1, J2 and J4. Solder the small parts before J1 and J2. J1 and J2's
  sockets stand 8.51 mm tall (Samtec SSQ), above J4's 6.1 mm (JST XH), so J4 fits under the Nano's end.
- J3's body stands about 0.9 mm past the board's edge and its pins about 6.7 mm, on the bottom. A plug in J4 ends
  about 2.3 mm past the opposite edge, before its wires bend (Samtec's TSW page F-226, JST's XH data sheet).
- Snap the JLC panel's rails off and sand the edge before soldering the hand parts.

## Before ordering

The pre-fab checklist and how to order from JLC are in bread-infra's
[jlc-ordering.md](https://github.com/feastorg/bread-infra/blob/main/docs/jlc-ordering.md#pre-fab-checklist).

State on 2026-12-24, for the board with JP12 and R3:

- [ ] **Build and order sheet:** the Docs Pipeline on main is green for the board's commit, and its order sheet says
  "Ready to order".
- [ ] **BOM:** `validate_board.py --prefab` passes: 22 fitted parts, each with an MPN and a source, and a placement
  row for every part JLC places. Open: JLC's stock on the day, and that the eight parts soldered by hand can be bought.
- [x] **DRC and ERC** (KiCad 10.0.8): 0 errors, 0 unconnected, 0 parity issues. The warnings are for
  library copies and silkscreen.
- [x] **Case and outline:** no case is made for this shield, and `--format enforce` has nothing to check.
- [x] **Footprints:** the pads of every part JLC places agree with JLC's own footprint for it.
  The lands of T1, J3 and J4 agree with their makers' sheets, compared on 2026-12-24. J1 and J2 agree with
  Samtec's SSQ page in pitch, body and height. That page gives no hole size. The tail is 0.635 mm square in the
  part's 3D model (`SSQ-115-03-T-S.step` in KiCad-Master-Lib), 0.90 mm across the corners. JLC holds a plated hole
  to +0.13 / -0.08 mm, so the 1.02 mm hole is at least 0.94 mm. Samtec's TSW page (F-226) recommends 1.02 ± 0.03 mm
  for a 0.025 in square post, under its -LL option. J3 has the same post and the same hole.
  JST asks for a 0.9 to 1.0 mm hole for J4's 0.64 mm square posts, and allows a larger one in glass-fibre board. I took
  1.00 mm, at least 0.92 mm, against 0.91 mm across the post's corners.
  J1's and J2's pads are 1.7 mm, a 0.34 mm ring; the first 1.37 mm left 0.175 mm. For two layers and 1 oz copper
  JLC recommends 0.25 mm or more and makes no less than 0.18 mm
  ([PCB capabilities](https://jlcpcb.com/capabilities/pcb-capabilities), read 2026-12-24).
- [x] **Silkscreen:** the Nano's pin names, J3's and J4's labels and JP6's sides match the nets.
- [x] **Open issues:** none.
- [ ] **Renders:** not signed off yet.

- [ ] Pre-fab checklist passed on commit <sha>, <YYYY-MM-DD>

## Development

`just check` runs ERC and DRC (with schematic parity) on the board and fails on any error. On every pull
request the Docs Pipeline runs bread-infra's manifest and board validators, KiBot's ERC, DRC and fabrication
outputs, and the `ok` gate over them.

J1 and J2 use [KiCad-Master-Lib](https://github.com/feastorg/KiCad-Master-Lib): add its library tables, or
ERC and DRC show library warnings.

## Files of the old board

These describe the board before r1, whose crystal was on the wrong pads. Do not order from them:

- `hardware/outputs/` and `hardware/outputs.zip` (Gerbers and drill files)
- `hardware/can-nano-shield.csv` and `hardware/can-nano-shield_procurement.ods` (parts lists)
- `hardware/can-nano-shield-backups/`
- `docs/details.md`, `docs/components-list.md`, and `board*.png` and `schem.png` in `docs/assets/images/`

## References

- Datasheets: [`docs/assets/datasheets/`](docs/assets/datasheets/) (MCP2515, TJA1051, and NXP's application
  hints AH1014 for the termination, the bus capacitors and the choke)

## License

Hardware under CERN-OHL-S-2.0, software under GPL-3.0-or-later: see [LICENSING.md](LICENSING.md).
