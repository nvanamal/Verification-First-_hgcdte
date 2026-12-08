# Frozen M201-centered local-search design

Frozen on 2026-12-07 before the local-search COMSOL evaluations.

The budget is 12 fresh full-wave geometry evaluations, including a fresh M201 baseline and 11 fixed local perturbations. Each geometry contributes 20 wavelengths, for 240 geometry–wavelength combinations. The original guided and random arms each used 12 fresh geometry evaluations. The upstream 300-geometry reference campaign represents a separate computational cost.

The design is a fixed, nonadaptive neighborhood around M201. I chose the eight axial perturbations before scoring any new geometries. Steps in a, h, pₓ and pᵧ are 0.0100, 0.0150, 0.0100 and 0.0050 µm. The pᵧ step keeps the negative perturbation above the 0.4000 µm lower bound. Three additional points sample joint footprint–height changes in both directions and a joint pitch increase. These steps define the neighborhood used in this control.

| ID | Perturbation | a (µm) | h (µm) | pₓ (µm) | pᵧ (µm) | Minimum per-side clearance (µm) |
|---|---|---:|---:|---:|---:|---:|
| LS00 | M201 fresh baseline | 0.2123 | 0.3203 | 0.4600 | 0.4063 | 0.09700 |
| LS01 | a minus | 0.2023 | 0.3203 | 0.4600 | 0.4063 | 0.10200 |
| LS02 | a plus | 0.2223 | 0.3203 | 0.4600 | 0.4063 | 0.09200 |
| LS03 | h minus | 0.2123 | 0.3053 | 0.4600 | 0.4063 | 0.09700 |
| LS04 | h plus | 0.2123 | 0.3353 | 0.4600 | 0.4063 | 0.09700 |
| LS05 | px minus | 0.2123 | 0.3203 | 0.4500 | 0.4063 | 0.09700 |
| LS06 | px plus | 0.2123 | 0.3203 | 0.4700 | 0.4063 | 0.09700 |
| LS07 | py minus | 0.2123 | 0.3203 | 0.4600 | 0.4013 | 0.09450 |
| LS08 | py plus | 0.2123 | 0.3203 | 0.4600 | 0.4113 | 0.09950 |
| LS09 | a and h minus | 0.2023 | 0.3053 | 0.4600 | 0.4063 | 0.10200 |
| LS10 | a and h plus | 0.2223 | 0.3353 | 0.4600 | 0.4063 | 0.09200 |
| LS11 | px and py plus | 0.2123 | 0.3203 | 0.4700 | 0.4113 | 0.09950 |

All points satisfy manuscript Table 2 bounds of 0.12–0.30 µm for a, 0.08–0.35 µm for h, and 0.40–0.75 µm for each pitch. The centered square footprint has width and depth equal to a. Per-side clearances are (pₓ − a)/2 and (pᵧ − a)/2. The minimum over this design is 0.09200 µm, above the 0.05 µm requirement. The 11 perturbations are unique and have no exact geometry match in Main300 or the frozen 24 candidates at the archived 0.0001 µm coordinate precision.

## Evaluation and comparison

Evaluate the 12 listed geometry rows using the archived ITO dispersion and the original production verification settings, including the common production-mesh recipe, centered geometry, absorber stack, polarization, ports, and 1 W incident power. Use the original 20 uniformly spaced wavelengths from 2.5 through 5.0 µm. Associate each result with its listed ID. Use the table as paired parameter combinations to evaluate exactly 12 geometries.

For each design, calculate J in watts as the arithmetic mean HgCdTe absorbed power minus the arithmetic mean ITO dissipation, with equal weights and the original unit ITO penalty. Retain the material powers and port-balance exports for all wavelengths and calculate means before rounding. Keep the design list fixed. If a run fails, record the failure and retry the same geometry without substituting a candidate.

Report the best verified J among the 12, its difference from the fresh M201 baseline, and its difference from the archived BO06 production-mesh result of 0.6110771885254435 W. Use production settings for that comparison. The refined BO06 result serves as a separate numerical sensitivity benchmark. A BO06 rerun under matched settings, if needed, is a separately logged verification outside the 12-candidate local-search budget. This control measures performance within the specified M201 neighborhood.

The campaign and R1.5 field and loss maps are pending.
