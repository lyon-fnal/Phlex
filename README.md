# Trying out Phlex

This repository is Adam's attempt to try out the Phlex framework.

## Phlex v0.1 prototype

I have a working Phlex executable in an AlmaLinux 9 arm64 devcontainer. 

See https://github.com/Framework-R-D/phlex/blob/main/INSTALLATION.md for installation instructions. Here's what I did on my M1 Macbook Pro (10 cores, 32 GB memory).

- I installed Podman Desktop on my Mac (I used to use Colima, but am switching to Podman as it will be compatible with Apple Containers when I can upgrade to Tahoe).
- I set up the Podman machine to have 6 CPUs and 16 GB of memory.
  - Give the machine as many resources as you can. I could have probably given it even more. The default 2 GB of memory is way too low. 
- Make a folder for this work (For me it's `~/Development/Phlex`).
- Start up VSCode and open that folder. 
- I created a devcontainer (clone this repository or see [devcontainer.json](.devcontainer/devcontainer.json) and [Dockerfile](.devcontainer/Dockerfile)) with a pretty bare bones Alma 9 Linux installation.
    - Note that my [devcontainer.json](.devcontainer/devcontainer.json) specifies memory for the container. Be sure yours is set accordingly (do not exceed the podman machine memory).
    - Note by default it will be `aarch64` (arm64). There will be consequences noted below. 
    - I added to the [Dockerfile](.devcontainer/Dockerfile) installing `gcc-toolset-14` since that's what the Phlex build wants. 
- In VSCode, I executed `Dev Containers: Open Folder in Container` and let it build the container. 
- When the build is done, make a new terminal within VSCode. You'll be root in the container at `/workspaces/Phlex` which will be mapped to your working directory on your Mac (nice!). 
- Prepare to install spack. I'll make two directories so that everything lives in the working area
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
    - I followed the instructions for editing the spack config
    ```
    spack compilers
    spack compiler find  # spack told me to do this
    spack compilers
    ```
    - It found my gcc-14 installation. I did not have to build gcc-14.
    - Continuing...
    ```
    spack repo add https://github.com/FNALssi/fnal_art.git
    spack repo add https://github.com/Framework-R-D/phlex-spack-recipes.git
    spack repo list    # check
    ```
    - Now create the environment. Note that I'll have an extra step to avoid a compilation failure in `libunwind`
    ```
    spack env create my-phlex-environment
    spack env activate my-phlex-environment
    spack add phlex %gcc@14
    spack add libunwind cflags="-Wno-error=incompatible-pointer-types"
    spack concretize
    ```
    - See [Libunwind problem](#libunwind-problem) below.
    - You may want to copy and paste the output of `spack concretize` to a file is it is useful to see dependencies.
- You are now ready to build. Note that I made a [setup](setup) script to source in case I kill and restart the container. `source setup` will restore the needed environment. 
- Before building, you may want to increase the size of your terminal scrollback. See [here](https://share.google/aimode/NZhOxQbqGSNYfRMBP) for instructions. You may need to open a new terminal for it to take effect. Use the [setup](setup) script to restore the environment. 
- Let's build
    ```
    spack install --verbose -j 6
    ```
    - Set `-j` (number of cores) accordingly. Do not exceed the number of cores you gave your podman machine.
    - Set `--verbose` so that you can see any errors. There will be a LOT of output, but otherwise errors are hard to find. 
    - It will take a LONG time. Drink coffee. Eat lunch. Eat dinner. Keep waiting
- I eventually hit a Phlex compilation failure.
    - MORE HERE




### Libunwind problem
There is a [known](https://github.com/milvus-io/milvus/issues/43616) compilation failure for *libunwind v1.7.2* with gcc-14 on arm64. Adding the `-Wno-error=incompatible-pointer-types` compilation flag makees it work seemingly without consequences. 