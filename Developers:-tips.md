## Building a container

### Docker

We've been using quay.io (https://quay.io/repository/iqballab/gramtools?tab=info)
to build and host containers, with builds triggered from github.

If this fails (for eg due to docker pull rate limiting), can build and upload manually.
From gramtools root directory:

```sh
sudo docker build -f ci/docker/Dockerfile -t gramtools .
sudo docker run gramtools
sudo docker ps -l ## Retrieve the container ID
sudo docker commit <container_ID> quay.io/iqballab/gramtools:<gramtools_version>
sudo docker push quay.io/iqballab/gramtools:<gramtools_version>
```

## Running the unit tests

### Front-end
```sh
python3 -m unittest
```

from the root source dir.

### Back-end

```sh
mkdir cmake-build && cd cmake-build
cmake ..
make -j 4 test_main
ctest -V
```

To run the tests faster, replace `cmake ..` with `cmake -DCMAKE_BUILD_TYPE=REL_WITH_ASSERTS ..`.

To measure code coverage of the tests:
```sh
mkdir cmake-build && cd cmake-build
cmake -DCODE_COVERAGE=ON ..
make -j 4 test_main
make test_coverage
```
(this time, do not use `REL_WITH_ASSERTS` as the build type)

This uses `lcov` (a wrapper over `gcov`) to produce an html report in the `test_coverage` folder.

### All tests (front- and back-end)

```sh
python3 setup.py test
```
from root source dir.

This compiles the back-end in release mode, as distributed to users, in a directory called `cmake-build`.
Running it again will not recompile anything that has not changed.

## Formatting the codebase

```sh
pip install pre-commit
pre-commit install
```

Now hooks enforce, when you `git commit`, that:
    * the python code is formatted with [Black](https://github.com/psf/black>) 
    * the C/C++ code is formatted with [clang-format](https://clang.llvm.org/docs/ClangFormat.html)
