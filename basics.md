# Basic `foo` module

We shall now write a very basic foo linux module.

## Licence (Optional)
Ideally specify the license that would apply to the module source code.
```c
MODULE_LICENSE("GPL");
```
The licenses that are recognized by the kernel are:
* "GPL" (any version of the GNU General Public License)
* "GPL v2" (GPL version two only)
* "GPL and additional rights"
* “Dual BSD/GPL"
* "Dual MPL/GPL"
* "Proprietary" (default)

## Author (Optional)
Mention the authors of the module using `MODULE_AUTHOR`
```c
MODULE_AUTHOR("Sachin Boban");
```

## Initialization
It is mandatary for any module to have an initilization function. This is the
very first function that would be call to initialize the module.
```c
static int __init foo_init(void)
{
    /* foo initialization code */
}
module_init(foo_init);
```
Initialization function are defined static since they and never used outside
the file. It is mandatory to use `module_init()`, without which the
initialization function shall never be called.

### `__init` (Optional)
`__init` macro can be used to denote functions or initialized data as
_initialization_ functions. This gives a hint to the kernel as to discard
the so marked function and its memory freed once the initialization is complete
for built-in drivers (and not for loadable modules). This makes the memory free
for other uses.

## De-initialization/Cleanup
This routine un-registers interfaces as well as returns any allocated resources
before the module is removed.
```c
static void __exit foo_exit(void)
{
    /* foo de-initialization code */
}
module_exit(foo_exit);
```
`module_exit()` is necessary to find the cleanup function. Without this, kernel
does not allow the module to be unloaded.

### `__exit` (Optional)
`__exit` macro results in the omission of the function if the module is built
into the kernel and no effect for loadable modules. If the kernel is configured
with unloading of modules as disabled, functions marked as `__exit` as
discarded.

## `printk()`
`printk()` is a logging machanism provided by the kernel. It can be used to log
information as well as to give some warnings. For this `printk()` comes with
priority levels. Multiple priorities are available in ther kernel. They (and
their descriptions) can be found in `linux/kernel.h`.

## Read Mode
1. [Hello World (part 3): The __init and __exit Macros][tldp-hello]
2. [Introducing printk()][tldp-printk]

[tldp-hello]: https://www.tldp.org/LDP/lkmpg/2.4/html/x281.htm
[tldp-printk]: https://www.tldp.org/LDP/lkmpg/2.4/html/c147.htm#AEN149

