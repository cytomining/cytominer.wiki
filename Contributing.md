# Extending cytominer

`cytominer` defines several high-level functions for manipulating profiling data: `aggregate`, `normalize`, `transform`, and `variable_select`. 

## Parameters
|variable |description |
|---|---|
|`population` |tbl with grouping (metadata) and observation variables.|
|`variables` |character vector specifying observation variables.|
|`operation` |character string specifying a specific method to use.|
|`sample`* |tbl containing sample that is used by some `operation` methods.|
|`strata`* |character vector specifying grouping variables.|
|`...` |optional arguments passed to the `operation` |

\* these parameters may not be required by the function and are omitted.

## Aggregate
Aggregate data based on given grouping.

```R
aggregate <- function(population, variables, strata, 
                      operation = "mean",
                      univariate = TRUE, ...) { ... }
```

`univariate` is a boolean specifying whether the aggregation function is univariate or multivariate.

## Normalize
Normalize observation variables based on the specified normalization method.

```R
normalize <- function(population, variables, strata, sample,
                      operation = "standardize", ...) { ... }
```

## Transform
Transform observation variables based on the specified transformation method.

```R
transform <- function(population, variables,
                      operation = "generalized_log", ...) { ... }
```

## Variable select
Select observation variables based on the specified variable selection method.

```R
variable_select <- function(population, variables,
                            sample = NULL,
                            operation = "variance_threshold", ...) { ... }
```