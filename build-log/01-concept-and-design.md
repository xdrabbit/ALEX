# Build Log 01 — Concept & Design

**Date:** March 2026  
**Status:** Complete  
**Builder:** Tom ([@xdrabbit](https://github.com/xdrabbit))

---

## How This Started

I have MS. My left side is stronger than my right, though I'm right-handed. I can use my legs somewhat — they work, just not reliably. I wanted to get back on trails. Moab. Real terrain. Not a paved path.

I looked at commercial options. $9,500 for a Living Spinal or similar. Legs stuck straight out in front. No real power for sustained climbs. No independent suspension. No customization. Designed by a committee for the average case.

I'm not the average case. Nobody is.

So I decided to build it.

---

## Design Decisions Made in This Phase

### Seating Position
Rejected the recumbent/legs-forward position immediately. I have some leg function and I want to use it to brace on terrain. More importantly — I want to sit like a human on a machine, not like a patient on a device. ATV/motorcycle position. Feet down on pegs. Upright.

### 4WD vs 3WD
Looked at 3-wheel designs (Living Spinal uses 3). Rejected it. On sidehill terrain a 3-wheel platform has an inherent tipping axis. 4-wheel independent suspension keeps all four contact patches on the ground. Safer. Period.

### Power Target
6000W total / 1500W per wheel. Not for speed — for torque headroom. The worst moment on a trail is running out of power mid-obstacle. 1500W per wheel means I never get there.

### Tires
MTB 26" knobby. Not car tires. Not ATV tires. Mountain bike tires — massive selection, tubeless capable, great trail grip, reasonable weight.

### Control
Left-hand dominant. Hall effect joystick — no potentiometers to wear out. Adjustable mount so I can dial in the exact position for my grip on any given day.

### AI Terrain System
Onboard NVIDIA Jetson Orin. Monitors IMU, per-wheel torque feedback, joystick patterns. Learns terrain. Proactive torque redistribution. The goal is a co-pilot that gets better the more I ride. Trained on blackbird (AMD Ryzen 7 9700X, 64GB DDR5, dual RTX 3090s). Runs inference on the Jetson.

### Donor Platform
Chinese 110cc youth ATV. ~$800. Buy complete, strip the engine. Keeps the A-arm suspension corners, hubs, knuckles, brakes. Frame as skeleton to modify. This is the "least custom fabrication" approach — proven geometry out of the box.

---

## Name

**A.L.E.X. — Adaptive Liberation EXpedition**

Named in the spirit of Alex Honnold — who proved that with preparation, commitment, and refusal to accept limits, you can access places people said you couldn't.

---

## What's Next

- Source and purchase donor ATV
- Teardown and inventory what's worth keeping
- Begin frame modification planning

→ See [Build Log 02](/build-log/02-donor-teardown.md)
