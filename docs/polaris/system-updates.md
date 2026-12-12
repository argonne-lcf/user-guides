---
tags:
  - System Updates
keywords:
  - what changed
  - release notes
  - changelog
---

# Polaris System Updates

<!-- ## 2026-MM-DD: `conda/2026-10-01` becomes the default module -->

<!-- `conda/2026-10-01` is now the default module loaded by `module load conda` on Polaris. The previous default, `conda/2025-09-25`, remains available via `module load conda/2025-09-25`. The old module may be removed entirely in the future (advance notice will be given). Virtual environments created on top of `conda/2025-09-25` should be recreated with the new module. -->

## 2026-09-24: New `conda/2026-10-01` module available

Following the system upgrade in August 2026, the new `conda/2026-10-01` module is now available to users on Polaris. It is recommended that all users of `conda/2025-09-25` test their workflows with the new module now. While `conda/2025-09-25` remains the default if `module load conda` is used, the default will change in a few weeks.

The new module is built from source for PE 26.03 and the CUDA 13.0 driver, and updates the following major libraries and package versions:

- Python 3.13
- PyTorch 2.14
- TensorFlow 2.21.0
- JAX 0.11.1
- vLLM 0.29.0
- DeepSpeed 0.19.7
- TransformerEngine 2.19
- CUDA 13.0.3
- cuDNN 9.26.0
- NCCL 2.30.7
- cuSPARSELt 0.9.1.1
- TensorRT 10.16.1

Some highlights of changes relative to `conda/2025-09-25`:

- FlashInfer, mamba-ssm, flash-attention, megatron-core, verl, and ezpz updated to current releases
- `globus-compute-endpoint` and `parsl` versions match the ALCF-managed Globus Compute endpoints on Polaris
- SGLang, xformers, onnx-tf, tensorflow-probability, and falkon are no longer included
- `torch_scatter` and `torch_sparse` are discontinued upstream; PyTorch Geometric is provided with `pyg_lib` only

/// note | Updates to older conda modules

`conda/2025-09-25` and `conda/2025-09-28` have been updated to run on the upgraded system software. Users who encountered library-loading or MPI errors with these modules since August 19 should try again. Conda modules older than `conda/2025-09-25`, including `conda/2024-04-29`, are incompatible with the upgraded system and have been removed.
///

## 2026-08-19; HPCM, PE, NVIDIA driver updates
Polaris and Eagle to be upgraded between Aug 17 - Aug 19, 2026.

- Upgrade to SLES 15 SP7
- Upgrade to HPE PE 26.03
- Upgrade to NVIDIA driver/cuda
  - NVIDIA driver 580.65.06, CUDA 13.0
  - NVIDIAN hpc_sdk 25.9 CUDA Version: 13.0
- Upgrade to Slingshot Host stack to 14.0.1

## 2026-01-07: NVIDIA driver, SHS 13.0.0, and DKMS migration

Polaris and Eagle were upgraded between Jan 5 - Jan 7, 2026.

- Update NVIDIA driver version (570.124.06) (CUDA driver API 12.8)
- Default base nvidia-hpc_sdk is now at 25.5 (CUDA toolkit 12.9)
- Upgrade Slingshot Host Software (SHS) to 13.0.0
- Upgraded PALS and the user services stack (USS)
- Minor OS security patch updates
- Support Edge Services Nodes (ESN) and Service Nodes (SN), which replace the Access and Management Nodes (AMN)
- Change to how add-in kernel modules are handled. Migrated from kmod/static kernel modules to Dynamic Kernel Module Support (DKMS), impacting:
  - Lustre
  - NVIDIA (Driver, gdrcopy)
  - SHS (kfabric, kdreg2, cxi driver, sl-driver)

Eagle:

- Network Element Operating System (NEO) upgraded to 7.2-021, including software updates and hardware firmware updates

/// danger | cgroups PID limit on login nodes

The limit is now 128 tasks (i.e., both processes and threads) per-user (across all active sessions). It will be doubled to 256 tasks in the next planned maintenance. `cat /sys/fs/cgroup/users/<username>/pids.max` returns the current limit. When a user reaches `pids.max`, the kernel rejects creation of new tasks. Existing tasks are not killed, but attempts to create additional processes or threads will fail. Typical symptoms include: application hangs or stalled launches, errors such as `pthread_create failed` or `fork: Resource temporarily unavailable`, and other unpredictable failures in software that relies on background threads.

