[Nvidia Nsight Systems](https://developer.nvidia.com/nsight-systems) is a profiler and code analysis tool. The profiler is available on the cluster, and the viewer can be downloaded from [the Nvidia website](https://developer.nvidia.com/gameworksdownload) (free developer account is required).


# Basic usage

It is installed on the cluster as the `nsight-systems/2022.2.1` module.

```sh
nsys profile <program>
```
See [User guide](https://docs.nvidia.com/nsight-systems/UserGuide/index.html) for options, and [NVTX.jl](https://github.com/simonbyrne/NVTX.jl) for instrumenting Julia code.

# Profiling MPI code

`nsys` can profile MPI commands by specifying `--trace=mpi`. You also need to specify the MPI implementation: `--mpi-impl=openmpi` for Open MPI, or `--mpi-impl=mpich` for MPICH.

It can be used in two ways:

## Profiler outside launcher

If all the tasks are on a single node, then you can run the profiler outside the launcher: `nsys profile <launcher> <program>`, for example:
```yaml
  - label: "Nsight - single node profile"
    command:
      - module load nsight-systems/2022.2.1 # or specify in agents: module block
      - nsys profile --output=report-single --trace=mpi --mpi-impl=openmpi srun --cpu-bind=cores <program>
    artifact_paths:
      - "report-single.nsys-rep"
    agents:
      slurm_ntasks_per_node: 3
      slurm_nodes: 1
```
