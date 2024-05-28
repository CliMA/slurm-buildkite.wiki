# Everything wrong with CI and related
## Current system status: 🟢 ([#3](https://github.com/CliMA/slurm-buildkite/wiki/CI-Incidents#-13-march-2024----3), [#4](https://github.com/CliMA/slurm-buildkite/wiki/CI-Incidents#-13-march-2024----4), [#6](https://github.com/CliMA/slurm-buildkite/wiki/CI-Incidents#-14-march-2024----6))
#### Days since the last incident: 15

## 27 May 2024

Update to CUDA 5.4 is broken. Error is related to `poll` not found.

## 🟢 20 May 2024 -- 22 May 2024

Atmos GPU benchmark edmf jobs time out 

https://buildkite.com/clima/climaatmos-ci/builds/18919
https://buildkite.com/clima/climaatmos-ci/builds/18898
https://buildkite.com/clima/climaatmos-ci/builds/18921

Fixed by https://github.com/CliMA/ClimaAtmos.jl/pull/3039

## 🟡 Coupler frequent depot failures -- (#12)

The coupler depot fails pretty frequently but it's not clear why. We want to document instances of its failure here to find a pattern in them.

- 17 April 2024: Multiple packages fail to precompile; the package files for them can't be found in the depot ([failing build](https://buildkite.com/clima/climacoupler-ci/builds/3417#018eecf0-0371-44ad-aaea-6722a8dab886))
  - Fixed: deleting `BlockArrays` from the depot to force recompilation fixed the error.
  - Example error message: 
