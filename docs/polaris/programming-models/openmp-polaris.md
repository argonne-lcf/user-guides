---
tags:
  - OpenMP
---

# OpenMP

## Overview

The OpenMP API is an open standard for parallel programming. The specification document can be found here: [OpenMP Specification](https://www.openmp.org). The specification describes directives, runtime routines, and environment variables that allow an application developer to express parallelism (e.g., shared memory multiprocessing and device offloading). Many compiler vendors provide implementations of the OpenMP specification ([OpenMP Specifications](https://www.openmp.org/specifications)).

## Setting the environment to use OpenMP on Polaris

Many of the programming environments available on Polaris have OpenMP support.

| Module | OpenMP CPU Support? | OpenMP GPU Support? |
| --- | --- | --- |
| `PrgEnv-nvidia` | Yes | Yes | 
| `llvm` | Yes | Yes |
| `PrgEnv-gnu` | Yes | No |
| `PrgEnv-cray` | Yes | Yes* |

*Currently, `PrgEnv-cray` is not recommended for OpenMP offload.

By default, the `PrgEnv-nvidia` module is loaded. To switch to other modules, you can use `module switch`.

### Using `PrgEnv-nvidia`

This is loaded by default, so there's no need to load additional modules. You can confirm that it is loaded by running `module list` to check that `PrgEnv-nvidia` is in the list.

### Using LLVM

To use the LLVM module, load the following:

```
module use /soft/modulefiles
module load mpiwrappers/cray-mpich-llvm
module load cudatoolkit-standalone
```

See [LLVM Compilers on Polaris](../compiling-and-linking/llvm-compilers-polaris.md) for more information.

### Using PrgEnv-gnu

To switch from `PrgEnv-nvidia` to `PrgEnv-gnu`, you can run:

```
module switch PrgEnv-nvidia PrgEnv-gnu
```

`gcc` and `gfortran` on Polaris weren't built with GPU support.

### Using `PrgEnv-cray`

To switch from `PrgEnv-nvidia` to `PrgEnv-cray`, you can run:

```
module switch PrgEnv-nvidia PrgEnv-cray
```

To use OpenMP on the GPU, load `cudatoolkit-standalone`, although this is not recommended at the moment.

```
module load cudatoolkit-standalone
```

## Building on Polaris

The following table shows what compiler and flags to use with which PrgEnv:

| Module | Compiler | Flags |
| --- | --- | --- |
| `PrgEnv-nvidia` | `cc`/`CC`/`ftn` (`nvc`/`nvc++`/`nvfortran`) | `-mp=gpu -gpu=cc80` | 
| `llvm` | `mpicc`/`mpicxx` (`clang`/`clang++`) | `-fopenmp --offload-arch=sm_80` | 
| `PrgEnv-gnu` | `cc`/`CC`/`ftn` (`gcc`/`g++`/`gfortran`) | `-fopenmp` |
| `PrgEnv-cray` | `cc`/`CC`/`ftn` | `-fopenmp` |

For example, to compile a simple code hello.cpp:

### For `PrgEnv-nvidia`, after loading the modules as discussed above, we would use:

```
CC -mp=gpu -gpu=cc80 hello.cpp
ftn -mp=gpu -gpu=cc80 hello.F90
```

### For LLVM, after loading the modules as discussed above:

```
mpicxx -fopenmp --offload-arch=sm_80 hello.cpp 
```

Note that if you want to force the code to error out if it cannot run on the GPU (instead of falling back to run on the host, which is the default), you can additionally compile with `-fopenmp-offload-mandatory`.

### For PrgEnv-gnu, after loading the modules as discussed above, we would use:

```
CC -fopenmp hello.cpp
ftn -fopenmp hello.F90
```

### For PrgEnv-cray, after loading the modules as discussed above, we would use:

```
CC -fopenmp hello.cpp
ftn -fopenmp hello.F90
```

## Running on Polaris

To run, you can execute the produced executable or use mpiexec in a job script, and then submit the script to the Polaris queue, like:

```bash linenums="1" title="submit.sh"
#!/bin/sh
#PBS -l select=1:system=polaris
#PBS -l walltime=0:30:00
#PBS -q debug 
#PBS -A <project>
#PBS -l filesystems=home:eagle

cd ${PBS_O_WORKDIR}
mpiexec -n 1 ./executable
```

Submit it to the queue:

```bash
qsub -l select=1:system=polaris -l walltime=0:30:00 -l filesystems=home:eagle -q debug -A <project> ./submit.sh
```

In the above, having the PBS options in the script and on the command line is redundant, but we put it there to show both ways of launching. This submits the script to one node in the debug queue on Polaris, requesting 30 minutes and the eagle and home file systems. It charges the time to your project, `<project>`.

More details for setting up the job script are in [Example Job Scripts](../../running-jobs/example-job-scripts.md).

## Example

```cpp linenums="1" title="hello.cpp"
#include <stdio.h>
#include <omp.h>

int main(int argc, char** argv) {

  printf("Number of devices: %d\n", omp_get_num_devices());

  #pragma omp target
  {
    if (!omp_is_initial_device())
      printf("Hello world from accelerator.\n");
    else
      printf("Hello world from host.\n");
  }
  return 0;
}
```

```fortran linenums="1" title="hello.F90"
program main
  use omp_lib
  implicit none
  integer flag
  
  write(*,*) "Number of devices:", omp_get_num_devices()

  !$omp target map(from:flag)
    if (.not. omp_is_initial_device()) then
      flag = 1
    else
      flag = 0
    endif
  !$omp end target

  if (flag == 1) then
    print *, "Hello world from accelerator"
  else
    print *, "Hello world from host"
  endif

end program main
```

Compile:

```bash
CC -mp=gpu -gpu=cc80 hello.cpp -o c_test
ftn -mp=gpu -gpu=cc80 hello.F90 -o f_test
```

Run:

```bash
mpiexec -n 1 ./c_test
```

``` { .output .no-copy }
Number of devices: 4
Hello world from accelerator.
```

```bash
mpiexec -n 1 ./f_test
```

``` { .output .no-copy }
 Number of devices:            4
 Hello world from accelerator
```