Process and thread-heavy workload should be performed on the compute nodes, when possible. Be sure to limit parallelism of compilation on login nodes, for example via `make -j [jobs]`. Remote GUI editors like VS Code are especially susceptible to hitting this limit when multiple extensions are installed and/or AI-enabled features are employed.

A user can query their current usage PID via `cat /sys/fs/cgroup/users/<username>/pids.current`.
The number of times the limit has been exceeded is given in `cat /sys/fs/cgroup/users/<username>/pids.events`.
///

## 2025-10-24: `conda/2025-09-25` becomes the default module

`conda/2025-09-25` is now the default module loaded by `module load conda` on Polaris. The previous default, `conda/2024-04-29`, remains available for now. The old module may be removed entirely in the future (advanced notice will be given).

## 2025-10-10: New `conda/2025-09-25` module available

Following the system HPCM upgrade in August, the new `conda/2025-09-25` module is now available to users on Polaris; it is recommended that all users of the previous `conda/2024-04-29` module switch as soon as possible. While the old module remains the default if `module load conda` is used, the default will change in two weeks. The old module may be removed entirely in the future (advanced notice will be given).

The new module restores functionality broken by the system upgrade and updates the following major libraries and package versions:

- PyTorch 2.8
- TensorFlow pre-release 2.21.0
- DeepSpeed 0.17.6
- CUDA 12.9.1
- cuDNN 9.13.0
- NCCL 2.28.3
- cuSPARSELt 0.8.1.1
- NVSHMEM 3.3.9

Some highlights of changes relative to previous versions of this module:

- Miniforge (conda-forge, libmamba/mamba) replaces Miniconda
- Horovod is no longer included in the base environment
- vLLM, verl, mamba-ssm, megatron-core, SGLang, uv, FlashInfer, and other packages added
- Improved PyTorch compatibility with mpi4py and Cray MPICH

<!-- This note names Anaconda to warn against it, which the conda/Miniforge swap rule doesn't allow for. -->
<!-- vale off -->

/// note

The Anaconda defaults channel has been removed from the package manager’s list of channels. No packages in the base environment come from the defaults channel. We recommend that users avoid both re-adding defaults and installing any packages from the Anaconda distribution due to a change in their licensing model.
///

<!-- vale on -->

## 2025-08-29: HPCM upgrade to SUSE 15 SP6

Polaris HPCM upgrade involves the following key version software changes:

- SUSE 15 SP6 (a major kernel change)
- Slingshot Host Software (SHS) 12.0.0, with improvements to handling NVIDIA/NCCL/etc and updates to libfabric
- Update NVIDIA driver version (565.57.01) (CUDA driver API 12.7)
- Default base nvidia-hpc_sdk is now at 24.11 (CUDA toolkit 12.6)
- Updated Cray Programming Environment (PE) release 25.03, includes support for older releases of 23.12, 24.03, 24.07, 24.11
- Lustre updated to B21
- USS 1.3.1 / PALS updates to 1.6.1
- PBS update to 2025.2.0

/// warning | Recompile recommended

The upgrades to the OS, libfabric, and CUDA drivers represent major changes and may break compatibility with older versions. Users are strongly encouraged to recompile code to avoid issues.
///

## 2024-09-09: XALT enabled

### XALT
The XALT library tracking software has been enabled for all Polaris users. More information can be found on the [XALT](./applications-and-libraries/libraries/xalt.md) page.

## 2024-04-22: HPCM 1.10 upgrade

The management software on Polaris has been upgraded to HPCM 1.10. The following version changes are in place with the upgrade to HPCM 1.10:

