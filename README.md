# randomForest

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
