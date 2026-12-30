---
mpn: DK-SI-AGI027FD
name: Agilex 7 I-Series Transceiver-SoC (4x F-Tile)
status: active
url: https://www.altera.com/products/devkit/po-3248/agilex-7-fpga-i-series-transceiver-soc-development-kit-4x-f-tile
vendor: altera
price: null
device: { part: AGIB027R31B1E1VC, vendor: altera }
---

## Memory
- DDR4 16GB 72-bit ECC DIMM
- DDR4 8GB 72-bit ECC

## Clocking
- Programmable

## PCIe
- MCIO Gen4 x4

## Video
- SDI In x1
- SDI Out x1

## Networking
- QSFP-DD x2
- QSFP-DD800 x1

## USB UART/JTAG
- Type-B JTAG

## Expansion
- FMC+ "FMCA" VADJ 1.2V
- FMC+ "FMCB" VADJ 1.2V

## Features
- Power monitoring

## Notes

VADJ on both FMC+ slots (FMCA = FMC-A J7, FMCB = FMC-B J9) is fixed at 1.2 V by a factory-fitted 0 Ω strap to the 1.2 V I/O rail (R1122 / R1180); an unpopulated 0 Ω option (R1123 / R1181) allows re-strapping to 1.8 V by board rework only. There is no jumper and no IPMI-based auto-negotiation — the LA pairs go straight to the FPGA's 1.2 V banks (3B / 2F) in the default build, and a schematic design note next to the strap warns "SUPPORT ONLY FOR SPECIFIC 1.8V IO STANDARD FMC+ CARDS." (MAX3378E level translators for a few FMC-A signals are present on the PCB but not populated.)

Each slot carries 16 FGT transceiver lanes (DP0-15) and all 34 LA pairs. GBTCLK0-3 from each slot reach the F-Tile reference clock inputs only through Si53307 clock multiplexers that select the on-board clock by default; set the MUX DIP switches (S10.2 and S22 for FMC-A, S23 for FMC-B) or the system MAX 10 override to use a clock from the FMC+ card.
