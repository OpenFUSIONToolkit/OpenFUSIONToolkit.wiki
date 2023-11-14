Unfortunately, binary "wheels" are not available for the [triangle](https://pypi.org/project/triangle/) library, which is used by TokaMaker to generate meshes through python. This document outlines how to build the library from source and install it for use with python.

## Prerequisites

You will need `git` installed on your machine.

You *may* need to install the Xcode command line build tools if you haven't already (eg. by installing homebrew), but I am not sure about this.

## Installation process

### Checkout the triangle github repo
To get the source for the triangle library checkout the GitHub repo with the following command.

    git clone git@github.com:drufat/triangle.git

Then enter the repo directory (`triangle` by default) and run the following two commands to fetch dependencies. 

    git submodule init
    git submodule update

## Build and install the triangle python library
Next run the following two commands to build and install the library for use with python.

**Note:** If you have more than one python environment be sure to use the same environment for these commands as you will when you run TokaMaker.

    python setup.py build
    python setup.py install --user

*Note:* The command above installs the library into your user directory, so it will only be accessible by you, not other users. While this is generally a good choice for hand built libraries like this you may want to perform a global install in certain circumstances.


