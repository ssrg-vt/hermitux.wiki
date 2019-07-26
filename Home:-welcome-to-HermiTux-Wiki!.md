Welcome to the HermiTux wiki!

For general information about HermiTux's design principles and implementation, please read the [paper](https://www.ssrg.ece.vt.edu/papers/vee2019.pdf) and [Daniel Chiba's MS thesis](https://github.com/ssrg-vt/hermitux/raw/master/doc/daniel-chiba-ms-thesis.pdf).

Here you will find documentation about:
- The provided template `Makefile` and `hermit-run` [tools](https://github.com/ssrg-vt/hermitux/wiki/Quick-Run-and-Build-Tools) to help develop and run applications in HermiTux
- Documentation about [networking](https://github.com/ssrg-vt/hermitux/wiki/Networking) in HermiTux
- How to [debug](https://github.com/ssrg-vt/hermitux/wiki/Debugging) an application in HermiTux
- How to use the [profiler](https://github.com/ssrg-vt/hermitux/wiki/Profiling)
- How to [unikernelize a standard C library](https://github.com/ssrg-vt/hermitux/wiki/Fast-system-calls-in-dynamically-linked-programs) (Musl) to accelerate system calls in dynamically-compiled binaries
- (TBA) How to [binary-rewrite](https://github.com/ssrg-vt/hermitux/wiki/System-Calls-Binary-Rewriting) system calls to make them faster in static binaries
- (TBA) How to compile a custom kernel containing only the system calls needed for an application
- (TBA) How to checkpoint/restart an application