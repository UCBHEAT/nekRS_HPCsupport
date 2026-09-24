## Install

```
module restore
module use /soft/modulefiles
module swap PrgEnv-nvidia PrgEnv-gnu
module load cudatoolkit-standalone/13.0.1
module load cuda/13.0
module load gcc-native/14
module load craype-x86-milan craype-accel-nvidia80
module load spack-pe-base cmake
module unload darshan

# path to target installed location
export NEKRS_HOME=<your prefered location>/nekrs

CC=cc CXX=CC FC=ftn ./build.sh -DCMAKE_INSTALL_PREFIX=$NEKRS_HOME -DCMAKE_CUDA_ARCHITECTURES=80
```

## Update


**2025-08-29**

The new Polaris HPCM update seems to introduce bug in MPI RMA.
Add `export MPIR_CVAR_CH4_OFI_ENABLE_RMA=0` to avoid hangs.

**2025-11-18**

`nvhpc-mixed` is deprecated and `nvidia-mixed` will soon to be deprecated as well.
Switch to `cuda` and `cudatoolkit-standalone`. Pin cuda 12.6 and gcc 13.2 for compatibility.

**2026-01-05**

The `cude/12.6` module is gone after the update. Swtich to `cuda/12.9`.

**2026-09-24**

The Polaris update to cray-mpich 9.1.0 breaks existing builds: the MPI library
is now `libmpi_gnu.so.12` instead of `libmpi_gnu_123.so.12`, so nekRS must be
rebuilt. The new `libmpi_gtl_cuda.so` links against CUDA 13
(`libcudart.so.13`), so linking fails with CUDA 12.9; switch to `cuda/13.0` and
`cudatoolkit-standalone/13.0.1`, building with `-DCMAKE_CUDA_ARCHITECTURES=80`
for the A100s. `gcc-native/13.2` is gone; use `gcc-native/14`. `darshan/3.5.0`
(loaded by default) still links `libmpi_gnu_123.so.12`, so unload it for both
the build and the run.
