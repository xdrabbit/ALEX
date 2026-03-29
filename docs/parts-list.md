# Parts List

> Status: **Research Phase** — prices and sources will be confirmed as build progresses.
> Last updated: 2026

---

## Donor Platform

| Part | Source | Est. Cost | Notes |
|------|--------|-----------|-------|
| Chinese 110cc youth ATV (complete) | Local Craigslist / Facebook Marketplace / TaoTao dealers | $600–900 | Buy complete, strip engine/drivetrain. Keep: frame, A-arms, hubs, knuckles, brakes, shocks. TaoTao, Coolster, HHH all use same clone geometry |

**Why this platform:**
- Double A-arm independent front suspension standard
- ~31" wheelbase, ~30" width — right scale for single rider
- Massive parts aftermarket, cheap forever
- $800 buys you proven suspension geometry you'd spend weeks fabricating

---

## Motors

| Part | Source | Est. Cost | Notes |
|------|--------|-----------|-------|
| 4x QS Motor 205 series hub motors, 1500W | QSMotor.com / AliExpress | ~$250/ea (~$1,000 total) | Laced to order into your chosen rim. Specify 48V, dropout width to match hubs |
| 4x MTB rims (26") | Local bike shop / Jenson USA | ~$30–60/ea | Get rims laced by QS or lace yourself |

**Motor notes:**
- QS 205 is purpose-built for low-speed high-torque applications
- Order with hall sensors for VESC compatibility
- Specify axle width to match your donor hub spacing

---

## Motor Controllers

| Part | Source | Est. Cost | Notes |
|------|--------|-----------|-------|
| 4x VESC 6 MkVI (or Flipsky 75100) | VESC-Project.com / Flipsky.net | ~$150–200/ea (~$700 total) | One per wheel. CAN bus links all four. Open source firmware |

**VESC notes:**
- VESC Tool (free) handles all configuration
- Traction control, torque limiting, regen braking built in
- CAN bus allows Jetson/Pi to command all four from single connection
- Flipsky 75100 is solid budget alternative to official VESC 6

---

## Battery

| Part | Source | Est. Cost | Notes |
|------|--------|-----------|-------|
| 48V 20Ah LiFePO4 pack | Alibaba / Roypow / Dakota Lithium | ~$400–600 | LiFePO4 chemistry: safer, longer cycle life than Li-ion. BMS included |
| Battery enclosure (IP67) | Amazon / Hammond Manufacturing | ~$50 | Waterproof. Mount low and centered for CG |

---

## Compute / Control

| Part | Source | Est. Cost | Notes |
|------|--------|-----------|-------|
| NVIDIA Jetson Orin NX (8GB) | Arrow / Mouser / NVIDIA store | ~$500 | Edge AI for terrain system. Runs inference locally, no cloud |
| Jetson carrier board | Seeed Studio / Waveshare | ~$80 | Choose one with CAN bus support |
| IMU (9-DOF) | Adafruit BNO085 | ~$20 | Tilt, acceleration, roll data for terrain AI |
| Hall effect joystick | CH Products / Curtiss-Wright | ~$80–150 | Left hand primary. No pots = no wear. Waterproof preferred |
| Right hand control panel | Custom (rocker switches + panel) | ~$50 | Speed mode, brakes, horn, lights |

---

## Suspension Upgrades

| Part | Source | Est. Cost | Notes |
|------|--------|-----------|-------|
| Upgraded A-arms (wider) | JetMoto / eBay ATV parts | ~$150 | Stock Chinese ATV A-arms are narrow — wider is more stable |
| Upgraded coilover shocks x4 | KYB / cheap piggyback reservoir type | ~$200 | Stock shocks have almost no travel. Upgrade all four |

---

## Structure

| Part | Source | Est. Cost | Notes |
|------|--------|-----------|-------|
| Roll bar steel (1.5" chromoly DOM) | Online Metals / local steel supplier | ~$100 | Chromoly for strength/weight. Bend to fit |
| Weld-in bungs, gussets, hardware | Various | ~$50 | |
| ATV/UTV bucket seat | Amazon / Jegs / Summit Racing | ~$100–200 | Low mount, good lateral support for slopes |
| Footpegs / footrest platform | ATV aftermarket | ~$40 | Adjustable preferred |

---

## Electrical / Misc

| Part | Source | Est. Cost | Notes |
|------|--------|-----------|-------|
| Wiring (12AWG, 10AWG, 8AWG) | Wire Barn / Amazon | ~$60 | Size for current, not cost |
| Anderson connectors (SB50/SB120) | PowerWerx | ~$40 | For battery connections |
| Waterproof connectors (XT90, Deutsch) | Amazon / Del City | ~$40 | All exposed connections waterproof |
| Main fuse / breaker | Blue Sea Systems | ~$30 | Proper marine-grade |
| Electrical enclosure (IP67) | Hammond / Polycase | ~$50 | Houses VESCs and compute |
| CAN bus cable | Amazon | ~$20 | Links all four VESCs + Jetson |

---

## Total Estimate

| Category | Low | High |
|----------|-----|------|
| Donor platform | $600 | $900 |
| Motors + rims | $900 | $1,200 |
| VESCs | $600 | $800 |
| Battery | $400 | $600 |
| Compute/control | $700 | $850 |
| Suspension upgrades | $300 | $400 |
| Structure/seat | $250 | $400 |
| Electrical/misc | $240 | $300 |
| **TOTAL** | **~$3,990** | **~$5,450** |

---

## What's Not In This List

- Tools (assumed you have them or can borrow)
- Safety gear
- Paint / finishing
- Lights (add if desired, easy)
- Trailer / transport for the build

---

*This list will be updated with actual purchased parts, real prices, and supplier reviews as the build progresses.*
