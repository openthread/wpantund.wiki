To run the fuzz targets, you must use [llvm/clang](https://clang.llvm.org/) and have [libfuzzer](https://llvm.org/docs/LibFuzzer.html) available. Fuzzing targets are disabled by default and enabled by adding `--enable-fuzz-targets` to the configure script command line. 

## Fuzzing with Docker ##

If you have [Docker](https://www.docker.com/) installed, [`etc/Dockerfile`](https://github.com/openthread/wpantund/blob/master/etc/Dockerfile) includes everything needed for doing fuzz testing. The easiest way to do this is using the [`etc/run-in-docker.sh`](https://github.com/openthread/wpantund/blob/master/etc/run-in-docker.sh) script.

Here are some simple steps for how to do fuzz testing with Docker:

    # Get ourselves into a pristine state. If you have autotools installed,
    # this is likely the easiest way to do this. Otherwise you can try doing
    # "make distclean".
    $ git clean -fdx && ./bootstrap.sh

    # Configure with fuzzing targets enabled on the docker image.
    # This will take a long time the first run, because it has to
    # build the dockerfile into a new docker image. That only has to
    # be done once. If you want to have debug output, add "--enable-debug"
    # to the end of the line.
    $ etc/run-in-docker.sh -i ./configure --enable-fuzz-targets CC=clang CXX=clang++ 

    # Build on the docker image. If your docker instance doesn't have
    # many cores, you may want to reduce the -j8 to -j4 or lower.
    $ etc/run-in-docker.sh -i make -j8

    # Run the fuzzer continuously until you hit a problem.
    $ etc/run-in-docker.sh -i src/wpantund/wpantund-fuzz -timeout=5 -max_len=1024 etc/fuzz-corpus/wpantund-fuzz

## Fuzzing without Docker ##

If you'd rather not use Docker, you can build and install libfuzzer yourself (See [this tutorial](https://github.com/google/fuzzer-test-suite/blob/master/tutorial/libFuzzerTutorial.md)). Note that you may need to explicitly specify on the configure script command line how to use libfuzzer by also specifying values for `FUZZ_CFLAGS`, `FUZZ_CXXFLAGS`, `FUZZ_LDFLAGS`, and `FUZZ_LIBS` to the configure script:

    ./configure --enable-fuzz-targets CC=clang CXX=clang++ \
            FUZZ_CFLAGS="-g -fsanitize=address -fsanitize-coverage=trace-pc-guard" \
            FUZZ_CXXFLAGS="-g -fsanitize=address -fsanitize-coverage=trace-pc-guard" \
            FUZZ_LDFLAGS="-g -fsanitize=address -fsanitize-coverage=trace-pc-guard" \
            FUZZ_LIBS="libFuzzer.a"
