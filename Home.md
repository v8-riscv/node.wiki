# Getting Started

To build Node.js for RISC-V, start off by cloning this repository, then follow the steps below.

## Prerequisites

Ensure that you have the RISC-V toolchain installed. If you do not have `riscv64-unknown-linux-gnu-gcc` available in your path, install it following the directions [here]().

### RISC-V Toolchain
#### Install Prerequisites
```
sudo apt install gawk texinfo zlib1g-dev flex bison
```

#### Build Toolchain
```
git clone https://github.com/riscv/riscv-gnu-toolchain
cd riscv-gnu-toolchain
git submodule update --init --recursive

./configure --prefix=/opt/riscv
sudo make linux -j8
```
Note `-j8` specifies parallel build with 8 processes, and should be adjusted to the number of cores on your machines. 

Be sure to add the path to this new toolchain to your path:

```
export PATH="/opt/riscv/bin:$PATH"
```

## Building Node.js

```bash
cd node
git submodule update --init --recursive

./build_riscv64.sh
make -j8
```

## Building the Release Package

```
git submodule update --init --recursive
./configure --cross-compiling --dest-cpu=riscv64  --verbose  --openssl-no-asm --build-v8-with-gn --prefix=/
VERSION=v$(python tools/getnodeversion.py)
mkdir -p node-$VERSION-linux-riscv64
make install DESTDIR=node-$VERSION-linux-riscv64 -j`nproc`
cp README.md LICENSE CHANGELOG.md node-$VERSION-linux-riscv64
tar -cf node-$VERSION-linux-riscv64.tar node-$VERSION-linux-riscv64
rm -f -r node-$VERSION-linux-riscv64
gzip -c -f -9 node-$VERSION-linux-riscv64.tar > node-$VERSION-linux-riscv64.tar.gz
xz -c -f -9e node-$VERSION-linux-riscv64.tar > node-$VERSION-linux-riscv64.tar.xz
rm -f node-$VERSION-linux-riscv64.tar
```