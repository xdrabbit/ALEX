# Build Log 01 — The Concept

**Date:** March 2026  
**Builder:** Tom ([@xdrabbit](https://github.com/xdrabbit))  
**Status:** Pre-build / Design phase

---

## Where This Started

I have MS. My left side works better than my right, even though I'm right-handed. I've restored two International Scouts for wheeling in Moab. I know suspension, I know fabrication, I know what it takes to build something that survives real terrain.

And I got tired of looking at $9,500 machines that put you flat on your back with your legs stuck out, built for liability instead of actual trail use.

So we're building something better. For less. And putting every step here so anyone can do the same.

---

## The Design Brief (Rough)

- **4WD** — individual wheel control, tank-style turning capability
- **Independent suspension all four corners** — articulate over obstacles, not into them
- **MTB tires** — 26", knobby, tubeless-capable
- **Upright seating** — ATV/motorcycle position, feet down, not reclined
- **Left-hand joystick primary** — hall effect, adjustable mount
- **6000W total power** — 1500W per wheel, for torque not speed
- **Roll bar** — because we're not stupid
- **AI terrain system** — onboard Jetson Orin, learns terrain patterns, predictive stability
- **Open source** — MIT license, everything documented, GitHub forever

---

## Key Decisions Made So Far

### Donor Platform: Chinese 110cc Youth ATV
Buy one complete for ~$800. Strip the engine and drivetrain. Keep everything else — A-arms, hubs, knuckles, brakes, frame as skeleton. The suspension geometry is already engineered. The parts are available forever for cheap. This is not a compromise — this is smart.

### Hub Motors vs Mid-Mount
We explored both. Going **mid-mount motors with CV axles** to existing hubs because:
- Keeps unsprung weight low (suspension works properly)
- Motors are frame-mounted (easier to swap if one fails on trail)
- Tom is very comfortable with CV axles from Scout restorations
- Uses donor hub assemblies — proven bearings, standard replacement parts

### VESC for Motor Control
One VESC per wheel. CAN bus links all four. VESC Tool handles configuration. Traction control, torque limiting, and regen braking are built in. This is the right choice — open source, massive community, endlessly configurable.

### NVIDIA Jetson Orin for AI System
Not a Raspberry Pi. The Jetson Orin runs real ML inference locally. It reads IMU data, wheel torque feedback, and joystick input — and learns to anticipate terrain rather than just react to it. This is genuinely new territory for open-source adaptive mobility.

### Seating Position
Upright. Feet down. ATV bucket seat with lateral support. This matters enormously for MS specifically — on bad days you need the seat to hold you, not just support you. The seat is doing work.

---

## What's Next

1. Source donor ATV — local Craigslist / FB Marketplace hunt begins
2. Finalize motor selection — contact QS Motor for 48V 1500W hub motor specs
3. VESC selection — VESC 6 vs Flipsky 75100 cost/feature comparison
4. Battery spec — 48V 20Ah LiFePO4, source comparison
5. Begin Jetson Orin AI architecture design

---

## The Name

**A.L.E.X. — Adaptive Liberation EXpedition**

Named in spirit after Alex Honnold. Not because this build is extreme — but because the philosophy is the same: meticulous preparation, zero shortcuts, and refusing to let conventional limits define where you can go.

---

*Follow along. Ask questions. Fork it and build your own.*
