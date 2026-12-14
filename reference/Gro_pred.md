# Predictions and plots

Give predicted values of the model and plots to check the convergence of
the model

## Usage

``` r
Gro_pred(data, out, Cred_int = c(0.025, 0.975), title = "")
```

## Arguments

- data:

  `data.frame` including at least the numeric columns *Age*,
  *MeasurementValue* and *AnimalAnonID*

- out:

  result output from Gro_run()

- Cred_int:

  `numeric` lower and upper bound of the credible interval to plot and
  to predict

- title:

  `character` Title of the plot

## Value

a list including

- `summary`shomwing mean, standard deviation, credible interval at 95%
  and the Gelman-Rubin statistics Rhat of each parameter.

- `predictions` giving the mean estimates and credible interval at 95%
  of each age

- `GOF`: 4 tests of googness of fit: "normal": test if residuals are
  normally distributes ; "X"; test if there is a trend between residual
  and Age, "var": Test if there is the trend in the variance of the
  residuals over Age ,"conv": check if all Rhat \< 1.1

- `plot_pred` Plot of the predicted values, credible interval at 95% in
  grey and data points.

- `convergence`: Plots of the Bayesian chains

- `posterior`: Plots of the posterior distribution for each parameter

## Examples

``` r
Age <- sample(c(0:10), 100, replace = TRUE)
AnimalAnonID <- sample(c(0:20), 100, replace = TRUE)
MeasurementValue <- exp(0.2+15 * (1 - exp(-(0.1) * log(Age+1)))+ 
                          rnorm(100,0,0.01) + AnimalAnonID*0.1)-1 
dat = data.frame(Age = Age, MeasurementValue = MeasurementValue, 
                 AnimalAnonID = AnimalAnonID, MeasurementType = "Live Weight")

out = Gro_analysis(dat, 
                   all_mods = c("vonbertalanffy"),
                   run = list(nit = 1000, nburnin = 100, nthin = 1, nch = 3))
#>  * parallel has been set to FALSE, please wait more !
#> |-------------|-------------|-------------|-------------|
#> |-------------------------------------------------------|
#> |-------------|-------------|-------------|-------------|
#> |-------------------------------------------------------|
#> |-------------|-------------|-------------|-------------|
#> |-------------------------------------------------------|
#>   [Warning] There are 2 individual pWAIC values that are greater than 0.4. This may indicate that the WAIC estimate is unstable (Vehtari et al., 2017), at least in cases without grouping of data nodes or multivariate data nodes. To see the individual pWAIC values, use the `getWAICdetails` method of the compiled MCMC object, with argument `returnElements = TRUE`.

p <- Gro_pred(data = dat, 
              out = out$model, 
              title =out$wAIC_tab$model[1])
#> Registered S3 methods overwritten by 'ggpp':
#>   method                  from   
#>   heightDetails.titleGrob ggplot2
#>   widthDetails.titleGrob  ggplot2
p$summary
#>                   mean           sd      QI 2.5     QI 97.5     Rhat
#> mu_gamma    0.05418561   0.03098129  0.01723518   0.1468039 1.769545
#> mu_z0       8.25059179   6.25775297  0.38369571  23.1348558 1.019420
#> mu_zinf   238.50238011 101.36888267 98.77337973 507.4024420 3.123665
#> sigma_res  37.25696906   2.68616191 32.40300970  42.8959027 1.035385
p$predictions
#> # A tibble: 102 × 4
#>      Age  mean Conf_Int_low Conf_Int_up
#>    <dbl> <dbl>        <dbl>       <dbl>
#>  1   0    8.25        0.384        23.1
#>  2   0.1  9.26        1.42         23.9
#>  3   0.2 10.3         2.52         24.7
#>  4   0.3 11.3         3.56         25.6
#>  5   0.4 12.2         4.56         26.3
#>  6   0.5 13.2         5.62         27.0
#>  7   0.6 14.2         6.65         27.7
#>  8   0.7 15.2         7.66         28.5
#>  9   0.8 16.2         8.62         29.2
#> 10   0.9 17.1         9.53         30.0
#> # ℹ 92 more rows
p$GOF
#> $normal
#> [1] TRUE
#> 
#> $X
#> [1] TRUE
#> 
#> $Var
#> [1] TRUE
#> 
#> $conv
#> [1] FALSE
#> 
p$plot_pred

p$convergence

p$posterior
```