- HPE Cray Programming Environment (CPE) 23.12
- Slingshot Fabric Manager 2.1.2
    <!-- "Fabric Manager" is inferred, not stated in the original notes, which read only
         "Slingshot version 2.1.2". Reasoning: a 2.x number cannot be Slingshot Host
         Software, which runs 11.x-14.x on our systems; HPE ships the fabric side and the
         host side as separately versioned products. The 2.x train is the fabric one, and
         the Aurora page logs "Slingshot Fabric Manager update to 2.3.1" for 2025-10-27,
         which is consistent with 2.1.2 here in April 2024. Exact version unverified
         against HPE release notes (support-portal gated) -- confirm against the April
         2024 upgrade records if the distinction ever matters. -->

- NVIDIA SDK 23.9
- NVIDIA driver version 535.154.05
- CUDA 12.2
- SUSE 15 SP5

### Releasing Jobs

Jobs that were queued before the upgrade have been restored to the appropriate queues but are placed on user hold. Jobs are not expected to complete successfully due to the changes made to the system and software environments resulting from the upgrade. We recommend you review your jobs and either release the hold (`qrls <jobid>`) or delete it (`qdel <jobid>`) and resubmit as appropriate.

- Users need to rebuild for the new PE environment and major OS upgrade. Existing binaries are unlikely to run successfully.
- We have held all jobs submitted prior to the upgrade as a user hold. Users may release their existing jobs with `qrls` to run after they have rebuilt their binaries.
- PBS does cache the job execution script. If a change to the script is required due to a path changing post-rebuild, the job will have to be resubmitted.
- All application binaries should be rebuilt prior to further job submissions.

### Re-building User Codes

Many user codes will need to be re-built and/or re-linked against the newer version of the programming environment (23.12) and Spack-provided dependencies.

### Changes to the User Software Environment

In addition to the system upgrades, several changes have been made to the user software environment which may impact user workflows.

#### Older PE Versions Removed

Older versions of the Cray PE (older than 23.12) are deprecated as they are incompatible with the upgraded system stack and are no longer available for use.

#### Datascience conda Module Updates

We have updated the datascience conda module and built various packages and libraries with CUDA 12.4.1 to be compatible with the new Polaris NVIDIA GPU hardware driver (CUDA 12.2) and to use the latest MPI, NCCL, cuDNN, TensorRT, etc. libraries. PyTorch 2.3.0 and TensorFlow 2.16.1 are now available as part of this module.

To use the new environment, type:
```bash linenums="1"
module use /soft/modulefiles
module load conda; conda activate
```

#### `/soft` Refresh and Default `$MODULEPATH` Change

Due to the new system software stack, `/soft` has been purged to allow for software to be rebuilt. In addition, `/soft/modulefiles` is no longer in the default `$MODULEPATH`. To access modules installed in `/soft`, users should run `module use /soft/modulefiles`.

Adding `module use /soft/modulefiles` to your profile should approximate the old behavior.

#### Modules Removed

The following modules have been removed:

```output
   aocl/3.2.0                                                        hpctoolkit/2022.07.27
   aocl/4.0                                                   (D)    hpctoolkit/2023.03.27                                                    (D)
   ascent/develop/2024-01-08-492f9b0                                 imagemagick/imagemagick-7.1.1-11
   boost/1.80.0                                                      kokkos/kokkos-3.6.01
   boost/1.81.0                                               (D)    kokkos/3.7.00-cuda
   cabana/cabana-20220723                                            kokkos/3.7.00-sycl
   cabana/PrgEnv-gnu/8.3.3/gnu/11.2.0/cuda_cudatoolkit_11.8.0 (D)    kokkos/3.7.01-cuda
   cmake/3.23.2                                                      kokkos/4.2.00/shared/PrgEnv-gnu/8.3.3/gnu/11.2.0/cuda_cudatoolkit_11.8.0 (D)
   conda/2022-07-19                                                  llvm/release-15.0.0
   conda/2022-09-08-hvd-nccl                                         llvm/release-16.0.0
   conda/2022-09-08                                                  magma/2.6.2
   conda/2023-01-10-unstable                                         magma/2.7.0                                                              (D)
   conda/2023-10-04-openmpi                                          mpiwrappers/cray-mpich-oneapi                                            (D)
   conda/2023-10-04                                           (D)    oneapi/release/2023.2.1
   cudatoolkit-standalone/11.2.2                                     oneapi/release/2024.0
   cudatoolkit-standalone/11.4.4                                     oneapi/upstream
   cudatoolkit-standalone/11.6.2                                     paraview/paraview-5.11.1-mesa
   cudatoolkit-standalone/11.7.1                                     paraview/paraview-5.11.2-EGL-test
   cudatoolkit-standalone/12.0.0                                     paraview/paraview-5.11.2-mesa
   e4s/22.05/mvapich2                                                paraview/paraview-5.12.0-RC1-mesa
   e4s/22.05/PrgEnv-gnu                                       (D)    paraview/paraview-5.12.0-mesa                                            (D)
   e4s/22.08/mvapich2                                                singularity/3.8.7
   e4s/22.08/PrgEnv-gnu                                       (D)    tau/2.31.1
   ffmpeg/ffmpeg-6.0                                                 tau/2.32
   forge/23.0.4                                                      tau/2.33.1                                                               (D)
   ginkgo/mpi/20230314/ginkgo                                        visit/visit
   ginkgo/20230314/ginkgo                                     (D)    vmd/vmd-1.9.4a55
   gnu-parallel/2021-09-22                                           xalt/3.0.1-202308151751
   gsl/2.7                                                           xalt/3.0.1-202308261842                                                  (D)
```

