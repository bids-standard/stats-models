BIDS Stats Models
=================

*A specification for neuroimaging statistical models.*

*BIDS Stats Models* describe how to fit *statistical models for neuroimaging data* 
using *a machine-readable JSON document*.  
Its purpose is prescriptive (as in a recipe), 
rather than descriptive (as in summary of already fit models). 

A *BIDS Stats Models* — in combination with a preprocessed BIDS dataset — 
is sufficient to execute statistical models, 
with minimal configuration and intervention required from the user.

The **mission** of *BIDS Stats Models* is to promote scientific best practice 
by making neuroimaging models *transparent and reproducible*, 
as well as encouraging the development of *standardized and automated* statistical analysis pipelines.

`````{grid} 1 1 1 2
:gutter: 3 3 3 3

````{grid-item-card}
:shadow: md

```{card-header}
**📖 Learn more**
```

**[](motivation.md)**: Why do we need *BIDS Stats Models*?

**[](walkthrough-1.md)**: Step-by-step introduction

**[Specification](reference.md)**: Dive into the technical reference
````

````{grid-item-card}
:shadow: md

```{card-header}
**🚀 Get started**
```

**[](model-zoo.md)**: View example models on public datasets, and modify them to your own data

**[Default model](default_model.md)**: How to create a simple model
````

`````

## How to cite

If you use the BIDS Stats Models specification in your work, please cite the
archived specification release on Zenodo via the concept DOI
[10.5281/zenodo.8412173](https://doi.org/10.5281/zenodo.8412173) (which always
resolves to the latest archived version), or cite the specific version DOI for
the release you used.

Full citation metadata (authors, version, and license) is maintained in
[`CITATION.cff`](https://github.com/bids-standard/stats-models/blob/main/CITATION.cff)
and can also be exported in APA or BibTeX format using the **Cite this
repository** button on the
[GitHub repository](https://github.com/bids-standard/stats-models).

## Acknowledgments

BIDS Stats Models is supported by NIH award R01MH109682,
and is part of the [Brain Imaging Data Standard (BIDS)](https://bids.neuroimaging.io/index.html) community.
