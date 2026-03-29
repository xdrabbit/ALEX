# Bill of Materials — ALEX v1.0

> Status: DRAFT — actively being refined during build phase
> All prices in USD, approximate, as of early 2026

---

## Donor Platform

| Item | Source | Est. Cost | Notes |
|------|--------|-----------|-------|
| Chinese 110cc youth ATV (complete) | Local dealer / Amazon / Facebook Marketplace | $700–900 | TaoTao, Coolster, HHH — any with double A-arm front suspension. Buy complete, strip engine. |

**Keep from donor:** A-arms, knuckles, hubs, brake assemblies, shocks (upgrade later), frame as starting skeleton
**Remove:** Engine, gas tank, air box, exhaust, CDI, handlebar assembly

---

## Motors & Drive

| Item | Source | Est. Cost | Notes |
|------|--------|-----------|-------|
| QS Motor 205 hub motors x4 (1500W, 48V) | QSMotor.com / AliExpress | $250–350 each | Specify laced into 26" MTB rim. Order all 4 matched. |
| CV axle shafts x4 (custom length) | TBD during frame measurement | $50–100 each | Sized to your track width after frame mod |
| Hub adapters / flanges x4 | Machine shop or off-shelf | $50–150 | Mates motor output to existing donor hubs |

---

## Electronics & Control

| Item | Source | Est. Cost | Notes |
|------|--------|-----------|-------|
| VESC 6 MkV x4 | Trampa / Spintend | $150–200 each | One per motor. CAN bus linked. |
| NVIDIA Jetson Orin (8GB) | Arrow / Digi-Key | $499 | AI terrain brain. Overkill today, grow into it. |
| Raspberry Pi 4 (backup/fallback controller) | Adafruit / Amazon | $75 | Fallback if Jetson has issues |
| CAN bus hat for Pi | Amazon | $20 | |
| Hall effect joystick (left mount) | CH Products / Curtiss-Wright | $80–150 | No pots. Hall effect only. Will last. |
| IMU — BNO085 9-DOF | Adafruit | $20 | Tilt, pitch, roll for AI system |
| Right panel rocker switches (mode, lights, horn) | Amazon | $30 | Waterproof rated |
| Kill switch / emergency stop (tether) | Amazon | $20 | Mounted accessible right side |

---

## Power

| Item | Source | Est. Cost | Notes |
|------|--------|-----------|-------|
| 48V 30Ah LiFePO4 battery pack | Epoch / Battleborn / AliExpress | $400–700 | LiFePO4 specifically — safest chemistry for outdoor use |
| 48V BMS (80A continuous) | AliExpress / DALY | $60–100 | Matched to battery |
| 48V 10A charger | AliExpress | $60 | |
| Main fuse / contactor | Blue Sea Systems | $40 | |
| Wiring — 8AWG and 12AWG | Amazon / eBay | $80 | Marine grade, tinned copper |
| Waterproof connectors (Anderson SB50, XT90) | Amazon | $40 | |
| Cable management / split loom | Amazon | $30 | |

---

## Frame & Suspension Upgrades

| Item | Source | Est. Cost | Notes |
|------|--------|-----------|-------|
| Chromoly steel tube (1" and 1.25") | Online Metals / local | $150–200 | Frame extensions and motor mounts |
| Weld-on tube connectors / gussets | Amazon / Speedway Motors | $50 | |
| Coilover shocks x4 (upgrade from donor) | Amazon / Ebay — DNM or similar | $200–300 | Donor shocks are junk. Upgrade these. |
| Wider A-arm kit (front) | JetMoto / eBay | $150–200 | Adds ~2" track width per side up front |
| Wheel spacers (rear) | Amazon | $60 | Match front track width increase |

---

## Seating & Controls

| Item | Source | Est. Cost | Notes |
|------|--------|-----------|-------|
| UTV bucket seat (low mount) | Amazon / Summit Racing | $100–200 | Corbeau, PRP, or similar. Lateral support matters. |
| Seat mounting plate / slider rail | Speedway Motors | $50 | Allows fore/aft adjustment |
| Joystick mount arm (left) | Fab from tube or RAM mount system | $30–80 | Must be adjustable |
| Footpeg platform (both sides) | Fab from plate steel | $30 | Welded in. Rubber surface. |
| Right side control panel | Fab from aluminum plate | $20 | Houses mode switch, kill, lights |

---

## Roll Cage

| Item | Source | Est. Cost | Notes |
|------|--------|-----------|-------|
| 1.5" chromoly tube for main hoop | Online Metals | $80–120 | Bent to shape. Weld to frame. |
| Tube bender rental | Local fab shop | $0–50 | Or bend at shop |
| Gusset plate stock | Online Metals | $30 | |

---

## Estimated Total

| Category | Low | High |
|----------|-----|------|
| Donor platform | $700 | $900 |
| Motors & drive | $1,200 | $1,800 |
| Electronics & control | $950 | $1,200 |
| Power system | $640 | $1,000 |
| Frame & suspension | $610 | $950 |
| Seating & controls | $230 | $550 |
| Roll cage | $110 | $220 |
| **TOTAL** | **~$4,440** | **~$6,620** |

---

> This will be refined as the build progresses. Real costs will be logged in the build log.
> Commercial equivalent: $9,500–$12,000 for a machine you didn't design.
