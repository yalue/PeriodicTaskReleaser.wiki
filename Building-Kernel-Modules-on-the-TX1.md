Building Kernel Modules on the TX1
==================================

The TX1 has an incredibly inconvenient system for kernel developers, where its kernel components use the ARM64 ISA, but the userspace is all ARM32. Apart from nuisances such as not being able to use `uname -a` to get the correct userspace architecture, this means that kernel modules need to be cross-compiled. These instructions are how to cross-compile kernel modules on the TX1, without needing to develop on a separate computer.

Building an ARM64 GCC Cross-compiler
------------------------------------

In order to build 64-bit modules in our 32-bit userspace, we need a cross compiler that runs on an ARM (aarch32) host and targets ARM64 (aarch64). These steps outline compiling GCC from source to fit this requirement:

 1. Open a terminal window and set up the build directories and environment variables:
    ```bash
    mkdir cross_compiler
    cd cross_compiler
    mkdir install_location
    export PREFIX=$(pwd)/install_location/
    export TARGET=aarch64-linux
    ```

 2. Download the gcc and binutils sources. The latest GCC sources can be found [here](ftp://ftp.gnu.org/gnu/gcc/), and binutils can be found [here](ftp://ftp.gnu.org/gnu/binutils/).
    ```bash
    wget 
    ```