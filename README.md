# randomForest

[한국어](README.ko.md)

## Performance work in this fork

Based on the CRAN Git mirror of randomForest 4.7-1.2. Set `OMP_NUM_THREADS=8` before starting R with an OpenMP-enabled build. The parallel path handles regression prediction with numeric predictors and proximity calculation disabled.

**Benchmark.** 30,000 rows, 20 features and 200 trees. Warm elapsed time was measured three times on a
Ryzen 5 5600 host. Median time went from 0.4237 s to 0.07641 s
with 8 worker(s) in the measured configuration.

```sh
git clone --branch regression-predict-openmp https://github.com/ACORN0415/randomForest.git
cd randomForest
R CMD INSTALL .
```

<!-- fork-validation: start -->
## Original vs. modified validation

Same inputs in separate R processes on a Ryzen 5 5600 with R 4.1.2. Synthetic inputs use seed 20261203. Timings are medians of three elapsed calls after one warm-up, in milliseconds. CPU worker counts are shown in the column headings. Extremely short timings are sensitive to call overhead.

Times cover regression prediction with a previously trained forest. The 8-row case uses the serial fallback.

| Input | Original 1 | Modified 1 | Modified 8 | Result |
| --- | ---: | ---: | ---: | --- |
| mtcars, 24 train / 8 predict, 100 trees | 0.237 | 0.210 | 0.211 | Identical |
| Regression, 3000 predict x 16, 150 trees | 35.21 | 34.25 | 6.905 | Identical |
| Regression, 35000 predict x 16, 150 trees | 347.05 | 342.91 | 61.20 | Identical |

Results matched in all 3 cases. Equality checks cover return values, attributes and warning messages. Numeric comparisons allow a relative tolerance of 1e-12 when values are not identical.
<!-- fork-validation: end -->

## Expanded optimization

Classification now shards numeric prediction rows across workers and preserves the original serial tie-breaking RNG order. The 18,000-row response prediction went from 141.8 ms to 25.6 ms.

[Project benchmarks](https://github.com/ACORN0415/r-package-performance#expanded-validation)
