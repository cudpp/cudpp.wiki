OS X 10.9 (Mavericks) comes with its own set of challenges in building CUDPP. Thanks to Robert Maynard of Kitware and Ken Moreland of Sandia for their help in solving them. Here's what I learned:

- Use cmake version >= 2.8.12.1. This contains helpful fixes for CUDA compilation. If you use 2.8.12, you'll see errors like `Error evaluating generator expression: $<LINK_ONLY:-Wl,-rpath>` and `Policy CMP0022 is not set: INTERFACE_LINK_LIBRARIES defines the link interface.`. Note: http://www.cmake.org/pipermail/cmake/2013-October/056114.html
- Mavericks wants to use clang. That's OK, but you have to explicitly set your compiler in your cmake configuration to /usr/bin/clang, not /usr/bin/cc, despite those being the same files. ("For some odd reason, NVIDIA's check to see if you are using the clang compiler is based off the name instead of running the compiler." [Note: The issue of detecting the compiler by name is fixed in CUDA 6.5.]) Otherwise, you will get `clang: error: unsupported option '-dumpspecs'`.
<pre>
Variable Name: CUDA_HOST_COMPILER
Description: Host side compiler used by NVCC
Current Value: /usr/bin/cc
New Value (Enter to keep current value): /usr/bin/clang
</pre>
- Finally, when you try to link against your generated cudpp libraries, it will fail with link errors against  `std::string::c_str() const`. Robert explains: <blockquote>So with mavericks the default C++ std library is libc++ which is the
new clang std library that is C++11 only. This is not binary
compatible with the C++ 03 library (libstdc++) that all previous
version of OSX used to build with by default.<br /><br />
This is where it gets interesting, Cuda on Mavericks is compiled
targeting libstdc++ instead of the default libc++. Which means to
build against it your application needs to target libstdc++, which
you can do by adding the following to your CXX Flags:
  `-stdlib=libstdc++`<br /><br />
Now this will work unless you are linking to other c++ libraries that
are built against libc++.
</blockquote>
The fix is to use cmake's expert options and set:
<pre>
Variable Name: CMAKE_CXX_FLAGS
Description: Flags used by the compiler during all build types.
Current Value:
New Value (Enter to keep current value): -stdlib=libstdc++
</pre>
This needs to be set for both library and app builds
(the library because it needs to ask for libstdc++
versions of standard-library primitives, and the
app builds because they need to link against libstdc++).
I've filed a bug with NVIDIA on this. NVIDIA's response:
<blockquote>
That’s right, libc++ is chosen by default in Mavericks. Unfortunately, the current CUDA versions do not support libc++ yet.
In section 1.1.4 in Release Notes (http://docs.nvidia.com/cuda/cuda-toolkit-release-notes/index.html#errata-cuda-tools-5-5) states that we only support libstdc++.
</blockquote>
(AFAIK, this is still true in CUDA 6.0 and 6.5, but it's not in the release notes. --JDO)