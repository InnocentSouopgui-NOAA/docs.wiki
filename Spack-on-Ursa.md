
On Ursa for testing:
# After the first time.
```shell
cd /home/$USER/SPACK_SRC/spack-rdhpcs
source setup-spack.sh
export INSTALL_TREE_ROOT=$HOME/SPACK_SRC/apps/spack-2024-12
host=rocky9
APPS_ROOT_DIR=/home/Innocent.Souopgui/SPACK_SRC/apps
# Set YYYY_MM and LOGDIR for convenience
YYYY_MM=2024_12
LOGDIR=logs-${YYYY_MM}
mkdir -p ${LOGDIR}
```
# Important links
[Problem with Open MPI optimization on X86_64](https://forums.developer.nvidia.com/t/howto-build-openmpi-with-nvhpc-24-1/283219)

# First time
Create a directory for holding everything spack related.  For production use this will be in the /apps tree, but for testing and experimentation purposes you will generally be creating this directory in your project space (in Lustre)

For personal testing
```shell
mkdir ${PATH2SCRATCH}/{PROJECT_DIR_ROOT}/${USER}/spack_src
ln -s ${PATH2SCRATCH}/{PROJECT_DIR_ROOT}/${USER}/spack_src ~/SPACK_SRC
```
```
mkdir /scratch4/SYSADMIN/nesccmgmt/Innocent.Souopgui/spack_src
ln -s /scratch4/SYSADMIN/nesccmgmt/Innocent.Souopgui/spack_src  ~/SPACK_SRC
```

# Installing NVIDIA nvhpc
```shell
spack -C configs.$host spec    nvhpc@24.11 +mpi  |& tee ${LOGDIR}/spack-spec-nvhpc@24.11+mpi.out-rr
spack -C configs.$host install nvhpc@24.11 +mpi  |& tee ${LOGDIR}/spack-install-nvhpc@24.11+mpi.out-rr
spack -C configs.$host module lmod refresh
spack -C configs.$host compiler list
spack compiler add `spack -C configs.$host location -i nvhpc@24.11`/Linux_x86_64/24.11/compilers/bin
spack -C configs.$host compiler list
spack -C configs.$host module lmod refresh
```

## Uninstall nvhpc
```shell
spack -C configs.$host uninstall -y  nvhpc
```

# First time configurations
## Create scratch directory and link it to the home directory

For personal testing
```shell
mkdir ${PATH2SCRATCH}/{PROJECT_DIR_ROOT}/${USER}/spack_src
ln -s ${PATH2SCRATCH}/{PROJECT_DIR_ROOT}/${USER}/spack_src ~/SPACK_SRC
```
On Ursa
```shell
mkdir /scratch4/SYSADMIN/nesccmgmt/Innocent.Souopgui/spack_src
ln -s /scratch4/SYSADMIN/nesccmgmt/Innocent.Souopgui/spack_src  ~/SPACK_SRC
```
On OSO
```shell
mkdir /tds_scratch2/SYSADMIN/nesccmgmt/Innocent.Souopgui/spack_src
ln -s /tds_scratch2/SYSADMIN/nesccmgmt/Innocent.Souopgui/spack_src  ~/SPACK_SRC
```
## Create cache and link it to existing cash for speed (On Ursa)
```shell
cd ~/SPACK_SRC
mkdir spack-cache
ln -s /home/Raghu.Reddy/SPACK_SRC/spack-cache/spack-source-cache spack-cache/spack-source-cache
ln -s /home/Raghu.Reddy/SPACK_SRC/spack-cache/spack-build-cache spack-cache/spack-build-cache
```

## Downloading
```shell
cd ~/SPACK_SRC
git clone https://gitlab.rdhpcs.noaa.gov/rdhpcs-applications/spack-rdhpcs.git
git clone -c feature.manyFiles=true https://github.com/spack/spack.git spack-develop
```
## Checkout the correct
```shell
cd spack-develop
git log | head -3 |& tee spack-git-log-head-`date +%F`.save
git checkout fdfb4e98933df |& tee spack-git-checkout-`date +%F`.save
```


```shell
spack external find
spack external find slurm    # To find Slurm

spack compiler find    # This should find system gcc
spack compiler list    # This should list system gcc
```

# Installing the default stack, mainly for Ursa
```shell
spack -C configs.$host -e environments.$host/default-path concretize --force |& tee ${LOGDIR}/default-path.concretize
spack -C configs.$host -e environments.$host/default-path install |& tee ${LOGDIR}/default-path.install
```

<details>
  <summary>Click to expand sample result of the command</summary>  

  ```shell
[+] /usr (external glibc-2.34-dtaqd4e3lpequ6yh2mkvp6e7qxjmc372)
[+] /usr (external gmake-4.3-yw6mtlyloy4i3spnflnmzbwwv2zxduwn)
[+] /usr (external gettext-0.21-ftwz55ly6zuqufte5tm2tvh65qhhyqkd)
[+] /usr (external autoconf-2.69-4jhfpid7sewdtroigjo356arggn3ec4z)
[+] /usr (external automake-1.16.2-op32psvqsfmldedm7bf2pxsaxqxtm2wp)
[+] /usr (external libtool-2.4.6-5oh7bnfxk2dwidmh3vnn5y5ymgleolju)
[+] /usr (external m4-1.4.19-7nnnexkwyr5bpdwrg4tsxm6puekuk6ny)
[+] /usr (external pkgconf-1.7.3-srxwhdfq3gwbx4yb2oraftarhutmejv3)
[+] /usr (external curl-7.76.1-ml2p25sdyk3rt5hgnh33j6z27kxbumaj)
[+] <INSTALL_TREE_ROOT>/linux-rocky9-x86_64/gcc-11.4.1/gcc-runtime-11.4.1-no4eyiljkowmceoc5hrl7gsnluvma3vh
==> Installing nasm-2.15.05-6u6pfck37pxlsaj3qlf7qbcp2did7ykm [11/25]
==> No binary for nasm-2.15.05-6u6pfck37pxlsaj3qlf7qbcp2did7ykm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/91/9182a118244b058651c576baa9d0366ee05983c4d4ae1d9ddd3236a9f2304997.tar.gz
==> Ran patch() for nasm
==> nasm: Executing phase: 'autoreconf'
==> nasm: Executing phase: 'configure'
==> nasm: Executing phase: 'build'
==> nasm: Executing phase: 'install'
...
  ```
</details>

# Install the intel compiler
# Install the intel compiler 2024.2.1
```shell
spack -C configs.$host spec intel-oneapi-compilers@2024.2.1 %gcc@11.4.1  |& tee ${LOGDIR}/intel-oneapi-compilers-2024.2.1.spec
spack -C configs.$host install intel-oneapi-compilers@2024.2.1 %gcc@11.4.1  |& tee ${LOGDIR}/intel-oneapi-compilers-2024.2.1.install
```

## Add the newly installed compiler
```shell
spack compiler add `spack -C configs.$host location -i intel-oneapi-compilers`/compiler/latest/bin
```

# Install the intel compiler 2025.1.1
```shell
spack -C configs.$host spec intel-oneapi-compilers@2025.1.1 %gcc@11.4.1  |& tee ${LOGDIR}/intel-oneapi-compilers-2025.1.1.spec
spack -C configs.$host install intel-oneapi-compilers@2025.1.1 %gcc@11.4.1  |& tee ${LOGDIR}/intel-oneapi-compilers-2025.1.1.install
```

## Add the newly installed compiler
```shell
spack compiler add `spack -C configs.$host location -i intel-oneapi-compilers`/compiler/latest/bin
```

# The GNU stack
```shell
spack -C configs.$host -e environments.$host/core-impi concretize --force |& tee ${LOGDIR}/core-impi.concretize
spack -C configs.$host -e environments.$host/core-impi install |& tee ${LOGDIR}/core-impi.install
```


<details>
  <summary>Click to expand sample result of the install command</summary>  

  ```shell
[+] /usr (external glibc-2.34-dtaqd4e3lpequ6yh2mkvp6e7qxjmc372)
[+] /usr (external gmake-4.3-yw6mtlyloy4i3spnflnmzbwwv2zxduwn)
[+] /usr (external curl-7.76.1-5zy7mf7c4gng7ow33r57lcobnb3usgz6)
[+] /usr (external bison-3.7.4-j5nvcbuu7ich4wynjc2aefb6ogjkkqwv)
[+] /usr (external flex-2.6.4-aalt5wan7ac5a2ayvy6hvkmnfzu63bge)
[+] /usr (external python-3.9.18-tfysoqr4fn3mqhwyz6wgupqvhxwuhpdc)
[+] /usr (external diffutils-3.7-juyg7nmwvvswemq2txawj6qhw72lgxdo)
[+] /usr (external openssl-3.0.7-oozuxhqwkxatfaobuu6zia2xtpukqzbx)
[+] /usr (external perl-5.32.1-vvmdu7bt5cqpcjrnowflgav522guhflp)
[+] /usr (external autoconf-2.69-4jhfpid7sewdtroigjo356arggn3ec4z)
[+] /usr (external automake-1.16.2-op32psvqsfmldedm7bf2pxsaxqxtm2wp)
[+] /usr (external pkgconf-1.7.3-srxwhdfq3gwbx4yb2oraftarhutmejv3)
[+] /usr (external gettext-0.21-ftwz55ly6zuqufte5tm2tvh65qhhyqkd)
[+] /usr (external m4-1.4.19-7nnnexkwyr5bpdwrg4tsxm6puekuk6ny)
[+] /usr (external libtool-2.4.6-5oh7bnfxk2dwidmh3vnn5y5ymgleolju)
[+] /usr (external findutils-4.8.0-243ghsijckzyxyt3mlshui4f362ruwi7)
[+] /usr (external git-2.43.5-z7gbaxurwqhfkqzky5y5wj2zakfzcumm)
[+] /usr (external sed-4.8-7zeoiqklejzazjhuypgimsktj4ovxhcu)
[+] /usr (external curl-7.76.1-ml2p25sdyk3rt5hgnh33j6z27kxbumaj)
[+] /usr (external coreutils-8.32-q5wkf5l3q6su3dt5b337q7iumm6utxkr)
[+] <INSTALL_TREE_ROOT>/linux-rocky9-x86_64/gcc-11.4.1/gcc-runtime-11.4.1-no4eyiljkowmceoc5hrl7gsnluvma3vh
==> Installing which-2.21-4qyswdtlw4nb24ksq635vnjo7gh6h7ui [22/252]
==> No binary for which-2.21-4qyswdtlw4nb24ksq635vnjo7gh6h7ui found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f4/f4a245b94124b377d8b49646bf421f9155d36aa7614b6ebf83705d3ffc76eaad.tar.gz
==> No patches needed for which
==> which: Executing phase: 'autoreconf'
==> which: Executing phase: 'configure'
==> which: Executing phase: 'build'
==> which: Executing phase: 'install'
...
  ```
</details>

## Regenerate modules if needed
```shell
spack -C configs.$host module lmod refresh
```


# The Intel stack
Now install the Intel-oneapi environment that installs intel-oneapi-MPI, and other dependent software such as HDF5, netCDf, etc.
There are 2 separate environments, one for building codes with MPI and one with packages that don’t need MPI.

## MPI dependent Intel Stack
```shell
spack -C configs.$host -e environments.$host/intel-impi-unify-true concretize --force |& tee ${LOGDIR}/intel-impi-unify-true.concretize
spack -C configs.$host -e environments.$host/intel-impi-unify-true install |& tee ${LOGDIR}/intel-impi-unify-true.install
```

## MPI independent Intel Stack
```shell
spack -C configs.$host -e environments.$host/intel-unify-true concretize --force |& tee ${LOGDIR}/intel-unify-true.concretize
spack -C configs.$host -e environments.$host/intel-unify-true install |& tee ${LOGDIR}/intel-unify-true.install
```


# The NVIDIA (nvhpc) stack
Now install the nvhpc environment that installs openmpi, and other dependent software such as HDF5, netCDf, etc.
There are 2 separate environments, one for building codes with MPI and one with packages that don’t need MPI.

building openmpi with nvhpc on x86_64 doesn't like the optimization, need to be dsabled
```shell
export CFLAGS="-Mstandard"
export CXXFLAGS="-Mstandard"
export FFLAGS="-Mstandard"
```
edited the `../spack-develop/etc/spack/linux/compilers.yaml` and added the flags for nvhpc

## NVIDIA (nvhpc) dependent Intel Stack (didn't work)
```shell
spack -C configs.$host -e environments.$host/nvhpc-ompi-unify-true concretize --force |& tee ${LOGDIR}/nvhpc-ompi-unify-true.concretize
spack -C configs.$host -e environments.$host/nvhpc-ompi-unify-true install |& tee ${LOGDIR}/nvhpc-ompi-unify-true.install
```

## Building openmpi manually
```shell
PATH=${NVHPC2411_ROOT}/compilers/bin:$PATH \
  ../configure --prefix=/home/Innocent.Souopgui/SPACK_SRC/apps/others/openmpi-nvhpc-24.11 \
  --enable-prte-prefix-by-default --with-pmix --with-hwloc --with-slurm \
  --with-cuda=${NVHPC2411_ROOT}/cuda \
  CC=nvc++ CXX=nvc++ FC=nvfortran CFLAGS=-fPIC CXXFLAGS=-fPIC FCFLAGS=-fPIC \
  FCFLAGS="-Mstandard -fPIC" CFLAGS=-fPIC CXXFLAGS=-fPIC  | & tee configure.log
```

nvhpc comes with openmpi and cuda included
nvhpc modulefile is providing wrong path to MPI lib <>Linux_x86_64/24.11/comm_libs/mpi/lib



## NVIDIA (nvhpc) Stack with integrated MPI
```shell
spack -C configs.$host -e environments.$host/nvhpc-unify-true concretize --force |& tee ${LOGDIR}/nvhpc-unify-true.concretize
spack -C configs.$host -e environments.$host/nvhpc-unify-true install |& tee ${LOGDIR}/nvhpc-unify-true.install
```


<details>
  <summary>Click to expand</summary>
  
  ### This is the content inside the collapsible section
  - You can add text
  
  ```python
  print("Hello, World!")
  ```

</details>