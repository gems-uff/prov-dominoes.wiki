# Compilation for other environments

## Requeriments
We assume you have JDK 1.8 and Maven installed.

## Compiling for Windows 64-bits...

1. Clone prov-matrix:
```
~$ git clone https://github.com/gems-uff/prov-matrix.git
```
2. Compile and install the prov-matrix module:
```
~$ cd prov-matrix
~$ mvn clean install
```
3. Clone prov-dominoes:
```
~$ cd ..
~$ git clone https://github.com/gems-uff/prov-dominoes.git
```
4. Install prov-cuda module:
```
~$ cd prov-dominoes\prov-cuda
~$ mvn clean install
```
5. Package prov-dominoes:
```
~$ cd ..\prov-dominoes
~$ mvn clean package
```
The jar will be packaged in the target\ directory.

**The PROV-CUDA module has a precompiled CUDA library for Windows x64. For compiling library for other architectures please refer to the [makefile](https://github.com/gems-uff/prov-dominoes/blob/master/prov-cuda/src/cuda/makefile).**