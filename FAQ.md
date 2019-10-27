# FAQ

## Caching of `knitr`/`rmarkdown` chunks does not work with `mlr3`.

[`knitr`](https://cran.r-project.org/package=knitr) per default uses R's lazy-load database to store the results of individual chunks.
The lazy-load database is an internal feature of R, and has [issues handling active bindings](https://github.com/r-lib/R6/issues/152).
Fortunately, it is possible to disable lazy-loading by setting the chunk option `cache.lazy` to `FALSE`:

```{r}
knitr::opts_chunk$set(cache = TRUE, cache.lazy = FALSE)
```
