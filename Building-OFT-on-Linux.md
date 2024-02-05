This document outlines the processes of building the OpenFUSIONToolkit (OFT) and its required libraries on Linux. This process should work for any modern linux distro such as Ubuntu, but if you run into issues or find improvements please report and/or contribute them.

**Note:** In the steps below the placeholder path `/path/to/oft` is used. Be sure to replace this with the _actual_ path to the OFT git repository on your system when running commands.

## Prerequisites

### Utilities and system libraries

Make sure the following utilities and system libraries are installed on your computer prior to installation of OFT or the required libraries. The command to install each item on Ubuntu is given in parentheses (note sudo privileges are generally required).

    make, cmake, m4, zlib, patch, git

### Compilers

FORTRAN, C, and C++ compilers are also required to build OFT. This is most easily accomplished by installing the GCC compiler suite, which is usually included on Linux. If you plan to use GCC make sure you have version 4.8.x (10+ recommended) or later installed.

### Python libraries

If you wish to use the Python interface (eg. TokaMaker) you also need the `NumPy`, `Matplotlib`, `h5py`, and `triangle` Python packages. [Jupyter](https://jupyter.org/) is also recommended for interactive usage. The packages can be installed from any suitable Python package manager (eg. `pip` or [Anaconda](https://www.anaconda.com/)).

### Install commands for common distros

_Note:_ `sudo` privileges are required.

**Ubuntu 20.04** (gcc 9.x)

    ~$ apt install cmake git zlib1g-dev m4 gcc g++ gfortran python

## Building External libraries
If you have an appropriate GCC suite available you may build all libraries associated with OFT using the included python build script (`build_libs.py`). To do this, create a directory where you would like to build the external libraries and run the following command in that directory.

    ~$ python /path/to/oft/src/utilities/build_libs.py --nthread=2

**Suggested options for using TokaMaker**

    --nthread=2 --build_umfpack=1 --build_arpack=1

**Suggested options for ThinCurr** (if Intel oneAPI not available)

    --nthread=2 --build_umfpack=1 --build_arpack=1 --oblas_threads

**Note:** On some distributions new gcc compilers are installed with a suffix (ex. `gcc-13`). You may specify specific compilers to use through the environment variables `CC`, `CXX`, and `FC`. For example, to use the gcc compiler suite with a suffix of `-13` the following modified command can be used.

    ~$ CC=gcc-13 CXX=g++-13 FC=gfortran-13 python /path/to/oft/src/utilities/build_libs.py

### Using Intel oneAPI/MKL
If Intel oneAPI 2023 is available, then the following configuration is recommended to use the Intel compilers and MKL library for BLAS/LAPACK. Note that the following command assumes that environment variables and paths are set as through oneAPI's module files or environment setup scripts.

    ~$ CC=icx CXX=icx FC=ifort python /path/to/oft/src/utilities/build_libs.py --nthread=2 --build_umfpack=1 --build_arpack=1 --use_mkl --mkl_root=$MKLROOT

**Note:** Only Intel oneAPI 2023 is explicitly supported at the moment. Previous releases may work, but future releases likely will not work until support for Intel's new `ifx` Fortran compiler is completed.

## Building OFT

### Using CMAKE (preferred)

Following the build a CMAKE configuration script (`config_cmake.sh`) will be created containing the required library and compiler information. Copy this script to where you would like to build OFT (usually the base directory of the git repo). Edit the script as desired to set the install location (`CMAKE_INSTALL_PREFIX`), build type(`CMAKE_BUILD_TYPE=Debug` or `CMAKE_BUILD_TYPE=Release`), etc. Multiple copies can be setup with different settings as long as the build and install directories are different. Once ready, run the script to configure the OFT build

    ~$ bash config_cmake.sh

Then enter the build directory and build OFT

    ~$ make -j2

Then install OFT using

    ~$ make install

**Useful CMAKE configure options:** ([Option1, Option2, ...] indicates available settings)

    -DCMAKE_INSTALL_PREFIX:PATH=mypath   # Path to install directory
    -DCMAKE_BUILD_TYPE=Release           # Build type ("Debug" or "Release")
    -DOFT_USE_OpenMP:BOOL=TRUE           # Use OpenMP parallelization? ("TRUE" or "FALSE")
    -DOFT_BUILD_TESTS:BOOL=FALSE         # Build CI tests? ("TRUE" or "FALSE")
    -DOFT_BUILD_EXAMPLES:BOOL=FALSE      # Build examples? ("TRUE" or "FALSE")
    -DOFT_BUILD_PYTHON:BOOL=FALSE        # Build python interface? ("TRUE" or "FALSE")
    -DOFT_BUILD_DOCS:BOOL=FALSE          # Build documentation (requires Doxygen)? ("TRUE" or "FALSE")
    -DOFT_PACKAGE_BUILD:BOOL=FALSE       # Build for binary packaging? ("TRUE" or "FALSE")

### Use Makefiles (weakly-supported legacy approach)

Following the library build above, an include file (`make_libs.mk`) will be created containing the required library and compiler information. To build OFT using makefiles, first copy this file into the OFT `src` directory.

Then you can build OFT using the following commands with `src` as the working directory.

    ~$ make -j2 all

**Debug build**

    ~$ make -j2 BUILD_TYPE=DEBUG all