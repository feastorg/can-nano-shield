---
title: "Testing"
description: "First power-up of the CAN shield: alone, with a second node, and on a Slice."
---

# Testing

The board is not built, so nothing has been measured. Values marked "calculated" are mine, and values
marked "sheet" are from the maker's data sheet. If a step fails, switch off, do what it says, and repeat it
before you go on.

- **You need** a 5 V Arduino Nano with an ATmega328P (not a 3.3 V one: see
  [JP6](../README.md#setting-the-jumpers)); a bench supply for 5 to 8 V with a current limit and an output
  switch; a meter; an oscilloscope; a thermometer; and two wires with 0.64 mm pins. From step 6 on a
  **second node,** another of these shields or a
  [can-nano-shield-fieldbus](https://github.com/feastorg/can-nano-shield-fieldbus), with its own Nano,
  that has passed its own page up to the two nodes; a cable for J4 (XHP-3 plug); and an RJ45 breakout and
  a straight network cable if the second node is the fieldbus shield.
- **The test sketch** is in `firmware/`, the same for both nodes. Load it with the Nano on the desk, from
  the repo's root: `pio run -d firmware -t upload`, then `pio device monitor -d firmware`, 115200 baud.
  Opening the monitor usually resets the Nano. After every reset it is in Loop at 250 kbit/s. **One key,
  without Enter,** changes that, and starts the counts again: `l` **Loop,** a frame a second inside the
  MCP2515, nothing on the bus; `s` **Send,** ten frames a second with a running number; `r` **Receive,**
  which counts them; `2` 250 kbit/s; `5` 500 kbit/s, and Send then sends 200 a second. It touches none of
  D2, D3 and D4, and has not run on a board.
- **It prints a line a second,** and its last word sums it up:

  ```text
  LOOP 250k sent:12 back:12 us:400 ok
  SEND 250k sent:120 TEC:0 REC:0 EFLG:00 err:0 ok
  RECV 250k got:120 missed:0 TEC:0 REC:0 EFLG:00 err:0 ok
  ```

  TEC and REC are the MCP2515's error counters, the highest of that second, and EFLG its error flags.
  `err:1` means that it saw a faulty frame. Receive counts from the first number it gets. On the desk,
  without the shield, the line is `no answer from the MCP2515, or it was reset`.
- **What can hurt:** nothing here hurts you. A reversed supply, or more than 5.5 V, on the 5V pin destroys
  U1 and U2. 12 V or 24 V on a CAN line burns Rt1 and Rt2. This board has no supply of its own, but a wrong
  cable can bring one.
- **"Switch off"** means: USB out of every node, and the supply off at its output switch. If something
  smokes or gets hot: both at once.
- **Where things are.** The Nano sits on top, its USB socket at the end with J3. Its sockets are marked
  with its pin names. **Once the Nano is in, they are taken: measure at the long pins on the underside,**
  which carry the same names, with an insulated tip: RST and A7 are beside 5V. J4 is at the other end: H,
  GND, L, marked on the underside.

## Before power

1. **Look.** No Nano, nothing on J4. R1, R3, C7 and C9, between the sockets, have no bridges: the Nano will
   hide them. JP6 is closed on its 5V side only. JP3 and JP4 are open.
2. **Measure,** meter on ohms.

   | Red lead | Black lead | Good | If not |
   | --- | --- | --- | --- |
   | J4 H | J4 L | 122 to 127 Ω (calculated) | much less: a bridge. Open: JP7, JP8, Rt1 or Rt2 |
   | J4 H, then J4 L | GND | above 10 kΩ | near 0: a bridge at J4 or D1 |
   | Nano socket 5V | GND | climbs above 1 kΩ | near 0: a short near U1, U2, C7 or C9 |
   | Nano socket 5V | 3V3 | open | JP6 is closed on both sides |
   | Nano socket D10 | J3 CS | under 1 Ω | JP12 is open |
   | Nano sockets D2, D3 and D4, each | each pin of J3 | open | JP3 or JP4 is closed or bridged. On a Slice that would disturb its e-stop, INT or SYNC |
   | Nano socket RST, beside D0 | J3 RST | about 1 kΩ | near 0: R3 is bridged, and a Nano's reset would push 9.7 V into U1. Open: R3 or JP5 |

## First power, no Nano

Supply at 5.0 V, **limit 0.1 A**, output off: plus into the Nano socket marked 5V, minus into the socket
GND between RST and VIN. **Check the polarity at the wire ends with the meter: nothing protects U1 and U2
from a reversed supply.** Lay the board on something that does not conduct.

3. Output on. The supply shows under 0.03 A (calculated from the sheets). J4 H and J4 L each read 2.0 to
   3.0 V to GND (sheet), and within 0.1 V of each other.
   - Supply at its limit: output off, back to step 2. H or L outside that range: check U2, D1 and the
     solder at J4.
   - **Pass or fail:** output off, and take both wires out before a Nano goes in.

## With a Nano, on USB

4. Load the sketch with the Nano on the desk. Fit it, USB in: the 5V pin on the underside reads 4.3 to 4.9
   V (calculated).
   - Below 4.5 V U2 may switch itself off (sheet). For the bus steps then feed each Nano that reads below
     4.5 V at its VIN: USB out, supply at 8 V, limit 0.2 A for each, clipped with everything off to the
     underside pins VIN (plus) and GND beside it (minus). Supply on first, then USB.
5. **The controller alone.** The sketch prints `LOOP` lines that end in `ok`: the MCP2515 answers, and
   every frame comes back with its number. `us`, the time of a frame, is 330 to 500 at 250 kbit/s
   (calculated). That proves SPI, the reset and the crystal, but not U2 or the bus.
   - `no answer`: check JP12, D10 to D13, R1, and that J3 RST reads near 5 V. `not-in-mode` or
     `nothing-back`: check Y1, C1 and C2. `us` at 650 or more: Y1 is not 16 MHz.

## Two nodes

6. **The cable, with everything off.** Pin by pin with the meter: H to H, GND to GND, L to L under 1 Ω, and
   nothing else joined. To a can-nano-shield-fieldbus: an RJ45 breakout and a straight cable, H to 1, L to
   2, GND to 3, and nothing on 4 to 8. Its field supply stays off, and it runs from USB. Plug in both ends.
   H to L, at the pads on the underside, now reads 60 to 65 Ω (calculated): two terminations.
   - About 124 Ω: one end is not terminated, or a wire is open. About 41 Ω: a third termination. Every node
     between the ends needs JP7 and JP8 cut.
7. **Frames.** Send (`s`) on this board, Receive (`r`) on the other. The bus joins the grounds of both
   nodes: use one laptop for both, or run them from their batteries. Open both serial monitors first:
   opening one can reset its Nano. The sender's `TEC` may stand at up to 128 until the receiver runs, and
   then falls by one a frame: wait until its line ends in `ok`, and press `r` once more. `got` passes 1000
   in under two minutes, `missed` stays at 0, and both lines end in `ok`. Then switch off, swap the two
   keys, and repeat, so that both boards have sent and received.
   - If not, read both lines. This is what I expect from the rules of CAN, not a measurement:

     | Sender | Receiver | Look at |
     | --- | --- | --- |
     | `no-ack`, TEC at 128 | `silent` | the sender works, and nobody hears it: a wire open, H and L swapped, or the other node's 5V or U2 |
     | `no-ack` or `bus-off` | `garbled` | the second word of both lines: the bit rates differ. If they are the same: the receiver hears, but cannot answer. Check its U2, and that J3 SLT is low |
     | `bus-off` | any | the sender does not read back what it sends: H and L shorted, U2, or its 5V. Switch off, unplug J4, and send again: still `bus-off` is this board, `no-ack` is the cable or the other node |
     | `blocked` or `not-in-mode` | any | something holds the bus, or U2 says so. Switch off, unplug J4, and send again: `no-ack` is the cable or the other node. The same word: press `l`. If Loop is `ok`, it is this board's U2; if not, step 5 |
     | any | `not-in-mode` | the same, with the receiver's J4 unplugged and `s` on it |
     | `ok` | `missed` | the receiver lost frames. EFLG at 80: it read too slowly |
     | `errors` that stays | any | TEC or REC does not come back to 0: 5V on both nodes, the plugs, the terminations |

     **One missing termination does not show here** on a short cable. Only the 60 to 65 Ω of step 6 prove
     both.
8. **The lines on the oscilloscope.** Its ground on J4's GND: it is earthed, and so is GND from now on. At
   rest H and L sit at 2.0 to 3.0 V. During a frame H goes to 2.75 to 4.5 V, L to 0.5 to 2.25 V, and the
   difference is 1.5 to 3 V (sheet). The shortest pulse is 4 µs. 2 or 8 µs: the wrong key, or Y1 is not 16
   MHz.
   - One line does not move: check JP1 or JP2, and U2. In both cases take the oscilloscope off.
9. **A broken cable.** Pull the plug out of J4 while this board sends: `TEC` climbs to between 128 and 135
   and stays there, and the line says `no-ack`. Plug it in again: the frames go on, and `TEC` falls. If it
   needs a reset instead, write it down: the node will not recover by itself.

## At its limits

10. A cable of 1 m or less. Key `5` on both nodes: 500 kbit/s, 200 frames a second. When the sender's line
    ends in `ok`, press `r` once more. For 30 minutes `missed` stays at 0, 5V stays at 4.5 V or more on
    both nodes, and U2, on the underside, stays under 85 °C, my own limit.
    - `missed` climbs with TEC and REC at 0: the receiving sketch is too slow. TEC or REC above 0: go back
      to 250 kbit/s, and check the cable and the terminations.

## On a Slice

11. Take a Slice from the list [On a BREAD Slice](../README.md#on-a-bread-slice) that has passed its own
    page, on the bench supply, nothing on its outputs. Everything off: its Nano out, the shield in, J3 at
    the end where the Slice's Nano had its USB, the Nano with the Slice's own sketch on top. 12 V first,
    then USB. Repeat the Slice's e-stop step: it works as before.
    - The stop no longer works: everything off, take the shield out, and measure D2 to J3 again as in
      step 2. Such a shield must not go near a Loaf.

**After a CAN line has touched 12 V or 24 V:** everything off, unplug J4, and measure H to L as in step 2.
If it is not 122 to 127 Ω, replace Rt1 and Rt2: they are 0.125 W parts. Then repeat steps 3 and 7.

**A board that passes this page is still not ready for** more than two nodes, a long cable, 1 Mbit/s, nodes
on separate supplies (the bus is not isolated), or a stack on a Loaf. Also not tested: SLT, INT, the
filters and T1.

## Results

Write the values here, then make a [bench
record](https://github.com/feastorg/bread-infra/blob/main/spec/slice/bench-records.md) with the board's
stamp, both nodes, the sketch's commit and the instruments.

| What (step first) | Expected | Read | Date |
| --- | --- | --- | --- |
| Board's stamp, second node, sketch, instruments |  |  |  |
| 2: H to L / RST to J3 RST | 122 to 127 Ω / about 1 kΩ |  |  |
| 3: current / H and L to GND | under 0.03 A / 2.0 to 3.0 V |  |  |
| 4: 5V on USB | 4.3 to 4.9 V |  |  |
| 6: H to L, two nodes | 60 to 65 Ω |  |  |
| 7: frames missed of 1000, each way | 0 |  |  |
| 8: H / L during a frame | 2.75 to 4.5 V / 0.5 to 2.25 V |  |  |
| 10: frames missed / lowest 5V / U2 | 0 / 4.5 V or more / under 85 °C |  |  |
| 5, 9 and 11: as written | yes |  |  |
