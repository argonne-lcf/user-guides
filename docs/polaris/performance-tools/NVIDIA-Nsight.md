---
last_verified: 2026-12-09
keywords:
  - nsys
  - ncu
  - nsight systems
  - nsight compute
  - nvidia profiler
---

# NVIDIA Nsight tools

## References
- [NVIDIA Nsight Systems Documentation](https://docs.nvidia.com/nsight-systems/UserGuide/index.html)
- [NVIDIA Nsight Compute Documentation](https://docs.nvidia.com/nsight-compute/NsightCompute/index.html)

## Introduction
NVIDIA® Nsight™ Systems provides developers a system-wide visualization of an applications performance. Developers can optimize bottlenecks to scale efficiently across any number or size of CPUs and GPUs on Polaris. For further optimizations to compute kernels developers should use Nsight Compute.

The NVIDIA Nsight Compute is an interactive kernel profiler for CUDA applications. It provides detailed performance metrics and API debugging via a user interface and command line tool.

In addition, the baseline feature of this tool allows users to compare results within the tool. NVIDIA Nsight Compute provides a customizable and data-driven user interface,  metric collection, and can be extended with analysis scripts for post-processing results.

## Step-by-step guide
### Common part on Polaris
Build your application for Polaris, and then submit your job script to Polaris or start an interactive job mode on Polaris as follows:
```bash
qsub -I -l select=1 -l walltime=1:00:00 -l filesystems=home:eagle -q debug -A <project>
```

Check the loaded modules and the tool versions:

```bash
module li
nsys --version
ncu --version
```

``` { .output .no-copy }
Currently Loaded Modules:
  1) libfabric/2.3.1          8) cray-pals/1.8.0
  2) craype-network-ofi       9) cray-libpals/1.8.0
  3) perftools-base/26.03.0  10) cray-pmi/6.1.17
  4) nvidia/25.9             11) craype-x86-milan
  5) craype/2.7.36           12) darshan/3.5.0
  6) cray-mpich/9.1.0        13) xalt/3.2.1-1-g67d304d4-202511121555
  7) cray-libsci/26.03.0     14) PrgEnv-nvidia/8.7.0

NVIDIA Nsight Systems version 2025.5.1.121-255136380782v0

NVIDIA (R) Nsight Compute Command Line Profiler
Copyright (c) 2018-2025 NVIDIA Corporation
Version 2025.3.0.0 (build 36273991) (public-release)
```

### Nsight Systems
Run your application with Nsight Systems as follows, replacing `./app` with your application and `report` with a name for the output files:
```bash
nsys profile -o report --stats=true ./app
```

This writes `report.nsys-rep`, and with `--stats=true`, also `report.sqlite`.

Run your application on multiple nodes (e.g., 2 nodes) with Nsight Systems as follows:
```bash
mpirun -n 8 --ppn 4 --no-transfer --env TMPDIR=$HOME/ nsys profile -o report_%q{PMI_RANK} --stats=true ./app
```

This writes one report per MPI rank, `report_0.nsys-rep` through `report_7.nsys-rep`. The `--no-transfer` option is required: by default, `mpirun` copies the executable it launches (here `nsys`) to each node, and the copy fails with "unable to find any RC file".

### Nsight Compute
Run your application with Nsight Compute, replacing `my_kernel` with the name of the kernel to profile:
```bash
ncu --set detailed -k my_kernel -o report ./app
```

Remark: Without -o option, Nsight Compute provides performance data as a standard output

### Post-processing the profiled data
#### Post-processing via CLI
```bash
nsys stats --force-export=true report.nsys-rep
ncu -i report.ncu-rep
```

`--force-export=true` regenerates `report.sqlite`; without it, `nsys stats` stops with a warning if `nsys profile --stats=true` already wrote that file.

#### Post-processing on your local system via GUI
* Install NVIDIA Nsight Systems and NVIDIA Nsight Compute after downloading both of them from the  [NVIDIA Developer Zone](https://developer.nvidia.com/).
Remark: Local client version should be the same as or newer than NVIDIA Nsight tools on Polaris.

* Download nsys output files (i.e., ending with `.nsys-rep` and `.sqlite`) to your local system, and then open them with NVIDIA Nsight Systems on your local system.
* Download ncu output files (i.e., ending with `.ncu-rep`) to your local system, and then open them with NVIDIA Nsight Compute on your local system.

### More options for performance analysis with Nsight Systems and Nsight Compute
```bash
nsys --help
ncu --help
```

## A quick example

### Nsight Systems
#### Running a stream benchmark with Nsight Systems
From the BabelStream directory, after building its CUDA version as `cuda-stream`:

```bash
nsys profile -o report-nsys-babelstream --stats=true ./cuda-stream
```

``` { .output .no-copy }
BabelStream
Version: 5.0
Implementation: CUDA
Running  Classic kernels 100 times in  Classic order
Number of elements: 33554432
Precision: double
Array size: 268.4 MB
Total size: 805.3 MB
Using CUDA device NVIDIA A100-SXM4-40GB
Driver: 13000
Memory: DEFAULT
Function    MB/s        Min (sec)   Max         Average
Copy        1366615.787 0.00039     0.00040     0.00039
Mul         1334387.791 0.00040     0.00041     0.00040
Add         1362411.359 0.00059     0.00060     0.00059
Triad       1370263.106 0.00059     0.00060     0.00059
Dot         1353018.339 0.00040     0.00040     0.00040
Collecting data...
Generating '/var/tmp/pbs.<jobid>.polaris-pbs-01.hsn.cm.polaris.alcf.anl.gov/nsys-report-20c8.qdstrm'

SKIPPED: /home/<username>/BabelStream/report-nsys-babelstream.sqlite does not contain NV Tools Extension (NVTX) data.
[3/8] Executing 'nvtx_sum' stats report
[4/8] Executing 'osrt_sum' stats report

 ...

[5/8] Executing 'cuda_api_sum' stats report

 Time (%)  Total Time (ns)  Num Calls    Avg (ns)      Med (ns)     Min (ns)    Max (ns)   StdDev (ns)               Name
 --------  ---------------  ---------  ------------  ------------  ----------  ----------  -----------  ------------------------------
     75.0      236,997,308        503     471,167.6     400,180.0       2,585     589,967     95,791.8  cudaDeviceSynchronize
     23.5       74,270,218          3  24,756,739.3  20,632,784.0  20,546,052  33,091,382  7,218,142.6  cudaMemcpy
      0.6        1,784,552        502       3,554.9       2,956.0       2,685     151,514      6,797.5  cudaLaunchKernel
      0.4        1,155,287          1   1,155,287.0   1,155,287.0   1,155,287   1,155,287          0.0  cudaHostAlloc
      0.2          725,220          3     241,740.0     237,385.0     223,920     263,915     20,350.0  cudaFree
      0.2          630,784          1     630,784.0     630,784.0     630,784     630,784          0.0  cudaFreeHost
      0.1          402,395          3     134,131.7     132,158.0     119,314     150,923     15,896.7  cudaMalloc
      0.1          181,701          1     181,701.0     181,701.0     181,701     181,701          0.0  cuLibraryLoadData
      0.0           53,422        502         106.4          91.0          80       4,949        217.0  cuKernelGetName
      0.0            1,745          6         290.8         296.0         220         361         60.9  cuLibraryGetKernel
      0.0              781          1         781.0         781.0         781         781          0.0  cuModuleGetLoadingMode
      0.0              471          2         235.5         235.5         130         341        149.2  cudaGetDeviceProperties_v12000

[6/8] Executing 'cuda_gpu_kern_sum' stats report

 Time (%)  Total Time (ns)  Instances  Avg (ns)   Med (ns)   Min (ns)  Max (ns)  StdDev (ns)                                   Name
 --------  ---------------  ---------  ---------  ---------  --------  --------  -----------  ----------------------------------------------------------------------
     24.9       58,238,957        100  582,389.6  582,364.0   581,372   583,516        468.9  void add_kernel<double>(const T1 *, const T1 *, T1 *, unsigned long)
     24.7       57,876,943        100  578,769.4  578,748.0   577,884   580,124        410.0  void triad_kernel<double>(T1 *, const T1 *, const T1 *, unsigned long)
     16.8       39,421,005        100  394,210.0  394,237.5   392,349   395,677        648.7  void mul_kernel<double>(T1 *, const T1 *, unsigned long)
     16.7       38,982,543        100  389,825.4  389,709.5   386,589   394,397      1,693.7  void dot_kernel<double>(const T1 *, const T1 *, T1 *, unsigned long)
     16.4       38,490,746        100  384,907.5  384,637.5   383,421   396,702      1,339.1  void copy_kernel<double>(const T1 *, T1 *, unsigned long)
      0.4        1,042,489          2  521,244.5  521,244.5   520,669   521,820        813.9  void init_kernel<double>(T1 *, T1 *, T1 *, T1, T1, T1, unsigned long)

[7/8] Executing 'cuda_gpu_mem_time_sum' stats report

 Time (%)  Total Time (ns)  Count    Avg (ns)      Med (ns)     Min (ns)    Max (ns)   StdDev (ns)           Operation
 --------  ---------------  -----  ------------  ------------  ----------  ----------  -----------  ----------------------------
    100.0       73,943,775      3  24,647,925.0  20,502,290.0  20,444,370  32,997,115  7,230,668.6  [CUDA memcpy Device-to-Host]

[8/8] Executing 'cuda_gpu_mem_size_sum' stats report

 Total (MB)  Count  Avg (MB)  Med (MB)  Min (MB)  Max (MB)  StdDev (MB)           Operation
 ----------  -----  --------  --------  --------  --------  -----------  ----------------------------
    805.306      3   268.435   268.435   268.435   268.435        0.000  [CUDA memcpy Device-to-Host]

Generated:
	/home/<username>/BabelStream/report-nsys-babelstream.nsys-rep
	/home/<username>/BabelStream/report-nsys-babelstream.sqlite
```

#### Reviewing the Nsight Systems data via GUI
![Nsight Systems timeline of the BabelStream run on an A100, showing each CUDA kernel's share of GPU time and a table of kernel launches](Images/JK_Nsys_plot01.png)


### Nsight Compute
#### Running a stream benchmark with Nsight Compute for `triad_kernel`
```bash
ncu --set detailed -k triad_kernel -o report-ncu-triad-babelstream ./cuda-stream
```

``` { .output .no-copy }
BabelStream
Version: 5.0
Implementation: CUDA
Running  Classic kernels 100 times in  Classic order
Number of elements: 33554432
Precision: double
Array size: 268.4 MB
Total size: 805.3 MB
==PROF== Connected to process 1243345 (/home/<username>/BabelStream/cuda-stream)
Using CUDA device NVIDIA A100-SXM4-40GB
Driver: 13000
Memory: DEFAULT
==PROF== Profiling "triad_kernel": 0%....50%....100% - 18 passes
==PROF== Profiling "triad_kernel": 0%....50%....100% - 18 passes
==PROF== Profiling "triad_kernel": 0%....50%....100% - 18 passes
...
Function    MB/s        Min (sec)   Max         Average
Copy        1228650.018 0.00044     0.00055     0.00047
Mul         1198881.025 0.00045     0.00056     0.00049
Add         1245730.731 0.00065     0.00068     0.00066
Triad       674.171     1.19451     1.26594     1.20977
Dot         950634.638  0.00056     0.00067     0.00062
==PROF== Disconnected from process 1243345
==PROF== Report: /home/<username>/BabelStream/report-ncu-triad-babelstream.ncu-rep
```

#### Reviewing the Nsight Compute data via GUI
![Nsight Compute Details page for the triad kernel, showing throughput, compute, memory, and scheduler statistics](Images/JK_Ncu_Plots_Details.png)
![Nsight Compute GPU Speed Of Light section for the triad kernel: about 90% memory throughput and 6% compute throughput](Images/JK_Ncu_Plots_SOL.png)
![Nsight Compute floating-point roofline chart for the triad kernel, with the kernel on the memory-bound slope](Images/JK_Ncu_Plots_Roofline.png)
![Nsight Compute Source page for the triad kernel, showing its SASS instructions with per-instruction sampling counts](Images/JK_Ncu_Plots_sources.png)
