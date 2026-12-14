---
keywords:
  - compilers
  - mpicc
  - mpicxx
  - mpifort
  - icpx
---

# Compiling and Linking Overview

## Compiling on Aurora Login and Compute Nodes

If your build system does not require GPUs for the build process, the compilation of GPU-accelerated codes is generally expected to work well on the Aurora login nodes. If your build system _does_ require GPUs, then currently that must be done on the compute nodes either via an [interactive](../running-jobs-aurora.md#interactive-jobs-on-compute-nodes) or batch job submission. Doing this interactively in a single-node job may be the preferred route as it also provides an opportunity to quickly test the executable.

## File System

It is helpful to realize that the home file system is `gecko` and the `project` spaces reside on the Lustre file system called `Flare`. The file systems are not backed up, and users should take care to retain copies of important files (e.g., local resources or ALCF's `eagle` file system).

## oneAPI Programming Environment

The oneAPI programming environment is currently the single environment for building and running software to maximally use the available hardware resources. The oneAPI environment is loaded by default for users and is principally defined by the following set of modules and related variants.

- `oneapi`: Intel oneAPI HPC toolkit.
- `mpich`: MPI libraries.

Additional modules loading `GNU` CPU compilers and parallel application launch support (e.g., libfabric and cray-pals) are also provided in the default environment. The oneAPI environment provides C, C++, and Fortran compilers and associated MPICH MPI wrappers for building applications targeting CPUs and GPUs based on the OpenMP, SYCL, and OpenCL programming models.

- `mpicc` - C Compiler
- `mpicxx` - C++ Compiler (a.k.a `mpic++`)
- `mpifort` - Fortran Compiler (a.k.a `mpif77` & `mpif90`)

## Mixed C/C++ & Fortran Applications

For applications consisting of a mix of programming languages that use MPI, it is important to use the same Fortran compiler for building the application as was used to build MPI because of mpi.mod (and similar) incompatibilities.

## Additional Software and Build Tools

A suite of build tools and libraries are available in the default Aurora PE environment. Users can look at the list of available modules with `module avail` to find build tools such as `cmake`.

```bash
module load cmake
cmake --version
```

``` { .output .no-copy }
cmake version 3.31.11
```