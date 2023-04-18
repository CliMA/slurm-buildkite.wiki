

# CUDA-aware MPI

## Configuration
Use the following modules:
```
cuda/11.2  ucx/1.13.1_cuda-11.2 openmpi/4.1.5_cuda-11.2
```

Need to set the environment variable `JULIA_CUDA_MEMORY_POOL=none` (see [MPI.jl known issues](https://juliaparallel.org/MPI.jl/stable/knownissues/#CUDA-aware-MPI)).

## Check that it is using GPU-to-GPU direct communication

Look at profile, make sure it is not using `DtoH`/`HtoD` memory operations.