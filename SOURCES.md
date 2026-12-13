# Data sources and reuse

Each time series keeps its source terms. The [series inventory](series.csv) records direct source URLs, checksums and the exact sample sizes. [The download table](README.md#download-the-14-external-series) covers the 14 series that must be obtained separately.

## Study outputs

Alberto Manastarla, Michel Braulio de Oliveira and Leandro A. Silva produced the [experimental error data](test_mse.csv) for *Committee-anchored online aggregation of forecast combiners*. The error data are available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). They cover the 23 methods in the main comparison.

The authors generated the six trajectories below. Each file contains 5,000 values in time order. The [MIT notice](LICENSE-MIT.txt) applies to these six files.

| File | System and settings |
| --- | --- |
| [Mackey–Glass](series/mackey_glass.csv) | Mackey–Glass delay equation with a delay of 17. Euler step 0.1, sampled once per time unit after burn-in. |
| [Rössler](series/rossler.csv) | Rössler system, x coordinate. Parameters a = b = 0.2 and c = 5.7, with a sampling interval of 0.5. |
| [Lorenz](series/lorenz.csv) | Lorenz-63 system, x coordinate. Parameters σ = 10, ρ = 28 and β = 8/3, with a sampling interval of 0.05. |
| [Chua](series/chua.csv) | Chua circuit, x coordinate. Parameters α = 15.6, β = 28, m₀ = −1.143 and m₁ = −0.714, with a sampling interval of 0.25. |
| [Thomas](series/thomas.csv) | Thomas cyclically symmetric attractor, x coordinate. Parameter b = 0.208186, with a sampling interval of 1. |
| [Ikeda](series/ikeda.csv) | Ikeda map, x coordinate. Parameter u = 0.9. |

## Series included from other sources

### Monash Time Series Forecasting Archive

Rakshitha Godahewa, Christoph Bergmeir, Geoff Webb, Rob Hyndman and Pablo Montero-Manso published these records in the [Monash Time Series Forecasting Archive](https://forecastingdata.org/). The Wind Farms record also credits Mahdi Abolghasemi. The linked records give full attribution. These data carry the [CC BY 4.0 license](https://creativecommons.org/licenses/by/4.0/). The authors of the AnCoRA study selected or aggregated observations as described below.

| File | Source record | Preparation |
| --- | --- | --- |
| [NN5-T97](series/nn5_t97.csv) | [NN5 daily](https://doi.org/10.5281/zenodo.4656117) | Select ATM withdrawal series T97 from the version without missing values. |
| [NN5-T68](series/nn5_t68.csv) | [NN5 daily](https://doi.org/10.5281/zenodo.4656117) | Select ATM withdrawal series T68 from the version without missing values. |
| [Wind Farms](series/windfarms.csv) | [Wind farms](https://doi.org/10.5281/zenodo.4654858) | Sum minute-level MW across farms, then compute hourly means. Use 21 May 2020 at 13:00 through 31 July 2020 at 23:00. Two additional farms, T338 and T339, enter on 27 July with zero output. |
| [Aus Demand](series/aus_demand.csv) | [Australian electricity demand](https://doi.org/10.5281/zenodo.4659727) | Align the five state series at their ends, sum across states, sum half-hourly values by hour and take the last 5,000 hours. |
| [Solar-10](series/solar10.csv) | [Solar power, 10 minutes](https://doi.org/10.5281/zenodo.4656144) | Sum simulated NREL power across 137 Alabama plants. Average the 10-minute totals by hour and keep the last 5,000 hours. |
| [Pedestrian T2](series/ped_t2.csv) | [Pedestrian counts](https://doi.org/10.5281/zenodo.4656626) | Select Melbourne sensor T2 and take 5,000 hourly counts ending on 31 December 2019. |
| [KDD O3](series/kdd_o3.csv) | [KDD Cup 2018](https://doi.org/10.5281/zenodo.4656756) | Select ozone at the Pinggu station in Beijing from the version without missing values. Keep the last 5,000 hours. |
| [Oikolab](series/oikolab.csv) | [Oikolab weather](https://doi.org/10.5281/zenodo.5184708) | Use the last 5,000 hourly relative humidity values for Melbourne. |
| [US Births](series/us_births.csv) | [US births](https://doi.org/10.5281/zenodo.4656049) | Use the last 5,000 daily counts. |
| [Saugeen](series/saugeen.csv) | [Saugeen River flow](https://doi.org/10.5281/zenodo.4656058) | Use the last 5,000 daily mean flows at Walkerton, Ontario. |

### Other providers

- **[UCI Electricity](series/uci.csv).** Artur Trindade, [ElectricityLoadDiagrams20112014](https://doi.org/10.24432/C58C86), UCI Machine Learning Repository. The study summed the 370 client loads at each 15-minute interval, added the values within each hour and kept the last 5,000 hours. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **[ETTh1](series/ETTh1.csv).** Haoyi Zhou and coauthors, [Electricity Transformer Dataset](https://github.com/zhouhaoyi/ETDataset) and [Informer](https://arxiv.org/abs/2012.07436), AAAI 2021. This is the complete original file, byte for byte, under the [provider's CC BY-ND 4.0 license](https://github.com/zhouhaoyi/ETDataset/blob/1d16c8f4f943005d613b5bc962e9eeb06058cf07/LICENSE). The study used the final 3,200 hourly oil temperature readings from column OT.
- **[Santa Fe B](series/santafe_b.csv).** This file contains information from [Santa Fe Time Series Competition Data Set B, version 1.0.0](https://physionet.org/content/santa-fe/1.0.0/), made available by PhysioNet under the [Open Data Commons Attribution License v1.0](https://opendatacommons.org/licenses/by/1-0/). Rigney, Goldberger, Ocasio, Ichimaru, Moody and Mark (1993) describe the original data. The study used measurements 12,750 through 13,749, counting from one, of chest volume in the second column of b1.txt. Please follow the dataset page's citation guidance for both the data and PhysioNet.
- **[Niño 3.4](series/nino34.csv).** The [NOAA Physical Sciences Laboratory](https://psl.noaa.gov/data/correlation/nina34.anom.data) provides the monthly ERSST V6 temperature anomaly with a 1981–2010 baseline. This file preserves the 945 values in the study's September 2026 snapshot, starting in January 1948. The provider may revise the live series. See [NOAA's public domain notice](https://psl.noaa.gov/disclaimer/).

## External downloads

The [README](README.md#download-the-14-external-series) links to each input and gives the steps needed to match the study. These providers retain their respective terms. The original files are external to this repository.

| Provider | Series |
| --- | --- |
| [DReF collection, de Oliveira et al. (2021)](https://github.com/EraylsonGaldino/Dref/tree/51a232f1ceed4568f6276bacd8328ed522e46588) | Gas, Pigs, Sunspot and Lake Erie from the Time Series Data Library, plus Electricity, Traffic and Nordic |
| [Eraylson G. Silva's time series collection](https://github.com/EraylsonGaldino/dataset_time_series/tree/3c5dda39a5da3ad884b91230abc49acb82e4296a) | Vehicle, Laser, Hénon, Goldman Sachs and Microsoft |
| [U.S. Bureau of Economic Analysis via ALFRED](https://alfred.stlouisfed.org/series?seid=TOTALNSA) | TotalNSA, monthly US vehicle sales, without seasonal adjustment. See [FRED terms](https://fred.stlouisfed.org/legal/). |
| [Lai et al. (2018), multivariate time series](https://github.com/laiguokun/multivariate-time-series-data/tree/7f402f185cc2435b5e66aed13a3b560ed142e023) | PEMS-77, hourly road occupancy |
