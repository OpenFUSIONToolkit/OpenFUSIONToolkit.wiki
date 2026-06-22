This document outlines the processes of building the OpenFUSIONToolkit (OFT) and its required libraries on macOS. This process should work for any mac sold in the last few years.

**Note:** Newer macs with the MX chips _should_ work with the same build process as below, but this support is somewhat new so please report any issues.

**Note:** In the steps below the placeholder path `/path/to/oft` is used. Be sure to replace this with the _actual_ path to the OFT git repository on your system when running commands.

## Prerequisites

### Utilities

macOS does not come with many of the common utilities available on linux that are required for building software. The first thing that is required are the command line build tools. If you are using [Homebrew](http://brew.sh/) (recommended) these will be installed during its installation process. With the command line tools installed the remaining utilities can be obtained from one of the MacOS UNIX-like package managers such as Homebrew. The following packages are required to build OFT and its required libraries using the script below.

    brew install cmake git

### Compilers

Fortran, C, and C++ compilers are also required to build OFT. This is most easily accomplished by installing the GCC compiler suite, which can be obtained through the Hombrew package `gcc`.

    brew install gcc

The compilers may also be built manually. However, this process is much more complicated and time consuming.

### Python libraries

If you wish to use the Python interface (currently only available in the `tokamaker_dev` branch) you also need the `NumPy`, `Matplotlib`, and `h5py` Python packages. [Jupyter](https://jupyter.org/) is also recommended for interactive usage. The packages can be installed from any suitable Python package manager (eg. `pip` or [Anaconda](https://www.anaconda.com/)).

## Building External libraries

If you have followed the procedure above to install GCC (currently v15.x) using Homebrew and would like to build all libraries associated with OFT, the included python build script (`build_libs.py`) may be used. Please note that Python 3.x is required for this script. To build libraries, create a directory where you would like to build the external libraries and run the following command in that directory (note that `/path/to/oft` should be replaced with the actual path to OFT's directory). This build process may take a while to complete.

    CC=gcc-15 CXX=g++-15 FC=gfortran-15 python /path/to/oft/src/utilities/build_libs.py --nthread=2 --build_umfpack=1 --build_arpack=1

**Note:** An sparse LU solver is required for many packages (eg. TokaMaker, ThinCurr, etc.), so ensure you use one of `--build_umfpack=1`, `--build_superlu=1`, or use Intel MKL, which provides the PARDISO LU solver. Additionally, ARPACK (`--build_arpack=1`) is also recommended as it is required for complete functionality of most packages.

**Suggested options for using TokaMaker**

    --nthread=2 --build_umfpack=1 --build_arpack=1

**Suggested options for ThinCurr**

    --nthread=2 --build_umfpack=1 --build_arpack=1 --oblas_threads

### Possible issues

There are a variety of issues that exist with various combinations of macOS SDKs, homebrew compilers, and other installed packages. At the moment the most recent gcc compilers (15.x) and SDK (26.2+) _should_ work out of the box. However, a list of known issues with earlier versions and certain caveats exist is given below:

* **Deactivate all conda environments:** If you are using anaconda, disable all environments (`conda deactivate`) when building external libraries and OFT itself (see below). You should still be able to run OFT from anaconda's python, however conda environments often break paths used when building various external libraries and for configuration checks when building OFT.

* **Update your GCC to the newest version:** GCC includes patches to handle platform-specific quirks in SDKs and other items. When new SDKs are released new quirks can appear that need to be corrected. Ensure you have the newest version of the homebrew `gcc` package and even if you do reinstall just to be safe (`brew reinstall gcc`).

* **Specify the SDK path manually:** If a new SDK was recently released it is possible the step above will not fix things. In this case you can manually specify a previous installed version of the SDK using one of two methods:
  * If you are using the Xcode command line tools (most people), the version can be specified using the `--macos_sdk_path` arguments to `build_libs.py`. Installed SDKs are located in the `/Library/Developer/CommandLineTools/SDKs` directory.
  * If you have Xcode installed, the version you use can be selected using `xcode-select -s /Applications/Xcode_XX.Y.app/Contents/Developer`, where `XX.Y` is the Xcode version you want to use (note the Xcode and SDK versions are _not_ the same).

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
