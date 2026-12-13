# AnCoRA time series and forecast errors

Data for *Committee-anchored online aggregation of forecast combiners* by Alberto Manastarla, Michel Braulio de Oliveira and Leandro A. Silva.

The study compares 23 forecasting methods on 34 time series. This repository includes **20 series files**, links and preparation instructions for the **14 external series**, and **2,346 test errors** covering all methods, series and seeds. You can check the reported rankings and error reductions from the error file alone.

**Licensing.** The [MIT license](LICENSE-MIT.txt) applies only to the [six trajectories generated for this study](SOURCES.md#study-outputs). The test errors in [test_mse.csv](test_mse.csv) are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Each third-party dataset retains its own terms, as detailed in [SOURCES.md](SOURCES.md).

| File | Contents |
| --- | --- |
| [series/](series/) | 14 series from external providers and six trajectories generated for this study |
| [series.csv](series.csv) | 34 series with sample sizes, chronological splits, window lengths, source URLs and SHA-256 hashes |
| [test_mse.csv](test_mse.csv) | One test mean squared error per series, method and seed |
| [SOURCES.md](SOURCES.md) | Origins, transformations, attribution and reuse terms for the data |
| [SHA256SUMS](SHA256SUMS) | Integrity checks for the files distributed here |

[Download all files in this repository](https://github.com/manastarla/ancora_data/archive/refs/heads/main.zip) · [Jump to the 20 included files](#use-the-20-files-in-this-repository)

## Download the 14 external series

The following links point to the source files used for the experiments. We provide links because redistribution terms vary. Download each file without changing its encoding or line endings. If your browser displays the values directly, save the raw file. The third column gives the number of observations after preparation.

| Series | Download from source | Observations | Preparation |
| --- | --- | ---: | --- |
| Gas | [gas.txt](https://raw.githubusercontent.com/EraylsonGaldino/Dref/51a232f1ceed4568f6276bacd8328ed522e46588/gas.txt) | 191 | Discard the first observation. Keep the remaining monthly values. |
| Pigs | [pigs.txt](https://raw.githubusercontent.com/EraylsonGaldino/Dref/51a232f1ceed4568f6276bacd8328ed522e46588/pigs.txt) | 187 | Discard the first observation. Keep the remaining monthly values. |
| Sunspot | [sunspotall.txt](https://raw.githubusercontent.com/EraylsonGaldino/Dref/51a232f1ceed4568f6276bacd8328ed522e46588/sunspotall.txt) | 287 | Discard the first observation. Keep the remaining annual values. |
| Vehicle | [vehicle.txt](https://raw.githubusercontent.com/EraylsonGaldino/dataset_time_series/3c5dda39a5da3ad884b91230abc49acb82e4296a/vehicle.txt) | 252 | Read every value in file order. The file has no header. |
| Electricity | [eletric.txt](https://raw.githubusercontent.com/EraylsonGaldino/Dref/51a232f1ceed4568f6276bacd8328ed522e46588/eletric.txt) | 485 | Discard the first observation. Keep the remaining monthly values. |
| Lake Erie | [lakeerie.txt](https://raw.githubusercontent.com/EraylsonGaldino/Dref/51a232f1ceed4568f6276bacd8328ed522e46588/lakeerie.txt) | 599 | Discard the first observation. Keep the remaining monthly values. |
| TotalNSA | [alfredgraph.csv](https://alfred.stlouisfed.org/graph/alfredgraph.csv?id=TOTALNSA&vintage_date=2026-09-26) | 608 | Use the second column of the 26 September 2026 vintage, January 1976 through August 2026. |
| Traffic | [B1H.txt](https://raw.githubusercontent.com/EraylsonGaldino/Dref/51a232f1ceed4568f6276bacd8328ed522e46588/B1H.txt) | 1,656 | Discard the first observation. Keep the remaining hourly values. |
| Nordic | [nordic.txt](https://raw.githubusercontent.com/EraylsonGaldino/Dref/51a232f1ceed4568f6276bacd8328ed522e46588/nordic.txt) | 3,121 | Skip blank lines and keep every numeric value, including the first. |
| PEMS-77 | [traffic.txt.gz](https://raw.githubusercontent.com/laiguokun/multivariate-time-series-data/7f402f185cc2435b5e66aed13a3b560ed142e023/traffic/traffic.txt.gz) | 5,000 | Decompress the gzip file. Read the comma-separated rows without a header. Take the last 5,000 values from column 78 (zero-based index 77). |
| Laser | [laser.txt](https://raw.githubusercontent.com/EraylsonGaldino/dataset_time_series/3c5dda39a5da3ad884b91230abc49acb82e4296a/laser.txt) | 1,000 | Read every value in file order. The file has no header. |
| Hénon | [henon.txt](https://raw.githubusercontent.com/EraylsonGaldino/dataset_time_series/3c5dda39a5da3ad884b91230abc49acb82e4296a/henon.txt) | 5,000 | Take the final 5,000 of the 10,000 observations. |
| Goldman Sachs | [goldman.txt](https://raw.githubusercontent.com/EraylsonGaldino/dataset_time_series/3c5dda39a5da3ad884b91230abc49acb82e4296a/goldman.txt) | 754 | Read every adjusted closing price in file order. The file has no header. |
| Microsoft | [msft.txt](https://raw.githubusercontent.com/EraylsonGaldino/dataset_time_series/3c5dda39a5da3ad884b91230abc49acb82e4296a/msft.txt) | 754 | Read every adjusted closing price in file order. The file has no header. |

For Gas, Pigs, Sunspot, Electricity, Lake Erie and Traffic, the original import treated the first observation as a column header. Dropping that value reproduces the samples used in the paper. For TotalNSA, the vintage matters because later releases may revise earlier observations.

## Use the 20 files in this repository

Select a series below to open its CSV file. On GitHub, use **Download raw file** to save it. Nineteen files contain a single column named `value`, ordered from earliest to latest. **ETTh1** retains the original multivariate file. Take the final 3,200 values of its `OT` column for the experiment.

| Series | Frequency | Observations used | Data |
| --- | --- | ---: | --- |
| [NN5-T97](series/nn5_t97.csv) | daily | 791 | Prepared series |
| [NN5-T68](series/nn5_t68.csv) | daily | 791 | Prepared series |
| [Wind Farms](series/windfarms.csv) | hourly | 1,715 | Prepared series |
| [ETTh1](series/ETTh1.csv) | hourly | 3,200 | Unchanged source file |
| [Aus Demand](series/aus_demand.csv) | hourly | 5,000 | Prepared series |
| [Solar-10](series/solar10.csv) | hourly | 5,000 | Prepared series |
| [UCI Electricity](series/uci.csv) | hourly | 5,000 | Prepared series |
| [Pedestrian T2](series/ped_t2.csv) | hourly | 5,000 | Prepared series |
| [KDD O3](series/kdd_o3.csv) | hourly | 5,000 | Prepared series |
| [Oikolab](series/oikolab.csv) | hourly | 5,000 | Prepared series |
| [US Births](series/us_births.csv) | daily | 5,000 | Prepared series |
| [Saugeen](series/saugeen.csv) | daily | 5,000 | Prepared series |
| [Santa Fe B](series/santafe_b.csv) | sampled | 1,000 | Prepared series |
| [Niño 3.4](series/nino34.csv) | monthly | 945 | Prepared series |
| [Mackey–Glass](series/mackey_glass.csv) | synthetic | 5,000 | Generated trajectory |
| [Rössler](series/rossler.csv) | synthetic | 5,000 | Generated trajectory |
| [Lorenz](series/lorenz.csv) | synthetic | 5,000 | Generated trajectory |
| [Chua](series/chua.csv) | synthetic | 5,000 | Generated trajectory |
| [Thomas](series/thomas.csv) | synthetic | 5,000 | Generated trajectory |
| [Ikeda](series/ikeda.csv) | synthetic | 5,000 | Generated trajectory |

Use the supplied trajectories for the six simulated systems. Numerical integration can yield different values across platforms.

## Read the experiment data

Join the two tables on `series_id`. In [series.csv](series.csv), each row gives the sample size `n` and the consecutive block sizes `train`, `val1`, `val2` and `test`. These correspond to pool training, fitting, selection and evaluation. The four counts sum to `n`. The `window` column gives the reference window length in observations. An empty `file` field means the source appears in the external download table.

In [test_mse.csv](test_mse.csv), `method` identifies the forecaster and `seed` is 7, 42 or 2026. The `test_mse` column gives the mean squared error of one-step-ahead forecasts on the test block after min–max normalization of the series to [0, 1]. Lower values indicate smaller errors.

### Check the main results

1. **Mean rank.** Average the three test errors for each method within each series. Rank the 23 methods from lowest to highest average error and average each method's ranks across 34 series. AnCoRA ranks first on 28 series and has mean rank 1.35. DReF follows at 8.71.
2. **Reduction against each competitor.** For each series, use the seed averages from step 1 to compute `100 × (1 − MSE_AnCoRA / MSE_competitor)`. Take the median over 34 series separately for each of the 22 competitors. The medians range from 19.6% against ETS+MLP to 85.6% against RNN.
3. **Best model in hindsight.** For each series and seed, find the lowest test error among the 22 individual models. Use that error as the denominator in the same reduction formula for that run. Average the three reductions within each series. The 34 series averages have median 4.33% and mean 10.03%.

This repository provides the data for the main comparison. The forecasting implementation is maintained separately.

## Verify the files

From the repository root, use `shasum -a 256 -c SHA256SUMS` on macOS or `sha256sum -c SHA256SUMS` on Linux. For external data, compare the original downloaded bytes with `source_sha256` in [series.csv](series.csv) before extracting or transforming the file. The `series_sha256` field records the hash of the prepared one-column CSV with a `value` header, one double-precision number per line and LF line endings. Floating-point parsing and formatting can affect this hash. The ETTh1 file itself matches the source hash.

## Attribution

Please cite the study and the relevant data providers when using these files. [SOURCES.md](SOURCES.md) identifies the source and applicable terms for each series.