> Failed to precompile ClimaCorePlots [cf7c7e5a-b407-4c48-9047-11a94a308626] to "/central/scratch/esm/slurm-buildkite/climacoupler-ci/depot/cpu/compiled/v1.10/ClimaCorePlots/jl_EfTnJc".
ERROR: LoadError: SystemError: opening file "/central/scratch/esm/slurm-buildkite/shared_depot/packages/BlockArrays/wTlvd/src/blockindices.jl": No such file or directory

  - Previous run on coupler CI failed because of a lack of memory (see [build](https://buildkite.com/clima/climacoupler-ci/builds/3416#018eea4d-b775-4150-869f-60868871700f)). Maybe this failure caused the run to exit incorrectly and corrupt some files.
    - Error message:
> slurmstepd: error: Detected 2 oom-kill event(s) in StepId=40868531.1. Some of your processes may have been killed by the cgroup out-of-memory handler.
srun: error: hpc-90-30: task 6: Out Of Memory
srun: launch/slurm: _step_signal: Terminating StepId=40868531.1
slurmstepd: error: *** STEP 40868531.1 ON hpc-90-30 CANCELLED AT 2024-04-16T21:43:03 ***

## 🟡 14 March 2024 -- (#6)

Two Atmos perf jobs have varying allocations between builds (not runs). No clear cause has been identified.

flame graph GPU job
* hpc-33-13 with allocs 2196768 ([build](https://buildkite.com/clima/climaatmos-ci/builds/17404#018e3553-da5b-44c8-9609-7c285eb3a073))
* On p100:
* hpc-25-20 with allocs 1662248 ([build](https://buildkite.com/clima/climaatmos-ci/builds/17410#018e38ff-073a-4023-9da1-e254765a5aeb))
* hpc-25-23 with allocs 1719992 ([build](https://buildkite.com/clima/climaatmos-ci/builds/17412#018e3920-ae90-4a64-955a-4316d8939a80))
* failed on hpc-26-14 with allocs 2127136 ([build](https://buildkite.com/clima/climaatmos-ci/builds/17415#_))

flame graph perf job (diagnostics)
* hpc-24-21 with allocs 20596072 ([build](https://buildkite.com/clima/climaatmos-ci/builds/17403#018e3532-ab96-4ddf-b148-5c8d1ef51433))
* hpc-22-21 with allocs 20596072 ([build](https://buildkite.com/clima/climaatmos-ci/builds/17410#018e38ff-0737-408d-b899-707d48f96df6))
* hpc-22-12 with allocs 10877544 ([build](https://buildkite.com/clima/climaatmos-ci/builds/17412#018e3920-ae8e-4ab1-832c-24d8db335b9d))
* hpc-22-13 with allocs 20596072 ([build](https://buildkite.com/clima/climaatmos-ci/builds/17415#018e3931-481b-48f1-913d-b4d140b7b8df))

Solved? **No**

## 🟡 13 March 2024 -- (#4)

Some ClimaAtmos jobs time out when being profiled with nsys. 

Error:
```
The timeout expired.
```

Example: [build](https://buildkite.com/clima/climaatmos-ci/builds/17444#018e3a8e-24f5-482e-a2e9-4434b539335f)

#### Solved? **NO**

We are currently working around it by removing the nsys calls.
  
## 🟡 13 March 2024 -- (#3)

Some of the ClimaAtmos allocation jobs seem to be non-deterministic.

Eg

- flame graph GPU job
1. failed with allocations 1.3x previous limit ([build](https://buildkite.com/clima/climaatmos-ci/builds/17404#018e3553-da5b-44c8-9609-7c285eb3a073))
2. updated the buildkite pipeline to request only P100, which:
* passed on hpc-25-20 with allocs 1662248 ([build](https://buildkite.com/clima/climaatmos-ci/builds/17410#018e38ff-073a-4023-9da1-e254765a5aeb))
* passed on hpc-25-23 with allocs 1719992 ([build](https://buildkite.com/clima/climaatmos-ci/builds/17412#018e3920-ae90-4a64-955a-4316d8939a80))
* failed on hpc-26-14 with allocs 2127136 ([build](https://buildkite.com/clima/climaatmos-ci/builds/17415#_))
- flame graph perf job (diagnostics)
1. initially failed with allocations 1.9x previous limit ([build](https://buildkite.com/clima/climaatmos-ci/builds/17403#018e3532-ab96-4ddf-b148-5c8d1ef51433))
2. I increased the allocation limit to 20596072
* passed on hpc-22-21 with allocs 20596072 ([build](https://buildkite.com/clima/climaatmos-ci/builds/17410#018e38ff-0737-408d-b899-707d48f96df6))
* failed on hpc-22-12 with allocs 10877544 because alloc limit was too large ([build](https://buildkite.com/clima/climaatmos-ci/builds/17412#018e3920-ae8e-4ab1-832c-24d8db335b9d))
3. decreased allocation limit to 17877544
* failed on hpc-22-13 with allocs 20596072 ([build](https://buildkite.com/clima/climaatmos-ci/builds/17415#018e3931-481b-48f1-913d-b4d140b7b8df))

#### Solved? **NO**

# Past incidents

<details>
  <summary>Click me for solved incidents</summary>

## 🟡 06 March 2024 -- (#5)

4 GPU jobs on Clima run with errors that indicate problems with direct memory access ([build](https://buildkite.com/clima/climaatmos-target-gpu-simulations/builds/219#018e2bee-bbbf-4475-95ef-fb7a3477a206)). It does not prevent merging PRs, but seems to lead to some problems.

Error:

```
[clima.gps.caltech.edu:3961726] Failed to register remote memory, rc=-1
```

This is also seen in ClimaCoupler runs with 4 GPUs, but not with 2 or 1 GPUs ([build](https://buildkite.com/clima/climacoupler-target-gpu-simulations/builds/50#018e33a1-2099-4ee4-a437-f78e11fa291c)).

30 April 2024: Seen again in ClimaCoupler, even after increasing `slurm_mem` to 20GB for atmos-only runs and 26GB for coupled runs ([build](https://buildkite.com/clima/climacoupler-cpu-gpu-benchmarks/builds/107#018f3004-efad-4a8e-b634-1875c1fd3b47)). It happens when using either Float32 or Float64.

#### Solved? **Yes**

We see this error when clima is saturated (i.e. all GPUs are in use). For example, [this run](https://buildkite.com/clima/climacoupler-cpu-gpu-benchmarks/builds/115#018f3655-4952-41ac-9f36-0134f59065fa) displays the remote memory error and was run when all 8 GPUs were in use. [This run](https://buildkite.com/clima/climacoupler-cpu-gpu-benchmarks/builds/124) corresponds to the same commit, but was run with no other jobs running on clima (4/8 GPUs idle), and it does not display the remote memory error.

This error doesn't seem to impact performance or correctness, and has a simple workaround if we really need a run without it, so I think it's somewhat resolved.

## 🟡 22 March 2024 -- (#10)

ClimaLand CI failing because files in depot can't be found. E.g. in [this build](https://buildkite.com/clima/climaland-ci/builds/3637#018e6733-ad2c-48b9-bb59-8b6780a71135).

Error message:
```
ERROR: LoadError: InitError: could not load library "/central/scratch/esm/slurm-buildkite/climaland-ci/depot/default/artifacts/ee4659b15eaedd38f43a66a85f17d45f8a4401c7/lib/libload_time_mpi_constants.so"
/central/scratch/esm/slurm-buildkite/climaland-ci/depot/default/artifacts/ee4659b15eaedd38f43a66a85f17d45f8a4401c7/lib/libload_time_mpi_constants.so: cannot open shared object file: No such file or directory
```

This happened yesterday and we cleared the land depot, but since it's happening again we should investigate further.

Solved? **No**

## 🔴 9 April 2024 -- 13 April 2024 (#11)

CI across all repos has had very high wait times today. This is because the GPU queue on new-central is full; as of 5pm, 983 jobs are waiting, 98 of which are ours. Our node is also down, so we can't run jobs on that either. Both CPU and GPU runs are stuck waiting for agents. This is pretty disruptive as nothing can be merged while this remains unresolved.

Solved? **Yes**

#### Due to: external factors

A combination of problems:
- nodes failing on central
- high utilization of the cluster
- issues with the scheduler (if there are several jobs waiting in one queue, jobs in other queues wouldn't start even if resources are available)


## 🟡 1 April 2024 --  2 April 2024 (#11)
Random job failure in ClimaAtmos ci. Example [build](https://buildkite.com/clima/climaatmos-ci/builds/17983#018e9a95-e002-487f-b8c2-ad8b4d36bf8e). The jobs run fine when retrying.

Error message:
```
srun: error: Unable to confirm allocation for job 40597723: Socket timed out on send/recv operation
srun: Check SLURM_JOB_ID environment variable. Expired or invalid job 40597723
🚨 Error: Error setting up job executor: The global environment hook exited with status 1
```

Also seen in ClimaLand.jl ([build](https://buildkite.com/clima/climaland-ci/builds/3715)), and runs fine when re-run.

Error message:
```
slurm_load_jobs error: Socket timed out on send/recv operation
🚨 Error: Error setting up job executor: The global environment hook exited with status 1
```

#### Due to

`slurm-buildkite` has a [setup](https://github.com/CliMA/slurm-buildkite/blob/d271652a2a348a0a850cbfccc30b3874245ed8cb/hooks/environment#L24
) and teardown steps to create the same temporary folders on multiple nodes (for MPI runs). These steps were calling slurm from within a slurm job. Sometimes, slurm would timeout, and the job would abort.

To workaround this, we use `pdsh`. For example, for the teardown step:
```diff
-srun --ntasks-per-node=1 --ntasks=${SLURM_JOB_NUM_NODES} rm -rf "/tmp/slurm_${SLURM_JOB_ID}"
+pdsh -w $SLURM_NODELIST rm -rf "/tmp/slurm_${SLURM_JOB_ID}"
```
`pdsh` does not invoke slurm, but executes the command on all nodes, making the solution more robust with respect to slurm outages.

Solved? **YES**

## 🟡 25 March 2024 -- (#11)

Random job failure in ClimaAtmos ci. The jobs run fine when retrying.

Error message:
```
srun: error: Unable to confirm allocation for job 40597723: Socket timed out on send/recv operation
srun: Check SLURM_JOB_ID environment variable. Expired or invalid job 40597723
🚨 Error: Error setting up job executor: The global environment hook exited with status 1
```

Solved? **No, but it doesn't seem to be occuring anymore**

## 🟡 20 March 2024 -- (#9)

Random job failure during solve.

![Screen Shot 2024-03-21 at 8 00 21 AM](https://github.com/CliMA/slurm-buildkite/assets/38083334/b09d63b4-ef64-4aab-9dbc-5c246666cfea)

Due to: bug

Simulation failing but proper error message throwing failing due to string interpolation (not GPU friendly)

https://buildkite.com/clima/climacoupler-longruns/builds/502#018e6135-a881-42d8-a63b-9e27837cb1fd

Solved? 
Will be solved in https://github.com/CliMA/ClimaCoupler.jl/issues/711. 


## 🟡 19 March 2024 -- (#8)

Some ClimaAtmos jobs failed due to the following error. They run fine when retrying.

Error:
```
srun: error: Unable to confirm allocation for job 40519699: Unable to contact slurm controller (connect failure)
srun: Check SLURM_JOB_ID environment variable. Expired or invalid job 40519699
🚨 Error: Error tearing down job executor: The global pre-exit hook exited with status 1
```

Solved? **No, but it doesn't seem to be occuring anymore**


## 🔴 18 March 2024 (#7)

The `nsight` module was broken. Admins updated the module and removed the old one. 

#### Due to

External factors.

#### Solved? **YES**

Update to `climacommon/2024_03_18`.

## 🟡 06 March 2024 -- 07 March 2024 (#2)

SLURM on clima schedules multiple GPU jobs on the same GPUs.

Eg:

![image](https://github.com/CliMA/slurm-buildkite/assets/9167485/72113574-f0dd-4fb4-a9a9-1aa32785e13b)

#### Due to

SLRUM option `SLURM_GPU_BIND=none`. The option was introduce to allow device to device communication in MPI runs, given that SLRUM did not support this feature well. (see [comment](https://github.com/open-mpi/ompi/issues/11949#issuecomment-1737712291)). This flag messed with how GPUs were used.

#### Solved? **YES**

- Diagnosed problem 
- Tested and verified that removing the flag distributes jobs correctly
- Found that the new version of SLURM contains a potential fix for this
- Asked Scott to upgrade SLRUM
- Verified that new flag behaves as expected

#### Required change:

```diff
-  SLURM_GPU_BIND: none # https://github.com/open-mpi/ompi/issues/11949#issuecomment-1737712291
+  SLRUM_GRES_FLAGS: "allow-task-sharing"
```

## 🔴 06 March 2024 (#1)

Module system on central is broken. Modules are not correctly loaded, jobs crash.

#### Example error message
```
We are on a RedHat 9 node
Loading climacommon/2024_02_27
  ERROR: Unable to locate a modulefile for 'nsight-systems/2023.3.1'
  ERROR: Load of requirement nsight-systems/2023.3.1 failed
```

#### Due to

External factors (IMSS pushed a broken update to `login3`)

#### Solved? **YES**

- Established that the problem is not on our side.
- Sent an email to IMSS reporting the problem with steps to reproduce.

</details>

Legend:

🔴 = we cannot merge PRs

🟡 = we can still merge PRs, but things are not working as expected.

🟢 = everything is working as expected