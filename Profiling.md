HermiTux provides a simple profiler to identify performance bottlenecks in applications as well as in the kernel. It is very simple to use. 

First, the application should be compiled with debug symbols (`-g` flag) and then launched with the `HERMIT_PROFILE` environment variable set to the number of samples to record per second, for example to sample 100 times per second:

```
HERMIT_TUX=1 HERMIT_ISLE=uhyve HERMIT_PROFILE=100 /path/to/proxy /path/to/hermitux /path/to/binary
```

At the end of the execution a file `hermitux-prof.txt` will be created in the local directory. We provide a script to analyze it and output the most time consuming LoC:
```
root@6706ce89f48f:~/hermitux/apps/npb/is# ../../../tools/hermitux-profiler-report.py 
11% (61) 0x00000000004008a2: rank at /root/hermitux/apps/npb/is/is.c:476 (discriminator 3)
5% (27) 0x000000000040062e: randlc at /root/hermitux/apps/npb/is/is.c:340
4% (26) 0x0000000000400662: randlc at /root/hermitux/apps/npb/is/is.c:344
4% (23) 0x000000000040066a: randlc at /root/hermitux/apps/npb/is/is.c:345
4% (22) 0x000000000040060e: randlc at /root/hermitux/apps/npb/is/is.c:336
3% (19) 0x0000000000400636: randlc at /root/hermitux/apps/npb/is/is.c:341
3% (18) 0x000000000040061e: randlc at /root/hermitux/apps/npb/is/is.c:337
3% (17) 0x000000000040061a: randlc at /root/hermitux/apps/npb/is/is.c:337
3% (17) 0x0000000000400707: create_seq at /root/hermitux/apps/npb/is/is.c:370 (discriminator 3)
2% (15) 0x0000000000400672: randlc at /root/hermitux/apps/npb/is/is.c:345
```

In theory, this profiler could be extended to unfold the call stack and get the entire context, in a similar fashion as [Uniprof](http://sysml.neclab.eu/projects/uniprof/) so we can produce [flame graphs](http://www.brendangregg.com/flamegraphs.html).