# Installation

## Requirements
* [R](https://cran.r-project.org/)
* [RStudio](https://www.rstudio.com/)
* [Git](https://git-scm.com/download/)

## Pip
1. Fork the [cytominer repository](https://github.com/cytomining/cytominer/)
1. Clone the project:
    ```
    git clone git@github.com:USERNAME/cytominer.git
    ```
1. In RStudio, create a new project in this directory
1. Install `devtools`:
    ```
    install.packages("devtools")
    ```
1. Install dependencies:
    ```
    devtools::install_dev_deps(".")
    ```

# Tests

1. Test the package  (or using the RStudio shortcut for your OS):
    ```
    devtools::test()
    ```
1. To test a specific file (e.g. `test-aggregate.R`):
    ```
    devtools::test(filter = "aggregate")
    ```

# Build

1. Build the package (or using the RStudio shortcut for your OS):
    ```
    devtools::build()
    ```
1. To test a specific file (e.g. `test-aggregate.R`):
    ```
    devtools::test(filter = "aggregate")
    ```

# Check

1. Check the package (or using the RStudio shortcut for your OS):
    ```
    devtools::check()
    ```

# Documentation

1. Build the documentation (or using the RStudio shortcut for your OS):
    ```
    devtools::document()
    ```
1. (Optional) Build the pkgdown website:
    ```
    pkgdown::build_site()
    ```
