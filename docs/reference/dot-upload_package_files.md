# Helper function for file uploads.

Helper function for file uploads.

## Usage

``` r
.upload_package_files(directory, DS_ref, dev, force, verbose = FALSE)
```

## Arguments

- directory:

  the data package directory

- DS_ref:

  the 7-digit DataStore reference id (character)

- dev:

  logical - dev vs secure API

- force:

  logical - EMLeditor convention; FALSE = print per-file progress, TRUE
  = quiet

## Value

list(status=, ...) - see above
