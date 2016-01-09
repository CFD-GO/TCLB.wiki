# Introduction
Prometheus cluster uses SLURM
# Installation
## Getting the source
```bash
git clone https://github.com/CFD-GO/TCLB.git
cd TCLB
```
## Modules for compiliation
```bash
module load apps/r
module load apps/cuda
module load tools/openmpi
```
## Installing prerequisits
```bash
tools/install.sh rder
```
## Compilation
```bash
make configure
./configure
make d2q9
```
Compilation can be also done in parallel on nodes with:
```bash
srun -p plgrid --cpus-per-task=16 -A [grant] make -j 16
```