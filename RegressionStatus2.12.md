Hold testing information for release branch 2.2

# Pulling 2.2 Release Branch
    git clone https://github.com/cudpp/cudpp.git
    cd cudpp
    git checkout 2.2

# QA Testing
cudpp@93740e1623f794f8ed9877c4f0b2af399a836539

| OS | GPU | CUDA Version | Tests Passed|
| ------------- |:-------------:|:--------------:| -----:|
| Linux Ubuntu 12.04 x86 | Tesla K20c | CUDA 5.5  | both cudpp_testrig and cudpp_hash_testrig -all |
| Linux Ubuntu 12.04 x86 | Tesla K40c | CUDA 6.0 | both cudpp_testrig and cudpp_hash_testrig -all |




cudpp@bc0d63fde8f6d47cbd3044f9c5bfe1f114bfc559

| OS | GPU | CUDA Version | Tests Passed|
| ------------- |:-------------:|:--------------:| -----:|
| Linux Ubuntu 12.10 x64 | Tesla K20c | CUDA 5.5 RC | both cudpp_testrig and cudpp_hash_testrig -all |
| Linux Ubuntu 12.10 x64 | GeForce GTX 680 | CUDA 5.5 RC | both cudpp_testrig and cudpp_hash_testrig -all |
| Linux Ubuntu 11.10 x64 | Tesla K20c| CUDA 5.0 | both cudpp_testrig and cudpp_hash_testrig on -all -iterations |
| Linux Ubuntu 11.10 x64 | Tesla C2070| CUDA 5.0 | both cudpp_testrig and cudpp_hash_testrig on -all -iterations |
| Linux RHEL 6.2 x64 | Tesla K20m | CUDA 5.5 RC | both cudpp_testrig and cudpp_hash_testrig on -all=1 |
| Windows 7 x64 | Tesla K20c | CUDA 5.0 | both cudpp_testrig and cudpp_hash_testrig on -all -iterations |
| Windows 7 x64 | GTX 680 | CUDA 5.0 | both cudpp_testrig and cudpp_hash_testrig on -all -iterations |
| Windows 7 x64 | GTX 460 | CUDA 5.0 | both cudpp_testrig and cudpp_hash_testrig on -all -iterations |
| OS X 10.8.3 | GeForce GT 650M with CUDA driver 5.0.59 | CUDA 5.0 | both cudpp_testrig and cudpp_hash_testrig on -all -iterations 1 (branch 2.1, a17adcddb8216cc023acc2d8cce90d9dd9290df0) |

Note: OS X required setting CUDA_HOST_COMPILER to /usr/bin/llvm-gcc during cmake configuration.