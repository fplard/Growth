# Summary statistics

Makes a summary table with main statistics for each parameter from
output chains of a Bayesian model

## Usage

``` r
sum_nim(rb2, nch)
```

## Arguments

- rb2:

  `array` of dimension 3 or 2 including estimates of output chains of a
  bayesian model. If of dimension 3, the rows should be the iterations,
  the columns the different chains and the 3rd dimension the parameters.
  If of dimension 2, the rows should be the iterations and chains, and
  the columns the parameters.

- nch:

  `numeric` number of chains

## Value

A summary matrix with columns giving mean, sd, credible interval at 2.5%
and 97.5%, and Rubin Gelman Rhat statistic. The different parameters are
on lines.

## Examples

``` r
rb = array(rnorm(15*3*4), dim = c(15,3,4))
sum_nim(rb, nch = 3)
#>          mean        sd    QI 2.5  QI 97.5      Rhat
#> 1 -0.14866513 0.9245232 -1.671680 1.470730 1.4627982
#> 2 -0.07662898 1.0290299 -1.733992 2.165719 0.9690303
#> 3  0.04089884 0.9839353 -1.461201 1.847943 1.1031611
#> 4  0.05423762 1.0537228 -1.107422 2.026117 1.6122963
```
