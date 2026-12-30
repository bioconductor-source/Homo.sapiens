# Homo.sapiens

> **This is a placeholder repository.** It does not contain the source code
> of the *Homo.sapiens* package.

*Homo.sapiens* is a legacy Bioconductor annotation package. Rather than being
maintained in a version-controlled source repository, it was contributed to
Bioconductor as a large, pre-built source tarball. The contents of that
tarball have not been extracted into this repository, so the package source
is not available here at this time.

The package itself remains fully available from Bioconductor:

- Package page: <https://bioconductor.org/packages/Homo.sapiens>
- Source tarball (Bioconductor devel, version 1.3.1):
  <https://bioconductor.org/packages/devel/data/annotation/src/contrib/Homo.sapiens_1.3.1.tar.gz>

To install it:

```r
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install("Homo.sapiens")
```

## Contents of this repository

- `README.md`: this file.
- `pkg_info.json`: the package name, version, maintainer and tarball
  location, recorded
  from the Bioconductor devel annotation VIEWS file when this repository was created.

This repository reserves the name *Homo.sapiens* in the `bioconductor-source` organization. Its
contents may be replaced by updated information or the package source in the future.
