# Waste Heat Recovery using Thermoelectric Generators

B.Tech Project (BTP), Discipline of Mechanical Engineering, Indian Institute of Technology Indore       
**Author:** Jaajimoggala Ramaraju (230003028)  |  **Guide:** Prof. Harekrishna Yadav, Associate Professor

## Overview

A large share of the energy used in industry is rejected to the surroundings as low-temperature heat. A thermoelectric generator (TEG) converts a temperature difference directly into electrical power, with no moving parts, so it is a natural candidate for recovering part of this heat.

The power of a TEG depends on the temperature difference across it. For a given heat source, that difference is set mainly by how well heat is removed on the cold side. This project therefore asks a practical question: **how much more power does better cold-side cooling give, and is that gain larger than the power the cooling device itself consumes?**

To answer it, an experimental platform was designed and built from scratch, the sensors were fabricated and calibrated in-house, and four cooling methods were compared on measured data.

## Objectives

1. Build a repeatable laboratory platform for thermoelectric waste-heat recovery.
2. Fabricate and calibrate T-type thermocouples for the temperature measurements.
3. Characterize the electrical output (V, I, P and maximum power point) of TEG1-199-1.4-0.5 and TEC1-12706 modules used as generators.
4. Compare natural convection, finned, fan-assisted and synthetic-jet cooling.
5. Judge each cooling method by **net useful power**, not by gross output alone.

## Experimental platform

| Item | Details |
|---|---|
| Heat source | Self-built SS 304 hot plate, electrically heated from a GW Instek PSW 30-108 DC supply |
| Modules | TEG1-199-1.4-0.5 (generator) and TEC1-12706 (cooler module operated as a generator) |
| Interface | Thermal grease, aluminium angle brackets and threaded rods for clamping, insulating base with Kapton tape |
| Temperature sensors | T-type (copper-constantan) thermocouples made by graphite-arc welding |
| Data acquisition | Hioki Memory HiLogger with U8552 module, six thermocouple channels, voltage logging |
| Electrical load | GW Instek PEL-3041 programmable electronic load in constant-resistance mode, with a digital multimeter for checks |
| Cooling cases | Natural convection; 2.5 cm aluminium fins; fins with an axial fan; synthetic jet (125 Hz, 4 V r.m.s., Z/D = 6, 14 mm orifice) |

### Thermocouple fabrication and calibration

Copper and constantan wires were twisted and their tips fused by a short graphite-arc discharge to form a clean bead. All six channels were calibrated against a reference thermometer from about 0 to 100 °C. The offsets lie between -0.9 °C and +0.75 °C, inside the ±1 °C acceptance band. A separate check of one thermocouple's voltage against temperature gave a linear relation of about 46 µV/°C (R² = 0.9992), crossing zero near the ambient reference temperature, as expected for a differential thermocouple signal.

## Method

1. **Load sweeps.** The electronic load was stepped through a range of resistances. At each step the voltage and current were recorded and the power was calculated as P = V × I. The maximum power point was read from the P-R and P-I curves.
2. **Cooling comparison.** The cold-side arrangement was changed while the hot side was kept the same. Temperature difference and maximum power were compared across the four cases.
3. **Net power.** Net useful power was taken as the output minus the electrical input of the cooling device: P_net = P_TEG - P_cooling.
4. **Validation.** Results were checked against a Thevenin source model, against temperature scaling, and against published trends.

## Results

### Electrical characteristics

The V-I curves are straight lines, so each module set behaves as a linear voltage source with an internal resistance. Open-circuit voltage and internal resistance come from the intercepts of the V-I line.

| Module | Hot-plate set point | V_oc | R_int | Load at max power | V_mpp | I_mpp | Max power |
|---|---|---|---|---|---|---|---|
| TEG1-199-1.4-0.5 | 100 °C | 4.08 V | 3.19 Ω | 3.20 Ω | 2.04 V | 0.64 A | **1.30 W** |
| TEG1-199-1.4-0.5 | 150 °C | 4.56 V | 3.40 Ω | 2.90 Ω | 2.15 V | 0.72 A | **1.55 W** |
| TEC1-12706 | 100 °C | 3.76 V | 3.00 Ω | 3.41 Ω | 1.96 V | 0.61 A | **1.21 W** |

- Raising the set point from 100 °C to 150 °C increased the TEG power by 19%.
- At the same 100 °C set point the TEG module gave about 7% more power than the TEC module.
- The power peak is broad: any load between about 2.3 Ω and 4.5 Ω keeps at least 95% of the maximum.
- The TEG1-199 tolerates a higher hot-side temperature than the TEC1-12706, whose solder limits the hot side to 138 °C.

### Cold-side cooling comparison (TEC1-12706, 100 °C)

| Cooling | Temperature difference | Max power | Gain over natural convection |
|---|---|---|---|
| Natural convection | 25.0 °C | 0.62 W | - |
| Fins (2.5 cm) | 33.5 °C | 0.85 W | +37% |
| Fins + fan | 40.0 °C | 1.05 W | +69% |
| Synthetic jet | 45.3 °C | 1.21 W | +95% |

