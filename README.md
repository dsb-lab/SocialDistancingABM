# SocialDistancingABM

Agent-based model for studying social distancing in bacterial populations.

This repository contains the code used for the simulations and analyses presented in:

> **Social distancing reduces crowding and bacterial cell death**  
> Leticia Galera-Laporta, Albert K. Yang, Júlia Vicens-Figueres, Jordi Garcia-Ojalvo, and Gürol M. Süel


## Installation

This project is implemented in Julia. The main simulation and analysis code is provided in `SocialDistancing.ipynb`.

The notebook automatically activates and instantiates the Julia project environment using the dependencies specified in `Project.toml`.

Representative output figures from a wild-type (WT) simulation are provided in the `Figures` directory.

Clone the repository:

```bash
git clone https://github.com/dsb-lab/SocialDistancingABM.git
cd SocialDistancingABM
```

Then open SocialDistancing.ipynb and run the notebook.

## Relation to CellBasedModels.jl

This project is based on [CellBasedModels.jl](https://github.com/dsb-lab/CellBasedModels.jl), developed by the dsb-lab.

The code in this repository derives from the CellBasedModels.jl codebase with the following common upstream ancestor:

**Commit:** [`c70ac3ef16d366b202211cc115c7fdd7dc393c4f`](https://github.com/dsb-lab/CellBasedModels.jl/commit/c70ac3ef16d366b202211cc115c7fdd7dc393c4f)
**Date:** July 2, 2024

Since that point, the codebase used in this work has been developed separately and includes modifications and extensions required for the models and simulations presented in the associated manuscript.

The current version of CellBasedModels.jl may therefore differ substantially from the implementation contained in this repository.

## License

See [LICENSE](LICENSE).

This repository contains code derived from CellBasedModels.jl. Please refer to the original [CellBasedModels.jl repository](https://github.com/dsb-lab/CellBasedModels.jl) for information about the original project and its authors.
