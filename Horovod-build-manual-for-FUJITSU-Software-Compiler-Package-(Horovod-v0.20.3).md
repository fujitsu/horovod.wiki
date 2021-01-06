## Requirements

* FUJITSU Software Compiler Package is already installed.
* The login node has access to the external network.

### Verified environment

| **Hardware**      | Fujitsu FX1000 / FX700    |
| ------------ | ----------------------- |
| **OS**       | RedHad 8.1 / Centos 8.1 |
| **Compiler** |   FUJITSU Software Compiler Package     |


##  Preparation

1. Checkout from Repository.

```
 $ git clone https://github.com/fujitsu/horovod.git
 $ cd horovod
 $ git checkout -b fujitsu_v0.20.3_for_a64fx origin/fujitsu_v0.20.3_for_a64fx
 $ git submodule sync
 $ git submodule update --init --recursive

```

2. Environment Setting

 Example.
```
 $ export TCSDS_PATH=/opt/FJSVxtclanga/tcsds-1.2.27a

 $ export CC="${TCSDS_PATH}/bin/fcc -Nclang -Kfast -Knolargepage -lpthread"
 $ export CXX="${TCSDS_PATH}/bin/FCC -Nclang -Kfast -Knolargepage -lpthread"

 $ export LD_LIBRARY_PATH=${TCSDS_PATH}/lib64:${LD_LIBRARY_PATH}
 $ export PATH=${TCSDS_PATH}/bin:${PATH}
```

##  Build Horovod

### Build binary files for A64FX.

 For pytorch
```
 $ HOROVOD_WITHOUT_MXNET=1 HOROVOD_WITHOUT_GLOO=1 HOROVOD_WITH_MPI=1 HOROVOD_WITH_PYTORCH=1 HOROVOD_WITHOUT_TENSORFLOW=1 python3 setup.py install
```

## Copyright

Copyright FUJITSU LIMITED 2021

