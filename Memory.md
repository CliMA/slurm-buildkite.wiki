# Specifying memory requirements

Slurm provides three ways of specifying memory requirements for a job

* [`--mem`](https://slurm.schedmd.com/sbatch.html#OPT_mem): memory per node, or 0 to get all memory on the node.
* [`--mem-per-cpu`](https://slurm.schedmd.com/sbatch.html#OPT_mem-per-cpu)
* [`--mem-per-gpu`](https://slurm.schedmd.com/sbatch.html#OPT_mem-per-cpu)

One problem that may occur with using `--mem` is that if a user just specifies [`--ntasks`](https://slurm.schedmd.com/sbatch.html#OPT_ntasks), the tasks may be scheduled on any combination of nodes; all tasks on a given node must share the same block of memory. In this case, it may be more reliable to specify `--mem-per-cpu` (by default, Slurm will allocate 1 cpu per task: see [`--cpus-per-task`](https://slurm.schedmd.com/sbatch.html#OPT_cpus-per-task) to change this).

Note that [`--exclusive`](https://slurm.schedmd.com/sbatch.html#OPT_exclusive) by itself does _not_ give you access to all the memory: you also need to specify `--mem=0`.