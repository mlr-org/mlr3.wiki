# Deprecated Learners

Some learners have not been migrated from `mlr` to the `mlr3` ecosystem for various reasons.

The following learners are deprecated because the underlying package has been removed from CRAN:
- `classif.clusterSVM`
- `classif.dcSVM`
- `classif.extraTrees`
- `classif.gaterSVM`
- `classif.geoDA`
- `classif.linDA`
- `classif.nodeHarvest`
- `classif.quaDA`
- `classif.rrlda`
- `regr.extraTrees`
- `regr.nodeHarvest`

The following learners are designed primarily for functional data. They may eventually be implemented in the `mlr3fda` package:
- `classif.fdausc.glm`
- `classif.fdausc.kernel`
- `classif.fdausc.knn`
- `classif.fdausc.np`
- `classif.FDboost`
- `classif.fgam`
- `regr.FDboost`
- `regr.fgam`

The following learner did not meet the performance threshold for inclusion in `mlr3`:
- `classif.pamr`
