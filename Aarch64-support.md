We provide basic ARM64 support to run applications as unikernels. We support the [LibreComputer Potato board](https://libre.computer/products/boards/aml-s905x-cc/). Here are the instructions to build and execute HermiTux for aarch64. This guide targets a Debian 10 distribution.

## Prerequisite
In addition to the regular [HermiTux requirements](https://github.com/ssrg-vt/hermitux#prerequisites):
```
sudo apt install aarch64-linux-gnu-gcc
```