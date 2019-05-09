# Building a Linux Module
This section describes how to compile and build a Linux module.

## Pre-requisites
1. Ensure correct versions of compiler and all other required tools. Refer to
   `Documentation/Changes` in the kernel documentation directory lists the
   required tools and their versions.
   > Even a newer version of a tool can be just as problematic as an older
   > version of the tool.
2. Ensure that kernel tree is present somewhere in the filesystem. For e.g. on
   an Ubuntu machine, you will find the kernel tree at
   `/lib/modules/5.0.0-13-generic/build` where `5.0.0-13-generic` is kernel
   version in use. The kernel version in use can be found using the following
   shell command:
   ```sh
   $ uname -r
   ```
## Makefile
Creating the make file for a linux module is pretty straight forward.

The name of the module is given in the `Makefile` as shown below:
```make
obj-m := module.o
```
The above line makes the assumption that the module consists of a single
`module.c` file, required to make the `module.ko` for the module.
> Multiple modules can be built with a single `Makefile` as follows:
> ````make
> obj-m := module1.o module2.o
> ```

If the module consists of multiple files (say `file1.c` and `file2.c`), the
files are mentioned using `module-objs`.
```make
obj-m := module.o
module-objs := file1.o file2.c
```

The above `Makefile` needs to be invoked from the context of the larger kernel
build system. For this, invoke the `make` command with the following options:
1. Mention the location of the kernel build tree using the `-C` option.
   > When this option is specified, the `make` command changes its directory to
   > the location mentioned by the `-C` option. This location contains the
   > kernel's top level `Makefile`.
2. Mention the location of the module's source directory using the `M=` option.
   > `M=` causes the `make` command to move to specified location before
   > attempting to build the modules target (i.e. the list of modules referred
   > by `obj-m` variable.

Instead of explicitly writing the paths and other options, we can simplify the
`make` command by making use of `Makefile` idioms.

## Read More
1. [Chapter 2 Building and Running Modules][ldd3-ch02]
2. Read files in `Documentation/kbuild` directory in kernel documentation
   directory to understand all that is really undergoing beneath the surface.

[ldd3-ch02]: (https://static.lwn.net/images/pdf/LDD3/ch02.pdf)
