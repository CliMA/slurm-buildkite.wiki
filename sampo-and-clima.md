- `sampo.gps.caltech.edu` is the CliMA file server
- `clima.gps.caltech.edu` is the CliMA GPU node with 8x NVIDIA A100

# Getting access
Email [`help-gps@caltech.edu`](mailto:help-gps@caltech.edu) and request access

# Setting up
Unlike central, clima doesn't have many modules available. The recommended approach is to install in your home directory.

## SSH config

Add to your local `~/.ssh/config` file
```
Host clima
  HostName clima.gps.caltech.edu
  User [username]
```

To access from outside the network, either use the Caltech VPN
```
Match final host !ssh.caltech.edu,*.caltech.edu !exec "nc -z -G 1 login.hpc.caltech.edu 22"
  ProxyJump ssh.caltech.edu
```    

# About the machine

## Storage
- `/home/[username]` (capped at 1TB): mounted from `sampo`, and is backed up
- `/net/sampo/data1` (200TB): mounted from `sampo`. Not backed up, but is protected by redundant RAID partition
- `/scratch` (70TB): fast SSD, not backed up and no RAID redundancy

If you're on the local network, you can mount home and `data1` via Samba `smb://sampo.gps.caltech.edu/` (you may need to request access).

## CPU usage

- `top`


## GPUs

`clima` has 8&times;NVIDIA 80GB A100 GPUs, connected via NVlink.

- `nvidia-smi` gives a summary of all the GPUs
    - `nvidia-smi topo -m` shows the connections between GPUs and CPUs
- `nvtop` gives you a live-refresh of current GPU usage

To control what GPUs your application will use, set [`CUDA_VISIBLE_DEVICES`](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#env-vars), e.g. 
```
export CUDA_VISIBLE_DEVICES=2,5
```
will use devices 2 and 5 (keep in mind that the devices are numbered 0 through 7).



# Software

We have set up a common environment. You can load this by
```
module load common
```

This will set the appropriate Julia preferences, so you should not need to e.g. call `MPIPreferences.use_system_binary()`.


# Useful tips

## `tmux`

Helpful for using long-running jobs.

