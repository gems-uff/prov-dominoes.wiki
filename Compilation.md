# Compilation for other environments

## Requeriments
We assume you have [Java SE Development Kit 8](https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html) and [Apache Maven 3.6+](https://maven.apache.org/download.cgi) installed.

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

**If GPU is available and you intend to use it, you will need to install the [CUDA Runtime Library 10.1 Update 1](https://developer.nvidia.com/cuda-10.1-download-archive-update1). By default, the PROV-CUDA module is compiled for Windows x64. For compiling the cuda sources for other architectures please refer to the [makefile](https://github.com/gems-uff/prov-dominoes/blob/master/prov-cuda/src/cuda/makefile), before reproducing steps 4 and 5.**