To enable fast system calls in dynamically linked binaries, we load at runtime a C library that is "unikernel-aware" and employs function calls into the kernel for system calls invocations. This C library is a special version of Musl libc that can be created fully automatically from vanilla Musl. This is done with the [Coccinelle](http://coccinelle.lip6.fr/) code transformation tool. To build it and test it out, use the following steps.

1. Install coccinelle on your system, for Debian/Ubuntu:
```
sudo apt install coccinelle
```

2. In your local installation of HermiTux, checkout the `htux-substitution` branch for the musl source directory
```
cd musl
git checkout htux-substitution
```

3. 