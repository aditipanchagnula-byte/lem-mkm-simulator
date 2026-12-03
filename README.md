# LEM and MKM Simulator

An interactive, in-browser simulator of two models used in carbon-ion cancer therapy to predict how much more cell-killing damage heavy ions do than X-rays:

- **LEM** (Local Effect Model): builds a map of local dose inside a cell nucleus, looks up the X-ray damage at each spot, and averages it.
- **MKM** (Microdosimetric Kinetic Model): scores small domains inside the nucleus by their energy and raises the damage rate (alpha), with a saturation cap for overkill.

Built by Aditi Panchagnula as a learning project on how heavy ions damage cells (relevant to both radiation therapy and astronaut radiation risk).

## Run it

It is a single self-contained file with no install and no dependencies.

- **Locally:** download `index.html` and open it in a browser.
- **Live demo:** if GitHub Pages is enabled for this repo (Settings > Pages > branch `main`, folder `/ (root)`), it runs at `https://aditipanchagnula-byte.github.io/lem-mkm-simulator/`.

## How to use it

- **Beam energy slider:** sets the carbon ion's energy (about 300 down to 2 MeV/u). The readout shows MeV/u and LET. This changes the survival curves and RBE.
- **Dose slider:** 0.5 to 6 Gy in 0.1 Gy steps. Changes only the cell maps and the marker line on the chart, not the curves or RBE, because RBE is measured at a fixed 10% survival.
- **Walkthrough buttons:** five steps (X-ray baseline, one ion track, LEM, MKM, compare).
- **Open guide notes:** equations, parameters and limits.

## Example (carbon at 100 MeV/u, LET about 28 keV/um)

| Beam | Dose for 10% survival | RBE10 |
|---|---|---|
| X-rays | 5.15 Gy | 1.00 |
| MKM carbon | about 3.3 Gy | about 1.55 |
| LEM carbon | about 2.8 Gy | about 1.84 |

RBE10 = X-ray dose / ion dose at 10% cell survival.

## Limitations

This is a teaching model, not a clinical or predictive tool.

- Parameters (X-ray alpha = 0.19/Gy, beta = 0.05/Gy^2, MKM constants, LEM 30 Gy cap) are typical values recalled from the literature and were not verified against the original papers.
- The energy-to-LET table and track-range formula are approximations with no source.
- One ion type, a 2D nucleus slice, no nuclear fragments, no oxygen effect, no repair kinetics.
- At very high LET (about 180 keV/um and above) the LEM output is unreliable, most likely because of how the dense track core is handled. MKM rising, peaking near 180 keV/um and then falling (overkill) is the expected behaviour.
- Not compared against experimental cell-survival data.

## References

- Scholz M, Kraft G. Track structure and the calculation of biological effects of heavy charged particles. Advances in Space Research, 1996.
- Hawkins RB. A microdosimetric-kinetic model of cell death from exposure to ionizing radiation of any LET. International Journal of Radiation Biology, 1996.
- Inaniwa T, et al. Treatment planning for a scanned carbon beam with a modified microdosimetric kinetic model. Physics in Medicine and Biology, 2010.
