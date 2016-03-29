## Introduction
Prometheus cluster uses SLURM queue. So, to see queue you use `squeue`, to run jobs you run `sbatch` and to run interactive you use `srun`. Details on using Prometheus are [here](https://kdm.cyfronet.pl/portal/Prometheus:Podstawy).

To ease the work with TCLB on Prometheus, a repository of cluster-specific tools was created at [llaniewski/TCLB-PL-GRID](https://github.com/llaniewski/TCLB-PL-GRID). If you clone it to `p` subdirectory, you can use it to compile and run TCLB with the below instructions.
## Installation
### Getting the source
```bash
git clone https://github.com/CFD-GO/TCLB.git
cd TCLB
git clone https://github.com/llaniewski/TCLB-PL-GRID.git p
```
### Modules for compiliation
```bash
module load apps/r
module load apps/cuda
module load tools/openmpi

module load tools/java8 # (adjoint) for tapenade 3.10 nad higher
```
### Installing prerequisits
```bash
tools/install.sh rdep
p/config # this will setup the grant name
```
### Compilation
```bash
make configure
./configure
make d2q9
```
Compilation can be also done in parallel (recommended) on nodes with:
```bash
p/make d2q9
```

## Running cases
### Script
The PL-Grid tools repository provides a convenient way to run your cases in the queue on Prometheus:
```bash
p/run d2q9 example/karman.xml    # run karman.xml with the d2q9 model
p/run d2q9 example/karman.xml 4  # run on 4 GPUs (2 nodes with 2 gpus each)
~/TCLB/p/run d2q9 karman.xml          # run karman.xml from another directory
```
