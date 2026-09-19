# Thermoelectric Waste Heat Recovery

Experimental development and thermal characterization of a **four-module thermoelectric generator (TEG) system** for waste-heat-to-power conversion, with a focus on cold-side thermal management and electrical power extraction.

## Objectives

* Develop a laboratory-scale TEG experimental setup for low-grade waste heat recovery.
* Study the effect of different cold-side cooling conditions on TEG temperature difference and electrical output.
* Characterize temperature and voltage response using fabricated T-type thermocouples and a Hioki data logger.
* Investigate thermal interface effects, load matching, and maximum power point (MPP).
* Explore advanced cooling methods such as synthetic jets and multi-orifice configurations.

## Experimental Setup

The setup consists of:

* **4 × TEG1-199-1.4-0.5** thermoelectric modules
* Hot-plate-based controlled heat source
* Thermal interface grease
* Mechanical arrangement for module contact and pressure
* Fabricated **T-type thermocouples**
* Hioki data logger for temperature measurements
* Electrical measurement arrangement for TEG voltage/output
* Heat sink and low-power fan for cold-side cooling

## Work Completed

### 1. TEG Setup Development

A four-module TEG arrangement was designed and assembled on a laboratory hot plate. The setup allows controlled comparison of different cooling conditions.

### 2. Thermocouple Fabrication & Calibration

T-type thermocouples were fabricated and checked using two reference conditions:

* Cold-water condition
* Boiling-water condition

The measured temperatures were compared with the expected reference values to check response and offset.

### 3. Cooling Experiments

Initial experiments were conducted under:

* **Natural Convection (NC)**
* **Natural Convection + Fins**
* **Fins + Low-Power Fan**

Temperature and voltage data were recorded for up to **15 minutes** for each test using the Hioki data logger.

## Performance Parameters

The main parameters being investigated are:

* Hot-side temperature, `TH`
* Cold-side temperature, `TC`
* Temperature difference, `ΔT = TH − TC`
* Open-circuit voltage, `Voc`
* Load voltage and current
* Electrical power, `P = V × I`
* Maximum power, `Pmax`
* Load resistance / MPP condition
* Thermal contact resistance
* Cooling performance

## Power Characterization

The planned electrical characterization follows a load-resistance sweep:

```text
TEG → Variable Load → Measure V & I → Calculate P = V × I → Find Pmax
```

A Thevenin-based estimate can also be used as an approximate check:

```text
Pmax ≈ Voc² / (4Rint)
```

where `Rint` is the effective internal resistance of the TEG system.

## Research Direction

The ongoing work focuses on improving the useful power output through:

* Thermal interface optimization
* Controlled contact pressure
* Cooling-condition comparison
* Series/parallel TEG configurations
* Maximum power point characterization
* Synthetic-jet cooling
* Multi-orifice/satellite-orifice synthetic jets

For active cooling methods, the final comparison will consider **net useful power**:

```text
Pnet = PTEG − Pcooling
```

## Planned Work

* Improve and standardize thermocouple attachment.
* Repeat baseline cooling experiments for consistency.
* Perform MPP/load-resistance characterization.
* Generate V–I and P–R curves.
* Compare series and parallel TEG configurations.
* Study thermal interface materials under controlled conditions.
* Investigate synthetic-jet and multi-orifice cooling.
* Compare cooling methods based on `ΔT`, `Pmax`, thermal stability, and auxiliary cooling power.

## Overall Aim

To develop a **repeatable laboratory-scale platform for low-grade waste heat recovery using thermoelectric generators** and investigate thermal-management conditions that maximize useful electrical power.

## References

1. Li et al. (2019), *Experimental and Numerical Study on the Effect of Interfacial Heat Transfer on Performance of Thermoelectric Generators*, Energies, 12, 3797.
2. Kunt & Gunes (2019), *Comparing the recovery performance of different thermoelectric generator modules in an exhaust system of a diesel engine both experimentally and theoretically*.
3. Ling et al. (2024), *An energy management strategy for thermoelectric power generation system*.
4. Li et al. (2025), *Design of intelligent power generation system for low temperature waste heat in aluminum electrolytic cells*.
5. Kumar et al. (2024), *Insights into the flow and heat transfer aspects of single and multi-orifice synthetic jets*.
6. Kumar et al. (2026), *Optimization of multi-orifice synthetic jet configuration using flow and heat transfer characteristics coupled with machine learning*.

**Status:** Ongoing — Experimental setup developed and initial thermal-management experiments completed.
