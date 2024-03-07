# Everything that went wrong with CI and related
## Current system status: 🟢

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

Legend:

🔴 = we cannot merge PRs

🟡 = we can still merge PRs, but things are not working as expected.

🟢 = everything is working as expected