The synthetic jet gave the largest temperature difference (+81% over natural convection) and the largest output. Power rose roughly in proportion to the measured temperature difference, not with its square. This indicates that the difference measured at the module edges is larger than the difference actually acting across the thermoelectric legs, because of temperature drops at the interfaces and cooler plate edges.

### Fin analysis

For 2.5 cm aluminium fins the fin efficiency is about 0.99 in natural convection and 0.96 with forced air. The fins are thermally short, so they are not the limiting element: the gain from fins comes from the added surface area.

### Net useful power

The fan draws about 1 W and the synthetic-jet actuator about 1.2 W. Their gains over natural convection are 0.43 W and 0.59 W, so after deducting the input, the net power is about 0.05 W for the fan and 0.01 W for the jet. Passive fins (0.85 W, no input power) give the highest net power in the setup tested.

Part of the airflow from the fan and the jet falls outside the cold faces of the modules and cools only the surroundings, so the whole electrical input is not used where it is needed. Ducting the flow onto the cold faces, or using a lower-power driver, is expected to move the net result in favour of active cooling. The break-even input for a net gain over passive fins is about 0.20 W for the fan and 0.36 W for the jet.

## Validation

- The maximum power agrees with the Thevenin estimate V_oc² / (4 R_int) to within 2.5% for all three cases.
- The product V_mpp × I_mpp reproduces the measured maximum within about 1%.
- The load at maximum power lies close to the internal resistance, as maximum power transfer requires.
- The 19% rise of power from 100 °C to 150 °C is predicted to within 2% from the measured rise of V_oc and R_int.
- Thermocouple uncertainty (about 1.3 °C on a temperature difference) is much smaller than the differences between cooling cases, so the ranking of the methods is reliable.
- The trends match published work: output follows the temperature difference created by cold-side airflow, maximum power occurs near the matched load, and fan power can cancel the gain in net output.

## Main challenge: non-uniform hot-plate heating

In its first infrared inspection, before the load tests, the hot plate showed a wide, flat central region at nearly constant temperature. After the full test series, which included repeated heating to 100 °C and 150 °C, mounting and removal of the modules and many clamping cycles, the thermogram showed a patchy temperature field with isolated hot corners and cooler patches across the middle.

This is the largest single factor holding the measured output below what the set point suggests:

- the average temperature difference across the module faces is lower than the set point implies, and power scales with it,
- each module sees a different hot-side temperature,
- thermocouples at fixed positions read a temperature that does not represent the whole face,
- the change developed gradually, so later runs were made on a less uniform plate than earlier ones, and the reported powers are conservative values for this plate.

The likely contributors are warping of the thin low-conductivity stainless-steel plate under thermal cycling, changes in grease and contact, and ageing of the surface coating. These could not be separated with the measurements taken.

Planned fixes: re-surface or replace the plate, add a copper or aluminium spreader between heater and plate, insulate the edges, and take an infrared image before and after every series of runs.

## Conclusions

- A repeatable thermoelectric waste-heat-recovery platform was built and characterized, with in-house T-type thermocouples calibrated to ±1 °C.
- The TEG1-199-1.4-0.5 modules gave 1.30 W at 100 °C and 1.55 W at 150 °C, and about 7% more than the TEC1-12706 at 100 °C.
- Stronger cold-side cooling raised the temperature difference from 25.0 °C to 45.3 °C and the power from 0.62 W to 1.21 W, with the synthetic jet the most effective.
- Once the power consumed by the fan and the jet is deducted, passive fins give the best net power in the present setup.
- Hot-plate non-uniformity that developed during testing is the main limit on the measured output.

## Future work

- Repeat the cooling comparison at one fixed hot-side temperature on both module types.
- Measure the actuator input power directly and use ducted flow so that the cooling air is better utilised.
- Restore hot-plate uniformity with a high-conductivity spreader and measure the hot-side temperature of every module.
- Study grease type, clamping pressure, and fin length and pitch.
- Replace the static load with an MPPT converter charging a battery or supercapacitor, and extend the jet to multi-orifice designs for exhaust pipes and industrial ducts.

## References

1. Li, G. et al., *Energies* 12(19), 3797 (2019).
2. Kunt, M. A. and Gunes, H., *Proc. IMechE Part D* (2019).
3. Ling et al., *J. Phys.: Conf. Ser.* 2782, 012065 (2024).
4. Li et al., *Heat and Mass Transfer* (2025).
5. Kumar, R. et al., *Int. J. Heat Mass Transf.* 231, 125897 (2024).
6. Kumar, R. et al., *Int. Commun. Heat Mass Transf.* 172, 110160 (2026).
7. Yadav, S. et al., *Energies* 14, 601 (2021).

The full list with all citations is in the project report.

## Acknowledgements

Thanks to Prof. Harekrishna Yadav for guidance, and to the Discipline of Mechanical Engineering, IIT Indore, for laboratory facilities.

## Licence

Code: MIT. Report and figures: CC BY 4.0.
