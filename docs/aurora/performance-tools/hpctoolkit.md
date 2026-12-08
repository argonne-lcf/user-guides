---
description: Profile CPU and GPU applications on Aurora with HPCToolkit and analyze results remotely using HPCViewer.
authors:
  - JaeHyuk Kwack
last_verified: 2026-12-08
---

# HPCToolkit

## Introduction
HPCToolkit is an open-source suite of performance measurement and analysis tools for parallel, multilingual, and GPU-accelerated applications on HPC systems. It uses statistical call-path sampling and binary analysis to attribute performance metrics directly to source code lines, loops, and inlined functions—even on fully optimized binaries—with low measurement overhead.

The following figure describes HPCToolkit's primary components and their relationships:
![HPCToolkit workflow](images/hpctoolkit-workflow.png "HPCToolkit workflow")

## Using HPCToolkit on Aurora

Run HPCToolkit on Aurora compute nodes, not the login nodes. The `hpcrun` example below uses 32 nodes; to follow along interactively, request 32 nodes in the `debug-scaling` queue:

```bash
qsub -I -l select=32,walltime=1:00:00,filesystems=home:flare -A <project> -q debug-scaling
```

See [Running Jobs on Aurora](../running-jobs-aurora.md) for other queues and options.

### Loading the module

The HPCToolkit modules are under `/soft/modulefiles`, which isn't in the default module search path, so add it first:

```bash
module use /soft/modulefiles && module load hpctoolkit/modulepath && module load hpctoolkit
```

```text { .output .no-copy }
Adding module path /soft/perftools/hpctoolkit/modulefiles

The following have been reloaded with a version change:
  1) hpctoolkit/modulepath => hpctoolkit/2026.2.0

```

```bash
hpcrun --version
```

```text { .output .no-copy }
hpcrun: A member of HPCToolkit, version 2026.1.0-alpha
git branch:  2026.0.0-alpha-301-g019d6dfc0+
install dir: /soft/perftools/hpctoolkit/.install/2026-04/spack/opt/spack/linux-icelake/hpctoolkit-develop-lgeejdpm2rbzbm2umdlcwpxszz64t54r
PAPI support: yes
- PAPI: 7.2.0.0
NVIDIA CUDA support: no
AMD ROCm support: no
Intel Level Zero support: yes
- Level Zero: 1.24.0
- GTPin: enabled
OpenCL support: yes
Python support: yes
```

### `hpcrun`: measure CPU and/or GPU activities

Use `hpcrun` with MPI on Aurora by placing it between `mpiexec` and your application:
```bash
mpiexec -n 384 --ppn 12 hpcrun -e gpu=level0 <path>
```

