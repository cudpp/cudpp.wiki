Hold testing information for release branch 2.1

# Pulling 2.1 Release Branch
    git clone git@github.com:cudpp/cudpp.git cudpp
    cd cudpp
    git checkout 2.1

# QA Testing
cudpp@cabdee399c2fe4912f79c63e79e93b6a59dacc03

| OS | GPU | Tests Passed|
| ------------- |:-------------:| -----:|
| Linux Ubuntu 11.10 x64 | Tesla K20c| both cudpp_testrig and cudpp_hash_testrig on -all -iterations |
| Linux Ubuntu 11.10 x64 | Tesla C2070| both cudpp_testrig and cudpp_hash_testrig on -all -iterations |
| Windows 7 x64 | Tesla K20c | both cudpp_testrig and cudpp_hash_testrig on -all -iterations |
| Windows 7 x64 | GTX 680 | both cudpp_testrig and cudpp_hash_testrig on -all -iterations |