#### Modules Added

The following modules have been added:

```output
   cabana/dev-9a1ad605/kokv/4.2.01/PrgEnv-gnu/8.5.0/gnu/12.3/cuda_cudatoolkit_12.2.91
   cuda-PrgEnv-nvidia/12.2.91
   cudatoolkit-standalone/12.2.2                                                      (D)
   cudatoolkit-standalone/12.3.2
   cudatoolkit-standalone/12.4.0
   cudnn/9.0.0
   forge/23.1.2
   kokkos/4.2.01/shared/PrgEnv-gnu/8.5.0/gnu/12.3/cuda_cudatoolkit_12.2.91
   spack-pe-base/0.6.1
   spack-pe-gnu/0.6.1
```

Note that `spack-pe-base` and `spack-pe-gnu` are metamodules which contain further software offerings. See the [Spack](#spack) section below for details.

### Spack

We have newly installed Spack deployments in `/soft`. Spack is an HPC-oriented package manager which ALCF uses to install software for the user environment. However, no knowledge of Spack is necessary to use these software offerings. All ALCF-managed software is accessible to users via modules.

The base suite of software tools and libraries can be accessed by loading the `spack-pe-base` module. This adds a path to `$MODULEPATH` which contains numerous modules.

For example, to load `cmake` starting from the default environment, a user should run the following commands:
```bash linenums="1"
module use /soft/modulefiles
module load spack-pe-base
module load cmake
```
Other modules in `spack-pe-base` can be browsed by running `module avail` or `module --show-hidden avail`. The latter shows hidden modules which are installed as dependencies of the un-hidden modules.

In addition to the base stack, a suite of higher-level libraries are installed in the `spack-pe-gnu` module. These are built with and are dependent on `PrgEnv-gnu`. A `PrgEnv-nvidia`-compatible stack will be available in the future.

Note that not all software is installed through Spack; many applications and libraries are installed as standalone packages in `/soft`. Users are encouraged to browse the available modules with `module avail` to see what software is installed on the system.

### ParaView and VisIt
The ParaView module has been updated. For more information, see [ParaView Documentation](./visualization/paraview.md) and [ParaView Manual Launch](./visualization/paraview-manual-launch.md).

The VisIt module is in the process of being updated.

### Changes to Memory Limits on Login Nodes

Memory limits were lowered on the login nodes due to resource contention to 8GB of memory and 8 cores per user. This might result in error messages indicating abnormal process termination for user processes run on logins.

Examples of the error messages people might see are:

- `nvcc error   : 'cudafe++' died due to signal 9 (Kill signal)`
- `g++-12: fatal error: Killed signal terminated program cc1plus`

These errors are likely due to exhausting the per-user resources on a login node as each user is allocated 8 cores and 8GB memory. To avoid this, you can either:

- Reduce the parallelism of your compile, such as using `-j` or `-j4` flags
- Request a debug node and run your compile there where you will have the full resources of the node at your disposal
