# Bus 18 — The City

A browser simulation of a weak rural distribution feeder carrying a few hundred electric
vehicles. You pick a charging controller and watch what it does to the voltage across the
feeder over one day.

## Award

2026 IEEE Metaverse Grand Challenge for Simulation-Based Learning
IEEE Smart Cities Award, Sustainable Smart Cities and Urban Innovation track
Team EV Solvers, Bangladesh

- Md. Rifat Rahman, Bangladesh University of Engineering & Technology (BUET)
- Dr. Md. Forkan Uddin, Bangladesh University of Engineering & Technology (BUET)

Certificate: [`certificate.pdf`](certificate.pdf), signed by Georges Zissis,
IEEE Smart Cities Chair.

Official results: https://metaversereality.ieee.org/competition/

## Open it

**https://rifat137710.github.io/IEEE-Metaverse-Challenge-2026/**

Runs in any browser. No install, no login, no headset. Works on a phone.

| Part | Path | What it is |
| --- | --- | --- |
| The lesson | `/` | Six short lessons on one live simulation. Four controls. Start here. |
| The console | `/trainer/` | You run the feeder. Six stages, then a procurement decision. |
| The city | `/city/` | The same feeder in 3D. Stand under a street light as the voltage falls. |

All three run the same power flow on the same feeder over the same day.

## The model

Built on the IEEE 33-bus Baran–Wu radial distribution feeder at 12.66 kV, solved with a
backward/forward sweep over a full day in five-minute steps. The acceptable voltage band
is 0.95 to 1.05 pu.

Validated against the published base case:

| | This solver | Published |
| --- | --- | --- |
| Minimum voltage | 0.9131 pu at bus 18 | 0.9131 pu at bus 18 |
| Total loss | 202.68 kW | 202.68 kW |

## Results

Out of 288 steps in the day, how many left the voltage band, and how many of the 287
drivers got the charge they asked for.

| Controller | Steps out of band | Drivers served |
| --- | --- | --- |
| Uncoordinated | 195 | 282 |
| Droop | 83 | 162 |
| Plain RL | 33 | 76 |
| Shielded RL | **24** | **159** |
| Empty feeder (no charging) | 29 | 0 |

Two things to notice.

1. An empty feeder still leaves the band 29 times. The feeder is weak on its own. 24 is
   below that, so the shielded controller is not just staying out of the way.
2. Plain RL looks safe because it refuses to charge anyone. Served 76 of 287.

The safety layer sits between the controller and the feeder and corrects the setpoints
before they are applied, projecting each request onto the set that keeps every bus inside
the band.

### The trap

Train the same plain RL controller on a stiff feeder, then run it on the weak one. It
records the best safety score of any controller and serves **0 of 287 drivers**, at a
net cost of **-$315**. A scorecard that only measures violations calls this the winner.

The console ends on a procurement decision drawn from a table that is telling the truth
and still leading you to the wrong answer.

## Copyright

Copyright © 2026 Md. Rifat Rahman. All rights reserved.

This repository is published so the work can be viewed and assessed. No licence is
granted to copy, modify, redistribute or reuse any part of it. Ask first.
