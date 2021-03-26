# Getting Started

To build Node.js for RISC-V, start off by cloning this repository, then follow the steps below.

## Prerequisites

Ensure that you have the RISC-V toolchain installed. If you do not have `riscv64-unknown-linux-gnu-gcc` available in your path, install it following the directions [here](https://github.com/v8-riscv/node/wiki/Home/_edit#risc-v-toolchain).  
If you have `riscv64-unknown-linux-gnu-*`, you can directly see  [here](https://github.com/v8-riscv/node/wiki/Home/_edit#building-nodejs).

## RISC-V Toolchain
###### Install Prerequisites
```
sudo apt install gawk texinfo zlib1g-dev flex bison
```

###### Build risc64-gnu Toolchain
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

#### clone code
```
git clone git@github.com:v8-riscv/node.git
cd node
git checkout riscv64-dev
```
riscv64-dev is our developing branch, it's node version is v16.0.x.

#### build
```
export CC=riscv64-unknown-linux-gnu-gcc
export CXX=riscv64-unknown-linux-gnu-g++
export CC_host=gcc
export CXX_host=g++


./configure --cross-compiling --dest-cpu=riscv64  --verbose --openssl-no-asm

make -j8
```
Note -j8 specifies parallel build with 8 processes, and should be adjusted to the number of cores on your machines.

The above command both builds _node_ and the related binaries in the _out/Release_ directory and builds the release tarballs (e.g. _node-v14.8.0-linux-riscv64.tar.gz_ and _node-v14.8.0-linux-riscv64.tar.xz_).