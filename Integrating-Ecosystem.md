This page lists all the points necessary when integrating a new mlr3 extension package.

## Dependencies

Be convervative with dependencies.
Do not import additional packages for their convenient helper functions.
Everything that can be reasonably solved with base R or `data.table()` should be solved with R or `data.table()`.
All third-party packages that only required by a not substantial subset of your package should go into `Suggests` and loaded (not attached!) on-demand via `mlr3misc::require_namespaces()`/`base::requireNamespace()`.

Also make sure to check out the functions [mlr3misc](https://github.com/mlr-org/mlr3misc) provides.


## Unit Tests

`checkmate` comes with a phlethora of expectation functions, and `mlr3` implements even more for most objects in `mlr3`.
The later are shipped with `mlr3` (c.f. [this directory](https://github.com/mlr-org/mlr3/tree/master/inst/testthat)) and can be sourced with the following line:

```{r}
lapply(list.files(system.file("testthat", package = "mlr3"), pattern = "^helper.*\\.[rR]$", full.names = TRUE), source)
```

This should usually be safe to place into `inst/testthat/helper.R`.


## Doc
- Add the package to [mlr3wiki-Extension packages](https://github.com/mlr-org/mlr3/wiki/Extension-Packages) and describe its purpose
- Add the package to [mlr3wiki-CI Status](https://github.com/mlr-org/mlr3/wiki/CI-Status) following the semantics of the already listed packages
- Copy the badges from the [mlr3 README](https://github.com/mlr-org/mlr3/blob/master/README.Rmd) and adjust the names to the one of the new repo
- (Optional): If the package is being used in the [mlr3book](https://github.com/mlr-org/mlr3book), add it also to its [DESCRIPTION](https://github.com/mlr-org/mlr3book/blob/7c618ebe5ad27a6b4c43354048166265e9b4d96b/DESCRIPTION) file

## CI
It is easiest to call `tic::use_tic()` first and then
- Overwrite the created `.travis.yml` file with the contents of [.travis.yml](https://github.com/mlr-org/mlr3/blob/7c603a105cfc77a542b84c45c1048b8c173744b0/.travis.yml) 
- Add `TRAVIS_ACCESS_TOKEN` as an env variable to the Travis repo so that mlr3book builds are automatically triggered. To do so, install the `travis` system library, log in with `travis login --org --auto` and run `travis token`. Store the displayed token as the env variable mentioned above

## Web presence
- Add the repo to the Netlify DNS list using the scheme `<pkg-name.mlr.org.com`. You can simply follow the already existing entries.
- Set a CNAME file in the Github repo under "Settings -> Github pages" pointing the new custom domain just created via Netlify

## Installing/Updating
- Add the package to [mlr3verse](https://github.com/mlr-org/mlr3verse) so that it will also be installed along with the mlr3 package suite and can be updated easily
	- Add it to the [DESCRIPTION](https://github.com/mlr-org/mlr3verse/blob/d64a8fe2b0b0dc34d53903d87028ce9a84a89bcd/DESCRIPTION) file
	- Add it to https://github.com/mlr-org/mlr3verse/blob/d64a8fe2b0b0dc34d53903d87028ce9a84a89bcd/R/update.R#L77-L81
