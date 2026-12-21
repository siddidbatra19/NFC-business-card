# NFC Business Card PCB
A custom-designed NFC business card built around the NXP NT3H2111 NFC chip. Instead of using a traditional paper business card, I designed a compact PCB that allows people to access my digital portfolio by simply tapping their phone against it.

## Project Overview
The goal was to create a functional, reusable digital business card that combines PCB design, NFC technology, and a bit of personal creativity.
I designed the PCB from scratch, including the circuit schematic, component placement, routing, and custom silkscreen.
One of my favourite details is the two LEDs integrated into the two dots above the letters in my name. They add a small lighting feature while keeping the design personal.

## Features
- NFC-enabled digital business card.
- Tap-to-access digital portfolio.
- NXP NT3H2111 NFC tag IC.
- Two integrated LEDs.
- Custom PCB layout and silkscreen.
- Fully SMD component design.
- Compact, credit-card-inspired form factor.

## How It Works
1. The NT3H2111 NFC chip stores the information used to direct a phone to my digital portfolio.
2. A compatible smartphone is placed near the NFC antenna.
3. The phone reads the NFC tag.
4. The stored link opens the digital portfolio in the phone's browser.

No battery or microcontroller is required for the NFC functionality.

## Components Used
| Reference | Component | Package | Quantity |
|---|---|---|---:|
| U1 | NXP NT3H2111W0FHKH NFC IC | XQFN-8 | 1 |
| C1 | 220nF Capacitor | 0603 | 1 |
| D1, D2 | LEDs | 0805 | 2 |
| R1, R2 | 220Ω Resistors | 0603 | 2 |

All electronic components are SMD, keeping the board compact and low-profile.

## PCB Manufacturing Cost
I ordered 5 PCBs for a total manufacturing cost of approximately **$34 CAD**.

| Item | Cost |
|---|---:|
| 5 custom PCBs | $34.00 CAD |
| Cost per PCB | $6.80 CAD |

The $34 order cost covers the PCB manufacturing order. Component and assembly costs are not included in this figure.

## Tools & Technologies
- KiCad – Schematic design and PCB layout.
- NXP NT3H2111 – NFC communication and data storage.
- SMD components – Compact electronic design.
- PCB fabrication – Custom board manufacturing.
---

**Designed and developed by Sid.**
