See https://docs.amd.com/r/en-US/57222-AOCC-user-guide/Installation

https://www.amd.com/en/developer/zen-software-studio/applications/spack/spack-aocc.html

https://www.amd.com/en/developer/zen-software-studio/applications/spack/open-mpi-zen-studio.html

# Initialize the testing environment

```shell
cd /home/$USER/SPACK_SRC/spack-rdhpcs
source setup-spack.sh
export INSTALL_TREE_ROOT=$HOME/SPACK_SRC/apps/spack-2024-11
host=rocky9
APPS_ROOT_DIR=/home/Innocent.Souopgui/SPACK_SRC/apps
# Set YYYY_MM and LOGDIR for convenience
YYYY_MM=2024_11
LOGDIR=logs-${YYYY_MM}
mkdir -p ${LOGDIR}
```
# Add the `aooc` using module load
```shell
# Add the installed compiler from the environment
module load aocc
spack compiler find
```
![image](https://github.com/user-attachments/assets/890413f4-6526-4e16-9b20-caa3d9802b1f)

## Installing openmpi
```shell
# Building Open MPI
spack install openmpi@4.1.6 %aocc fabrics=cma,ucx
```

```shell
spack -C configs.$host -e environments.rocky9/aocc-ompi-unify-true concretize --force |& tee ${LOGDIR}/aocc-ompi-unify-true
spack -C configs.$host -e environments.rocky9/aocc-ompi-unify-true install |& tee ${LOGDIR}/aocc-ompi-unify-true.install
```
