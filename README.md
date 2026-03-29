# A.L.E.X.
### Adaptive Liberation EXpedition

> *"Freedom of movement shouldn't have a $10,000 price tag."*

---

## What is ALEX?

ALEX is a fully open-source, 4-wheel drive electric all-terrain mobility vehicle designed for real trail use — rocks, roots, slopes, and everything else the backcountry throws at you.

It is **not** a wheelchair. It is not a mobility scooter. It is a purpose-built electric expedition machine designed to go where you want to go.

ALEX was designed and built by a person with MS who refused to accept that trail access costs $9,500 and comes with someone else's design decisions. It is documented completely — every part, every weld, every line of code — so that anyone with the will to build it can.

---

## Why This Exists

Commercial all-terrain power chairs run $8,000–$12,000. They are designed by committees, built to the lowest common denominator, and offer zero customization for the person who actually has to live in them.

ALEX exists to change that. If you have a garage, some mechanical aptitude, and the will to build — you can have something better. For a fraction of the cost.

---

## Design Philosophy

- **Trail capable first.** Not "can handle a gravel path." Actually trail capable.
- **4-wheel independent suspension.** Each wheel articulates independently so the chassis stays planted and the rider stays stable.
- **Upright seating.** ATV/motorcycle position — feet down, not out. Because dignity matters.
- **Left-hand primary control.** Single hall-effect joystick. Fully tunable via VESC.
- **6000W total power** (1500W per wheel). Not for speed. For torque when you need it.
- **AI terrain adaptation.** Onboard ML model (NVIDIA Jetson) learns terrain and rider patterns to proactively adjust torque distribution and suspension response.
- **Open source everything.** Hardware, software, build log, parts list. All of it.

---

## Key Specs (Target)

| Spec | Value |
|------|-------|
| Drive | 4WD, independent per wheel |
| Motors | 4x hub motors, 1500W each |
| Total Power | 6000W |
| Battery | 48V LiFePO4, 30-40Ah |
| Suspension | 4-wheel independent A-arm |
| Tires | MTB 26" knobby |
| Controller | VESC x4 via CAN bus |
| Brain | NVIDIA Jetson Orin |
| Input | Hall-effect joystick, left-hand dominant |
| Roll protection | Full roll cage |
| Seating | Upright ATV position, UTV bucket seat |

---

## Donor Platform

The suspension, hubs, knuckles, brakes, and base frame come from a **Chinese 110cc youth ATV** (~$800 new). Strip the engine and drivetrain — you just bought proven 4-corner A-arm suspension geometry for parts cost.

See [`/hardware/donor-platform`](/hardware/donor-platform) for selection guide and teardown notes.

---

## Repository Structure

```
ALEX/
├── README.md               ← You are here
├── bom/                    ← Full bill of materials with sources and costs
├── docs/                   ← Design philosophy, decisions, guides
├── hardware/
│   ├── donor-platform/     ← ATV selection, teardown, what to keep
│   ├── frame-modifications/← Frame extension, motor mount fabrication
│   ├── suspension/         ← Suspension setup, geometry, shocks
│   ├── motor-mounting/     ← Hub motor to CV axle to hub assembly
│   ├── electrical/         ← Wiring diagrams, schematics, battery
│   ├── seating-controls/   ← Seat fab, joystick mount, footpegs
│   └── roll-cage/          ← Roll cage design and fab
├── software/
│   ├── vesc-config/        ← VESC settings, tuning profiles per terrain
│   ├── controller/         ← Joystick → Jetson → VESC pipeline
│   ├── ai-terrain/         ← ML model for terrain adaptation
│   └── tuning-profiles/    ← Saved profiles (trail, rock, flat, bad-day)
├── build-log/              ← Chronological build documentation with photos
└── media/                  ← Photos and videos
```

---

## The AI Terrain System

ALEX includes an onboard NVIDIA Jetson Orin running a lightweight ML model that monitors:

- IMU data (tilt, pitch, roll, acceleration)
- Per-wheel torque feedback from VESC
- Joystick input patterns
- GPS terrain context (future)

Over time it learns *your* patterns on *your* terrain and begins anticipating — redistributing torque, modulating response — before you feel the problem. Not reactive. Predictive.

Documented in [`/software/ai-terrain`](/software/ai-terrain).

---

## Inspired By

Alex Honnold — who proved that with enough preparation, commitment, and refusal to accept limits, you can access places people said you couldn't.

---

## Built By

Tom — retired Intel prototype engineer, International Scout restorer, Moab wheeling enthusiast, and person with MS who wanted his trails back.

**GitHub:** [@xdrabbit](https://github.com/xdrabbit)

---

## License

MIT — take it, build it, improve it, share it back.

---

## Contributing

See [`/docs/CONTRIBUTING.md`](/docs/CONTRIBUTING.md)

If you build your own ALEX, open a PR with your build log. This repo belongs to everyone who needs it.