This runs 384 MPI ranks on 32 nodes, 12 per node. Replace `<path>` with the path to your application, followed by its arguments, and `-e gpu=level0` with the `hpcrun` options for what you want to measure (see the table below). Other `mpiexec` options, and a GPU binding script such as `gpu_tile_compact.sh`, go before `hpcrun`, as in the [example below](#cpu-and-gpu-tracing-for-kynema-sgf-on-aurora).

The following outlines several options for using HPCToolkit to monitor the performance of GPU operations offloaded from SYCL or OpenMP to Intel’s Level Zero runtime. On Intel GPUs, HPCToolkit’s default PC sampling period is $2^{20}$ ns (about 1 ms).

| `hpcrun` options | What is monitored |
| :--- | :--- |
| `-e gpu=level0` | coarse-grain profiling of GPU operations runtime |
| `-e gpu=level0 -t` | coarse-grain profiling and tracing of GPU operations |
| `-e gpu=level0 -tt` | coarse-grain profiling and high-resolution tracing of GPU operations |
| `-e CPUTIME -e gpu=level0 -tt` | CPU and GPU tracing in addition to profiling  |
| `-e gpu=level0,inst=count` | coarse-grain profiling of GPU operations; fine-grain measurement within kernels using binary instrumentation to count instructions|
| `-e gpu=level0,pc[@k]` | coarse-grain profiling of GPU operations; fine-grain profiling within GPU kernels using PC sampling every $2^k$ ns | 

### `hpcstruct`: Analyze CPU and GPU binaries using multiple threads

```bash
hpcstruct [--gpucfg yes] <path>
```

Here `<path>` is the measurement directory that `hpcrun` created, such as `hpctoolkit-kynema_sgf-measurements-9160851.aurora` in the [example below](#cpu-and-gpu-tracing-for-kynema-sgf-on-aurora).

This step enables you to:

* Recover program structure information
    * Files, functions, inlined templates or functions, loops, source lines
* In parallel, analyze all CPU and GPU binaries that were measured by HPCToolkit
    * typically analyze large application binaries with 16 threads
    * typically analyze multiple small application binaries concurrently with 2 threads each
* Cache binary analysis results for reuse when analyzing other executions

/// note
`--gpucfg yes` needed only for analysis of GPU binaries for interpreting PC samples
///

### `hpcprof`/`hpcprof-mpi`: Associate measurements with program structure

For small and moderate-size executions, analyze the data on one node with `hpcprof`, which uses multithreading:

```bash
hpcprof <path>
```

For large executions, analyze the data with `hpcprof-mpi`, which combines distributed-memory parallelism and multithreading across multiple Aurora compute nodes:
```bash
mpiexec -n 4 --ppn 1 --depth=102 --cpu-bind=depth hpcprof-mpi <path>
```

This runs one `hpcprof-mpi` rank on each of four nodes, either in a separate 4-node job or on four of the nodes in the 32-node job above, and each rank uses the 102 physical cores per node available to jobs (cores 0 and 52 are reserved for the system; see [MPI rank and thread binding](../running-jobs-aurora.md#mpi-rank-and-thread-binding-to-cores-and-gpus)). The job that runs `hpcprof-mpi` doesn't need as many nodes as the `hpcrun` run: in the example below, a 1-node job analyzes measurements from a 16-node run.

In both commands, `<path>` is the measurement directory, as for `hpcstruct`.

### HPCViewer: graphical user interface for interactive examination of performance databases 

#### Install HPCViewer on your local system

Download and install the appropriate version for your local system from [HPCViewer Download Page](https://gitlab.com/hpctoolkit/hpcviewer/-/releases/2026.1.1) : macOS (Apple Silicon, Intel), Windows, Linux

/// note
Release 2026.1.1 is compatible with HPCServer on Aurora
///

#### Configure HPCViewer Remote Access to Aurora
* Run HPCViewer
* From the file menu, select "Open remote database"
* Fill in the "Hostname/IP address": aurora.alcf.anl.gov
* Fill in your "Username" on Aurora
* Fill in the "Remote installation directory": `/soft/perftools/hpctoolkit/hpcserver/default`
* Select the authentication method: “Use password”
* Click “OK”
* Authenticate using your token 
* Navigate to a database with the "Remote database browser"

![HPCViewer configuration](images/hpctoolkit-hpcviewer-1.png "HPCViewer configuration")

## Example

### CPU and GPU tracing for `kynema-sgf` on Aurora

This example profiles [Kynema-SGF](https://github.com/kynema/kynema-sgf) (formerly AMR-Wind), an incompressible flow solver for wind turbine and wind farm simulations built on the AMReX adaptive-mesh library. It is part of the [Kynema](https://kynema.github.io/) suite (formerly ExaWind), and SGF stands for structured-grid fluid dynamics. The run is an atmospheric boundary layer (ABL) simulation on 16 Aurora nodes, with 12 MPI ranks per node, one per GPU tile. `hpcrun` samples CPU time (`-e CPUTIME`) and traces GPU operations through Level Zero at high resolution (`-e gpu=level0 -tt`). The steps below record the measurements, analyze them with `hpcstruct` and `hpcprof`, and open the resulting database in HPCViewer. The [`iprof`](iprof.md) and [`unitrace`](unitrace.md) pages profile the same application under its former name. It illustrates the workflow on a real application rather than a step-by-step exercise; substitute your own application and input.

#### Running `kynema_sgf` with `hpcrun` on 16 nodes
The job script for the 16-node run contains these commands:
```bash
module use /soft/modulefiles && module load hpctoolkit/modulepath && module load hpctoolkit
mpiexec -n 192 --ppn 12 gpu_tile_compact.sh hpcrun -e CPUTIME -e gpu=level0 -tt ./kynema_sgf ./inputs/abl_godunov_N0016_15min_v4.inp
```
The run writes its measurements to `hpctoolkit-kynema_sgf-measurements-9160851.aurora`.

#### Analyzing the measurements on 1 node
Analysis needs fewer nodes than the run, so a separate 1-node job script processes the measurements:
```bash
module use /soft/modulefiles && module load hpctoolkit/modulepath && module load hpctoolkit
hpcstruct --gpucfg yes hpctoolkit-kynema_sgf-measurements-9160851.aurora
```

``` { .output .no-copy }
ADVICE: See the usage message for how to use a structure cache to accelerate analysis of CPU and GPU binaries

INFO: Using up to 52 threads (half of 104 cpuset threads) to analyze binaries in a measurement directory
INFO: Thread allocation is proportional to binary analysis cost; binaries are analyzed largest-first

INFO: identifying load modules that need binary analysis
INFO: modules NOT analyzed
/opt/aurora/26.181.0/spack/unified/1.1.1/install/linux-x86_64/mpich-5.0.0.aurora_test.51a9474-2bfo3u6/lib/libmpi.so.12.5.0

 begin analysis of CPU binary libmkl_core.so.3 (text_size = 66265012, preferred threads = 52, threads = 52)
   end analysis of CPU binary libmkl_core.so.3 (Cache disabled by user)
 begin analysis of CPU binary libigc.so.2.11.43+0 (text_size = 49488475, preferred threads = 47, threads = 47)
 begin analysis of CPU binary libsycl.so.9.0.0 (text_size = 2963078, preferred threads = 2, threads = 2)
 begin analysis of GPU binary aa32fa42b7f016fb7e2ec9a03ba85dc5.gpubin [gpucfg=yes] (text_size = 44672, preferred threads = 1, threads = 1)
 begin analysis of GPU binary a9803d32ea7cc056fed52e7af4ce5611.gpubin [gpucfg=yes] (text_size = 8576, preferred threads = 1, threads = 1)
 begin analysis of GPU binary aa3a4c31cf9152ec4e790f72abdf0d71.gpubin [gpucfg=yes] (text_size = 13504, preferred threads = 1, threads = 1)
   end analysis of GPU binary a9803d32ea7cc056fed52e7af4ce5611.gpubin [gpucfg=yes] (Cache disabled by user)
 ... 
   end analysis of CPU binary libmkl_intel_lp64.so.3 (Cache disabled by user)
   end analysis of CPU binary libur_loader.so.0.12.0 (Cache disabled by user)
   end analysis of CPU binary kynema_sgf (Cache disabled by user)
   end analysis of CPU binary libur_adapter_level_zero_v2.so.0.12.0 (Cache disabled by user)
   end analysis of CPU binary libur_adapter_level_zero.so.0.12.0 (Cache disabled by user)
```

```bash
hpcprof hpctoolkit-kynema_sgf-measurements-9160851.aurora
```

``` { .output .no-copy }
INFO: Writing analysis results to default database hpctoolkit-kynema_sgf-measurements-9160851.aurora-database/
WARNING: Skipping DWARF for /opt/aurora/26.181.0/spack/unified/1.1.1/install/linux-x86_64/mpich-5.0.0.aurora_test.51a9474-2bfo3u6/lib/libmpi.so.12.5.0, over threshold (124940360 > 104857600)
WARNING: One or more traces are extremely disordered; sorting activities in affected traces to compensate.
  See INFO messages (-vv or higher) to list affected traces.
```

#### Analyzing the database using HPCViewer remote access

* Open `hpctoolkit-kynema_sgf-measurements-9160851.aurora-database` in HPCViewer through remote access:

    ![HPCToolkit example 1 - remote access](images/hpctoolkit-example-1.png "HPCToolkit example 1 - remote access")

* The profiling view:

    ![HPCToolkit example 2 - profiling view](images/hpctoolkit-example-2.png "HPCToolkit example 2 - profiling view")

* The tracing view:

    ![HPCToolkit example 3 - tracing view](images/hpctoolkit-example-3.png "HPCToolkit example 3 - tracing view")

    To show only the GPU streams, use the filter to uncheck all streams, then check the GPU streams:

    ![HPCToolkit example 4 - filtering GPU stream](images/hpctoolkit-example-4.png "HPCToolkit example 4 - filtering GPU stream")

    The tracing view then shows only the GPU streams:

    ![HPCToolkit example 5 - tracing GPU stream](images/hpctoolkit-example-5.png "HPCToolkit example 5 - tracing GPU stream")

## Known issues and workarounds

* Why can't I see my source code?
    * To relate performance measurements to your source code, compile your application with `-g`, or with the lighter `-fdebug-info-for-profiling -gline-tables-only`, in addition to your optimization flags. Without this debug information, no tool can attribute performance to anything finer than whole procedures.
    * For example, if you build with CMake, use the `RelWithDebInfo` build type rather than `Release`.

## References

* [HPCToolkit User Manual](https://hpctoolkit.gitlab.io/hpctoolkit)
* [HPCToolkit Cheat Sheet](https://gitlab.com/hpctoolkit/hpctoolkit/-/wikis/HPCToolkit-cheat-sheet)
* [HPCToolkit at 2026 ALCF INCITE GPU Hackathon](https://www.alcf.anl.gov/sites/default/files/2026-12/HPCToolkit-ANL-GPU-Hackathon-2026-04.pdf)
* [HPCToolkit at 2025 ALCF Hands-on HPC workshop](https://www.alcf.anl.gov/sites/default/files/2025-11/HPCToolkit-ANL-2025-10.pdf)
