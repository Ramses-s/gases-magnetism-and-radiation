# Gases, Magnetism and Thermal Radiation

**English** · [Español](README.es.md) · [Open the notebook](thermal_models.ipynb)

At what temperature does a magnet reach its highest heat capacity? In the spin-1 model, doubling the field from 1 to 2 shifts the peak from 0.52 to 1.06 in reduced units. Its height barely changes because the curve depends on the ratio of field to temperature.

For this assignment I also calculated the entropy of a classical relativistic gas and the thermal radiation spectrum in two dimensions. All six plots show theoretical predictions.

## How temperature shifts the spectrum

![Two-dimensional thermal spectrum at four temperatures](spectrum.png)

As the system heats up, the peak grows and moves toward shorter wavelengths. I located each peak by finding the largest sampled value between 0.2 and 5 μm.

| Temperature (K) | Peak wavelength (μm) |
|---:|---:|
| 1500 | 2.446 |
| 2500 | 1.469 |
| 3500 | 1.049 |
| 5000 | 0.732 |

## Gas entropy

At a density of 10²⁵ particles per cubic meter and using the electron mass, entropy per particle in units of the Boltzmann constant rises from 7.99 to 38.37 between 10⁴ and 10¹¹ K. I used mpmath to evaluate the Bessel functions and NumPy to build the temperature grid.

## Run locally

```bash
python -m pip install -r requirements.txt
jupyter notebook thermal_models.ipynb
```
