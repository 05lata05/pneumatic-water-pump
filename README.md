# Pneumatic Water Pump – CAD, FEM and CAM in SOLIDWORKS 2025

Course project for **040510 – Technology of Digitalization in Manufacturing Engineering**, Tongji University (PoliTong double degree, Politecnico di Torino), autumn 2026.

Author: Luigi Latagliata

The question behind the project: can one 3D model take a part from the design to the CNC machine, and what still has to be checked by a person along the way?

## The pump

A double-acting pneumatic cylinder (Ø60 bore) drives a single plunger water pump (Ø50 bore) through a common rod, with a hand-operated air distributor. With 0.6 MPa of air the theoretical water pressure is about 0.86 MPa, and each stroke (85 mm) moves about 0.17 L of water.

- 20 parts modelled in SOLIDWORKS, plus Toolbox fasteners
- O-ring seals on pistons and rod, flat gaskets between barrels and caps
- Fits: Ø20 H8/f7 (rod), Ø60/Ø50 H9/f8 (pistons), Ø60 H8/f7 (water barrel)
- Mass of the assembly: 9.18 kg

## What is in the repository

| Folder | Content |
|---|---|
| `report/` | Final report (PDF, 25 pages) |
| `latex/` | LaTeX source of the report, figures and NC listing |
| `cad/` | SOLIDWORKS parts, assembly (`Pneumatic Water Pump.SLDASM`) and drawings |
| `drawings/` | Drawings in PDF: PWP-03 (rear cap), PWP-ASM-01 (exploded + BOM), PWP-ASM-02 (dimensions and section) |
| `fea/` | Static study report of the rear cylinder cap (SOLIDWORKS Simulation) |
| `cam/` | NC program of the rear cap, with the manual edits (M05/M00 stop, G55 second setup, corrected drill data) |
| `videos/` | Exploded view animation and CAM machining simulation |

## Main results

- **FEM, rear cap (6061-T6, 0.6 MPa):** peak von Mises stress 16.6 MPa, minimum factor of safety 16.5
- **Buckling, piston rod (AISI 304):** hand calculation (Euler/Johnson) 46.9 kN, SOLIDWORKS buckling study 45 kN (load factor 26.5)
- **CAM:** two setups (holes, then pocket), about 2.9 min with the corrected drill speed

To open the CAD files, keep all files of `cad/` in the same folder and open the assembly with SOLIDWORKS 2025 or newer.
