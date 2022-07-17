# Installation

## Requirements
* [R](https://cran.r-project.org/)
* [RStudio](https://www.rstudio.com/)
* [Git](https://git-scm.com/download/)

## Setup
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

# Style

1. Style the package:
   ```
   install.packages("styler")
   styler::style_pkg()
   ```
1. Verify the changes.

# Lint

1. Lint the package:
   ```
   install.packages("lintr")
   lintr::lint_package()
   ```
1. Address warnings
1. Iterate until no warnings

# Test

1. Test the package  (or using the RStudio shortcut for your OS):
    ```
    devtools::test()
    ```
1. To test a specific file (e.g. `test-aggregate.R`):
    ```
    devtools::test(filter = "aggregate")
    ```

# Document

1. Build the documentation (or using the RStudio shortcut for your OS):
    ```
    devtools::document()
    ```
1. (Optional) Build the pkgdown website:
    ```
    pkgdown::build_site()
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
