# R package: minfi (Epignostix fork)

Fork of Bioconductor [minfi](http://bioconductor.org/packages/devel/bioc/html/minfi.html) with two changes on top of upstream `hansenlab/minfi`:

1. Support for the custom EPICv2 manifest [`mwsill/IlluminaHumanMethylationEPICv2manifest`](https://github.com/mwsill/IlluminaHumanMethylationEPICv2manifest).
2. A fix for the Bioconductor 3.22 `Seqinfo` change that breaks upstream `minfi`.

```r
library(devtools)
install_github('mwsill/IlluminaHumanMethylationEPICv2manifest')
install_github('epignostix/minfi')
```

## The Seqinfo fix

The load/use error under Bioc 3.22 is **not an R-version problem**: in Bioconductor 3.22 the `Seqinfo` class was moved out of `GenomeInfoDb` into a new dedicated `Seqinfo` package. Upstream `minfi` has not been updated for this and fails. This fork is fixed accordingly. Intended for Bioconductor ≥ 3.22.
