If you have a Linux host with KVM support and Docker installed, the easiest way to try HermiTux is within a container:

```
docker pull olivierpierre/hermitux
docker run --device=/dev/kvm -it olivierpierre/hermitux
```

Then you can directly try to [run an application](https://github.com/ssrg-vt/hermitux#run-an-application).