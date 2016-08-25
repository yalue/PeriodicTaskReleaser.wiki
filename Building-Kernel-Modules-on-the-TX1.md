Note: Somewhat Obsolete Information
===================================

The TX1 now supports an ARM64 userspace, and has a 64-bit rootfs available ([Linux for Tegra 24.1](https://developer.nvidia.com/embedded/linux-tegra)). This should be able to build kernel modules in the expected method. The following information applies to older versions.

Building Kernel Modules on the TX1
==================================

The TX1 has an incredibly inconvenient system for kernel developers, where its kernel components use the ARM64 ISA, but the userspace uses ARM32. Apart from nuisances such as not being able to use `uname -a` to get the correct userspace architecture, this means that kernel modules need to be cross-compiled. These instructions are how to cross-compile kernel modules on the TX1, without needing to develop on a separate computer.

Building an ARM64 GCC Cross-compiler
------------------------------------

In order to build 64-bit modules in our 32-bit userspace, we need a cross compiler that runs on an ARM (aarch32) host and targets ARM64 (aarch64). These steps outline compiling GCC from source to fit this requirement:

 1. Open a terminal window and set up the build directories and environment variables:
    ```bash
    mkdir cross_compiler
    cd cross_compiler
    mkdir install_location
    export PREFIX="$(pwd)/install_location/"
    export TARGET=aarch64-linux
    export PATH="$PREFIX/bin:$PATH"
    ```

 2. Download and extract the gcc and binutils sources. The latest GCC sources can be found [here](ftp://ftp.gnu.org/gnu/gcc/), and binutils can be found [here](ftp://ftp.gnu.org/gnu/binutils/).
    ```bash
    wget ftp://ftp.gnu.org/gnu/binutils/binutils-2.27.tar.bz2
    tar -xvf binutils-2.27.tar.bz2
    rm binutils-2.27.tar.bz2
    wget ftp://ftp.gnu.org/gnu/gcc/gcc-5.4.0/gcc-5.4.0.tar.bz2
    tar -xvf gcc-5.4.0.tar.bz2
    rm gcc-5.4.0.tar.bz2
    ```

 3. Build binutils:
    ```bash
    mkdir build-binutils
    cd build-binutils
    ../binutils-2.27/configure --prefix="$PREFIX" --target=$TARGET --disable-multilib
    make
    make install
    cd ..
    ```

 4. Build gcc:
    ```bash
    mkdir build-gcc
    cd build-gcc
    ../gcc-5.4.0/configure --prefix="$PREFIX" --target=$TARGET --enable-languages=c,c++ --disable-multilib
    make all-gcc
    make install-gcc
    cd ..
    ```

 5. If everything succeeded, you should see a bunch of `aarch64-linux-*` executables in the `cross_compiler/install_location/bin` directory. At this point you can delete the directories containing the gcc and binutils sources and build locations (just keep the install directory). Finally, you should add the `cross_compiler/install_location/bin` directory to your PATH so that the cross compiler is easily accessible later.

Recompiling the Linux kernel module build tools
-----------------------------------------------

Now that we have a cross compiler available, we may be able to compile code, but building Linux kernel modules requires the usage of two binaries: `modpost` and `fixdep`. These are available in the Linux kernel headers directory on the TX1, but they are pre-built to run on arm64 (presumably when the full kernel was cross-compiled). Instead, we need these two tools to run in the TX1's 32-bit userspace in order to compile kernel modules, so we'll simply rebuild the existing tools.

 1. Enter the linux headers directory for your current kernel version:
    ```bash
    # This is where the headers were installed on my system, but it may differ
    # on other setups.
    cd /usr/src/linux-headers-$(uname -r)
    ```

 2. Enter the directory containing the `modpost` tool and build `modpost` using your regular host compiler. This needs `sudo` to modify the binaries that were installed on the system, but we don't need to worry about this breaking anything, because the 64-bit binaries weren't able to run in the first place :+1:. I ran the following steps on kernel version 3.10.67; hopefully they won't change too much in the future:
    ```bash
    cd scripts/mod
    sudo su
    gcc -c -o modpost.o modpost.c
    gcc -c -o sumversion.o sumversion.c
    gcc -c -o empty.o empty.c
    gcc -c -o file2alias.o file2alias.c
    gcc -o modpost *.o
    exit
    cd ..
    ```

 3. Rebuild the `fixdep` tool--this is similar to how we rebuilt `modpost`, but quite a bit simpler. Once again, I did this on kernel version 3.10.67.
    ```bash
    cd basic
    sudo su
    gcc -o fixdep fixdep.c
    exit
    ```

Finally, building the module
----------------------------

With a `aarch64-linux-*` cross compiler on your path, and 32-bit versions of `fixdep` and `modpost`, building 64-bit kernel modules on the TX1 should now be possible. Test this by creating a simple module (in the following example, ours is contained in `simple_module.c`). A makefile like the following should be able to build it. Note that `/lib/modules/$(shell uname -r)/build` in the following makefile should be a symlink to the `/usr/src/linux-headers-$(uname -r)` directory in which we rebuilt `modpost` and `fixdep`.

```make
.PHONY: all clean
CROSS_COMPILER_PREFIX := aarch64-linux-
obj-m += simple_module.o

all:
	CROSS_COMPILE=$(CROSS_COMPILER_PREFIX) make -C /lib/modules/$(shell uname -r)/build M=$(PWD) modules

clean:
	CROSS_COMPILE=$(CROSS_COMPILER_PREFIX) make -C /lib/modules/$(shell uname -r)/build M=$(PWD) clean
```

Finally, test your module using `sudo insmod simple_module.ko` and `sudo rmmod simple_module`.