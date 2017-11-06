# Extending cytominer

`cytominer` defines several high-level functions for manipulating profiling data: `aggregate`, `normalize`, `transform`, and `variable_select`. Each function accepts a consistent set of parameters: `population`, `variables`, and `operation`. The `operation` parameter allows the user to specify an exact operation to apply to their data. For example, `"standardize"` is an `operation` that can be applied by the `normalize` function. You can read more about these parameters, and the functions and view their signatures in the sections below.

When extending `cytominer`, it is important to consider which of the four functions the new operation belongs to. You should define the new operation in a new file (`R/new_operation.R`), and extend its corresponding high-level function to support the operation. Generally, extending a high-level function to support a new operation is straightforward; look for an `if` block which cases on the `operation` string and add a case for the new operation. Be sure to document the new operation and also list it as an option in the corresponding high-level function's `operation` documentation.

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