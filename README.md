# Kathmandu Valley Lapse Rates and Shallow Inversion Threshold (1990–2025)

Seasonal temperature lapse rates and a sensor-safe threshold for shallow thermal inversions in the Kathmandu Valley, from 36 years of daily DHM Tmin/Tmax data at Khumaltar (1,334 m), Kathmandu Airport (1,337 m) and Nagarkot (2,147 m).

## Main results

- Daytime (Tmax) lapse rates stay steep all year: +7.01 to +7.62 °C/km.
- Nocturnal (Tmin) winter lapse rates invert (seasonal mean −0.15 °C/km).
- Sensor-safe inversion threshold: Γ(Tmin) < −0.87 °C/km (±0.5 °C over Δz = 811.5 m).
- Regime-decoupling antimode: +3.39 °C/km.
- Confirmed inversions on 37.8% of winter (DJF) nights, declining about −8.4% per decade (1991–2025).

## Contents

| Path | Description |
|---|---|
| `Kathmandu_Lapse_Rate_Inversion.ipynb` | Full documented workflow (runs top to bottom) |
| `data/` | DHM daily Tmin and Tmax CSV files |
| `outputs/Kathmandu_Daily_Inversion_Flagged.csv` | Daily labelled dataset with inversion flags |
| `outputs/*LapseRates.csv` | Monthly and seasonal lapse rates |
| `outputs/Fig*.tif` | Figures, 600 DPI |

## Run

```bash
pip install numpy pandas scipy scikit-learn matplotlib jupyter
jupyter notebook Kathmandu_Lapse_Rate_Inversion.ipynb
```

On Google Colab, clone the repository and run the notebook from the repository root so that `data/` is found.

## Reference

Kattel, D. B., Yao, T., Yang, K., Tian, L., Yang, G., & Joswiak, D. (2013). Temperature lapse rate in complex mountain terrain on the southern slope of the central Himalayas. *Theoretical and Applied Climatology*, 113, 671–682. https://doi.org/10.1007/s00704-012-0816-6

Data source: Department of Hydrology and Meteorology (DHM), Government of Nepal. Check DHM data-sharing terms before redistributing the raw files publicly.
