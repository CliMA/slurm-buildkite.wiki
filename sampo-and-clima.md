- `sampo.gps.caltech.edu` is the GPS file server
- `clima.gps.caltech.edu` is the CliMA GPU node with 8x NVIDIA A100

# Getting access
Email [`help-gps@caltech.edu`](mailto:help-gps@caltech.edu) and request access

# Setting up
Unlike central, clima doesn't have many modules available. The recommended approach is to install in your home directory.

## Installing Julia
The simplest option is to use [`juliaup`](https://github.com/JuliaLang/juliaup):

    curl -fsSL https://install.julialang.org | sh
