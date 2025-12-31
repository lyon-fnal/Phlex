# Trying out Phlex

This repository is Adam's attempt to try out the Phlex framework.

## Phlex v0.1.0 prototype

I have a working Phlex executable in an AlmaLinux 9 arm64 devcontainer. 

See https://github.com/Framework-R-D/phlex/blob/main/INSTALLATION.md for installation instructions. Here's what I did on my M1 Macbook Pro (10 cores, 32 GB memory).

- I installed Podman Desktop on my Mac (I used to use Colima, but am switching to Podman as it will be compatible with Apple Containers when I can upgrade to Tahoe).
- I set up the Podman machine to have 6 cores and 16 GB of memory.
  - Give the machine as many resources as you can. I could have probably given it even more. The default 2 GB of memory is way too low and will lead to problems and possibly commands killed by the out-of-memory monitor. 
- Make a folder on the Mac for this work (For me it's `~/Development/Phlex`).
- Start up VSCode and open that folder. 
- I created a devcontainer (clone this repository or see [devcontainer.json](.devcontainer/devcontainer.json) and [Dockerfile](.devcontainer/Dockerfile)) with a pretty bare bones Alma 9 Linux installation.
    - Note that my [devcontainer.json](.devcontainer/devcontainer.json) specifies memory for the container. Be sure yours is set accordingly (do not exceed the podman machine memory).
    - Note by default it will be `aarch64` (arm64) on a Silicon Mac. There will be consequences noted below. I don't know if any of this works on an Intel Mac. 
    - I added to the [Dockerfile](.devcontainer/Dockerfile) installing `gcc-toolset-14` since that's what the Phlex build wants. 
- In VSCode, I executed `Dev Containers: Open Folder in Container` and let it build the container. 
- When the build is done, make a new terminal within VSCode. You'll be root in the container at `/workspaces/Phlex` which will be mapped to your working directory on your Mac (nice!). Everything below happens in this terminal. 
- Prepare to install spack. I'll make two directories so that everything lives in the working area...
    ```
    mkdir scratch-phlex
    mkdir dotspack   # will use this instead of ~/.spack
 
    source scl_source enable gcc-toolset-14  # select gcc-14
    export PHLEX_WORK_DIR=$PWD/scratch-phlex
    export SPACK_USER_CONFIG_PATH="$PWD/dotspack"
    export SPACK_USER_CACHE_PATH="$PWD/dotspack"
    ```
- Now, follow the instructions at https://github.com/Framework-R-D/phlex/blob/main/INSTALLATION.md. I did...
    ```
    cd ${PHLEX_WORK_DIR}
    git clone --depth=2 https://github.com/spack/spack.git
    source ${PHLEX_WORK_DIR}/spack/share/spack/setup-env.sh
    spack bootstrap now
    ```
    - I followed the instructions for editing the spack config (not shown here).
    - Now try to find our gcc-14 compiler...
    ```
    spack compilers
    spack compiler find  # spack told me to do this
    spack compilers   # check
    ```
    - It found my gcc-14 installation. I did not have to build gcc-14.
    - Continuing...
    ```
    spack repo add https://github.com/FNALssi/fnal_art.git
    spack repo add https://github.com/Framework-R-D/phlex-spack-recipes.git
    spack repo list    # check that repos were added
    ```
    - Now create the environment. Note that I'll have an extra step to avoid a compilation failure in `libunwind`...
    ```
    spack env create my-phlex-environment
    spack env activate my-phlex-environment
    spack add phlex %gcc@14
    spack add libunwind cflags="-Wno-error=incompatible-pointer-types"
    spack concretize
    ```
    - See [Libunwind problem](#libunwind-problem) below.
    - You may want to copy and paste the output of `spack concretize` to a file as it is useful to see dependencies.
- You are now ready to build. Note that I made a [setup](setup) script to source in case I start a new terminal or kill and restart the container. `source setup` will restore the needed environment. 
- Before building, you may want to increase the size of your terminal scrollback. See [here](https://share.google/aimode/NZhOxQbqGSNYfRMBP) for instructions. You may need to open a new terminal for it to take effect. Use the [setup](setup) script to restore the environment. 
- Let's build...
    ```
    spack install --verbose -j 6
    ```
    - Set `-j` (number of cores) accordingly. Do not exceed the number of cores you gave your podman machine.
    - Set `--verbose` so that you can see any errors. There will be a LOT of output, but otherwise errors are hard to find. 
    - It will take a LONG time. Drink coffee. Eat lunch. Eat dinner. Keep waiting. Wait some more. Grow old. For me the build took about 12 hours. 
- I eventually hit a static_assertion failure when building Phlex itself. See [Phlex build failure](#phlex-build-failure) for the issue and the change in code.
    - To complete the build with the temporary fix, do
    ```
    spack install -f --dont-restage --verbose -j 6
    ```
- The build is complete and `phlex -h` should work.



### Libunwind problem
There is a [known](https://github.com/milvus-io/milvus/issues/43616) compilation failure for *libunwind v1.7.2* with gcc-14 on arm64. Adding the `-Wno-error=incompatible-pointer-types` compilation flag makes it work seemingly without consequences. 

### Phlex build failure
Phlex itself failed to build with 

```
/workspaces/Phlex/scratch-phlex/spack/var/spack/stage/root/spack-stage-phlex-0.1.0-72or4euay6hccah5tdyonwg57r47yi2q/spack-src/test/type_id.cpp:44:38: error: static assertion failed
   44 |   static_assert(make_type_id<char>() < make_type_id<long>());
      |                 ~~~~~~~~~~~~~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~
make[2]: *** [test/CMakeFiles/type_id.dir/build.make:82: test/CMakeFiles/type_id.dir/type_id.cpp.o] Error 1
```

I asked Copilot (running ChatGPT 5.2) to analyze the error. `make_type_id` apparently converts types into a numeric code. On arm64, a `char` is unsigned which gets assigned a large numeric code by `make_type_id`. It appears (though I haven't verified) that `char` on amd64 is signed, and so gets a small value. This leads to the assertion failure. 

Anyway, to get the build to complete, I just commented out that line doing the check in the staged source file (the one referred to by the error message). I don't know if there will be consequences for Phlex. The developers should look into this. In order to build, I have to give the `--dont-restage` flag or else the file will get overwritten by the original. 