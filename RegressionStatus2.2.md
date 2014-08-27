Testing information for release branch 2.2

# Initial checkout
````
$ git clone https://github.com/cudpp/cudpp.git
$ cd cudpp
$ git checkout 2.2
````
With 2.2 we've added suffix_array which has dependencies on [cub](http://nvlabs.github.io/cub/) and [moderngpu] (http://nvlabs.github.io/moderngpu/).  They're added as submodules in cudpp, and you will need to pull those in using something like this in the cudpp/ root directory:
````
$ git submodule init
$ git submodule update
````

# Build
Install [cmake](http://www.cmake.org/).

Run ````$ cmake -i````

In general, the default parameters should work fine. The important ones to
set are ````CUDPP_BUILD_APPLICATIONS=ON```` so we can test the build after
compilation. Also ````CUDPP_GENCODE_SMXX```` parameters so we don't run into [JIT
compilation](https://developer.nvidia.com/content/cuda-pro-tip-understand-fat-binaries-and-jit-caching) when running applications.

(John does an out-of-directory build in a blank directory called ````cudpp-build```` with the following command line run inside that directory: ````cmake -DCUDPP_GENCODE_SM30=ON -DCUDPP_BUILD_APPLICATIONS=ON ../cudpp````.)

On Linux, you can use $ make -j8 to double the speed of building.

# Testing
````
$ bin/cudpp_testrig -all -iterations=1
$ bin/cudpp_hash_testrig -all
````

# QA Testing

cudpp@0e373cf9ad761e1082eb28e7e60db2cad8aeb177


| OS | GPU | CUDA Version | CUDA/GPU Driver Versions | Tests Passed | Date |
| ------------- |:-------------:|:--------------:|:--------------:|:-----:|:-----:|
| OS X 10.9.4 | GT 750M (SM 3.0) | CUDA 6.5 | 6.5.14/8.26.26 310.40.45f01 | cudpp_testrig -all,  cudpp_hash_testrig -all | 24 Aug 2014 |
| OS X 10.9.4 | GT 330M (SM 1.2) | CUDA 6.0 | 6.0.37/8.24.15 310.90.9.05f01 | cudpp_testrig -all (hash does not work on SM < 2.0) | 24 Aug 2014 |
| Linux Ubuntu 12.04 x86_64 | Tesla K20c | CUDA 5.5 | 5.5/331.62 | both cudpp_testrig and cudpp_hash_testrig -all | 24 Aug 2014 |
| Linux Ubuntu 12.04 x86_64 | Tesla K40c | CUDA 6.0 | 6.0/331.67 | both cudpp_testrig and cudpp_hash_testrig -all | 24 Aug 2014 |
| Linux Ubuntu 12.04 x86_64 | GeForce GTX 680 | CUDA 5.0 | 5.0/331.49 | both cudpp_testrig and cudpp_hash_testrig -all | 24 Aug 2014 |
| Linux Mint 16 Petra | GeForce GTX 680 | CUDA 6.5 | 6.5/331.67 | both cudpp_testrig and cudpp_hash_testrig -all | 25 Aug 2014 |
| Windows 7 Professional 64-bit SP1 | GTX 750 Ti (SM 5.0) | CUDA 6.5 | 6.5.14/340.62 |  both cudpp_testrig and cudpp_hash_testrig -all | 25 Aug 2014 |
| Windows 7 Professional 64-bit SP1 | GTX 750 Ti (SM 5.0) | CUDA 6.0 | 6.0.1/337.88 |  both cudpp_testrig and cudpp_hash_testrig -all | 26 Aug 2014 |
| Linux Ubuntu 14.04 LTS x86_64 | GeForce GTX 860M | CUDA 5.5 | 5.5.0/331.38 |  both cudpp_testrig and cudpp_hash_testrig -all | 26 Aug 2014 |
| Windows 7 Home Premium 64-bit SP1 | GeForce GTX 770M | CUDA 6.0 | 6.0/332.88 |  both cudpp_testrig and cudpp_hash_testrig -all | 27 Aug 2014 |


Note: OS X required setting CUDA_HOST_COMPILER to /usr/bin/llvm-gcc during cmake configuration.