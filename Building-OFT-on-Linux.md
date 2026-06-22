This document outlines the processes of building the OpenFUSIONToolkit (OFT) and its required libraries on Linux. This process should work for any modern linux distro such as Ubuntu, but if you run into issues or find improvements please report and/or contribute them.

**Note:** In the steps below the placeholder path `/path/to/oft` is used. Be sure to replace this with the _actual_ path to the OFT git repository on your system when running commands.

## Prerequisites

### Utilities and system libraries

Make sure the following utilities and system libraries are installed on your computer prior to installation of OFT or the required libraries. The command to install each item on Ubuntu is given in parentheses (note sudo privileges are generally required).

    make, cmake, m4, zlib, patch, git

### Compilers

Fortran, C, and C++ compilers are also required to build OFT. This is most easily accomplished by installing the GCC compiler suite, which is usually included on Linux. If you plan to use GCC make sure you have version 9.x (12+ recommended) or later installed.

### Python libraries

If you wish to use the Python interface (eg. TokaMaker) you also need the `NumPy`, `Matplotlib`, and `h5py` Python packages. [Jupyter](https://jupyter.org/) is also recommended for interactive usage. The packages can be installed from any suitable Python package manager (eg. `pip` or [Anaconda](https://www.anaconda.com/)).

### Install commands for common distros

_Note:_ `sudo` privileges are required.

**Ubuntu 24.04** (gcc 14.x)

    ~$ apt install cmake git zlib1g-dev m4 gcc g++ gfortran python

## Building External libraries
If you have an appropriate GCC suite available you may build all libraries associated with OFT using the included python build script (`build_libs.py`). To do this, create a directory where you would like to build the external libraries and run the following command in that directory.

    ~$ python /path/to/oft/src/utilities/build_libs.py --nthread=2 --build_umfpack=1 --build_arpack=1

**Note:** An sparse LU solver is required for many packages (eg. TokaMaker, ThinCurr, etc.), so ensure you use one of `--build_umfpack=1`, `--build_superlu=1`, or use Intel MKL, which provides the PARDISO LU solver. Additionally, ARPACK (`--build_arpack=1`) is also recommended as it is required for complete functionality of most packages.

**Suggested options for using TokaMaker**

    --nthread=2 --build_umfpack=1 --build_arpack=1

**Suggested options for ThinCurr** (if Intel oneAPI not available)

    --nthread=2 --build_umfpack=1 --build_arpack=1 --oblas_threads

**Note:** On some distributions new gcc compilers are installed with a suffix (ex. `gcc-13`). You may specify specific compilers to use through the environment variables `CC`, `CXX`, and `FC`. For example, to use the gcc compiler suite with a suffix of `-13` the following modified command can be used.

    ~$ CC=gcc-13 CXX=g++-13 FC=gfortran-13 python /path/to/oft/src/utilities/build_libs.py

### Using Intel oneAPI/MKL
If Intel oneAPI 2025+ is available, then the following configuration is recommended to use the Intel compilers and MKL library for BLAS/LAPACK. Note that the following command assumes that environment variables and paths are set as through oneAPI's module files or environment setup scripts.

    ~$ CC=icx CXX=icx FC=ifx python /path/to/oft/src/utilities/build_libs.py --nthread=2 --build_arpack=1 --use_mkl --mkl_root=$MKLROOT

## Building OFT

Following the build a CMAKE configuration script (`config_cmake.sh`) will be created containing the required library and compiler information. Copy this script to where you would like to build OFT (eg. the base directory of the git repo). Usually, edits to this script are not required, but can be made if necessary. By default the script creates build and install sub-directories in the directory where it is run, with the build type (eg. `build_release`/`install_release`). Multiple copies can be setup with different settings as long as the build and install directories are different. Once ready, run the script to configure the OFT build

    ~$ bash config_cmake.sh

Then enter the build directory and build OFT

    ~$ make -j2

Then install OFT using

    ~$ make install

**Useful CMAKE configure options:** ([Option1, Option2, ...] indicates available settings)

    -DCMAKE_BUILD_TYPE=Release           # Build type ("Debug" or "Release")
    -DCMAKE_INSTALL_PREFIX:PATH=mypath   # Path to install directory
    -DOFT_USE_OpenMP:BOOL=TRUE           # Use OpenMP parallelization? ("TRUE" or "FALSE")
    -DOFT_USE_MPI:BOOL=TRUE              # Use MPI parallelization? ("TRUE" or "FALSE")
    -DOFT_BUILD_TESTS:BOOL=FALSE         # Build CI tests? ("TRUE" or "FALSE")
    -DOFT_BUILD_EXAMPLES:BOOL=FALSE      # Build examples? ("TRUE" or "FALSE")
    -DOFT_BUILD_PYTHON:BOOL=FALSE        # Build python interface? ("TRUE" or "FALSE")
    -DOFT_COVERAGE:BOOL=FALSE            # Build with coverage information? ("TRUE" or "FALSE")
    -DOFT_BUILD_DOCS:BOOL=FALSE          # Build documentation (requires Doxygen)? ("TRUE" or "FALSE")
    -DOFT_PACKAGE_BUILD:BOOL=FALSE       # Build for binary packaging? ("TRUE" or "FALSE")
    -DOFT_PACKAGE_NIGHTLY:BOOL=TRUE      # Package build using git commit instead of version? ("TRUE" or "FALSE")
