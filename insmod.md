# Loading and Unloading Modules

## `insmod`
To load a module (`module.ko`) to the kernel, use the `insmod` utility.
```sh
$ sudo insmod module.ko
```
`insmod` also accepts numerous command-line options as well, enabling us to pass
parameters to the module before linking it to the kernel (load time
configuration).

## `rmmod`

To remove a module from the kernel, use `rmmod`.
```sh
$ sudo rmmod module.ko
```
> `rmmod` shall fail if the module is still in use (or if kernel is configured
  disallow module removal). It is also possible to configure the kernel to allow
  _forced_ removal of modules, even if the module is busy.

> To get the list of all modules currently loaded into the kernel, `lsmod` can
  be used.

## `lsmod`
To list all the modules currenlty loaded in the kernel, use `lsmod`
```sh
$ lsmod
```

## Read More
1. [Chapter 2 Building and Running Modules][ldd3-ch02]

[ldd3-ch02]: (https://static.lwn.net/images/pdf/LDD3/ch02.pdf)
