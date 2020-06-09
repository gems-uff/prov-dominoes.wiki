# Compilation for other environments

To compile Prov-Dominoes, it is necessary:
- Install [PROV-Matrix](https://github.com/gems-uff/prov-matrix) maven module; and
- Compile and install de PROV-CUDA module, available in the [prov-cuda](https://github.com/gems-uff/prov-dominoes/tree/master/prov-cuda) directory.

The PROV-CUDA module has a precompiled CUDA library for windows x64. For compiling library for other architectures please refer to the [makefile](https://github.com/gems-uff/prov-dominoes/blob/master/prov-cuda/src/cuda/makefile).