# GNU Compilers on Polaris

The GNU compilers are available on Polaris via the `PrgEnv-gnu` and `GCC-mixed` modules. The `GCC-mixed` module can be useful when, for example, the `PrgEnv-nvidia` compilers are used to compile C/C++ MPI-enabled code and the `gfortran` compiler is needed.

The GNU compilers currently on Polaris do not support GPU code generation and thus can only be used for compiling CPU codes.

[//]: # (ToDo: This needs to be confirmed.)

The `nvhpc` and `LLVM` compilers can be used for compiling GPU-enabled applications.
