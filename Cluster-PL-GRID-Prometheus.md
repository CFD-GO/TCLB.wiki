## Introduction
Prometheus cluster uses SLURM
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
```
### Installing prerequisits
```bash
tools/install.sh rdep
```
### Compilation
```bash
make configure
./configure
make d2q9
```
Compilation can be also done in parallel on nodes with:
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
