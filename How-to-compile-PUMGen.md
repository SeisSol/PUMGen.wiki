# Compiling with spack

## Without Simmetrix support

If spack is recent enough, 
`./spack install pumgen ~with_simmetrix %gcc@10.2.1` should work straightaway.  
(you can change `%gcc@10.2.1` with your compiler).  
If spack is older, then you will need to add the spack_support repository (see below).

## With Simmetrix support

Follow the instructions at:
https://github.com/SeisSol/seissol-spack-aid/tree/supermuc_NG/spack  
to add the spack_support repository.

Update (or create) `~/.spack/packages.yaml` as follow, with prefix pointing to the folder where the SimModeler Suite is installed.

```yaml
packages:
  simmetrix-simmodsuite:
    externals:
    - spec: simmetrix-simmodsuite@17.0-220511
      prefix: path_to_17.0-220511
```
e.g. `path_to_17.0-220511` could be `/import/heisenbug-dump/ulrich/myLibs/SimLib/17.0-220511/`

Finally, install with `./spack install pumgen +with_simmetrix %gcc@10.2.1` (you can change `%gcc@10.2.1` with your compiler).

## Installing on SuperMUC-NG
SuperMUC doesnt have the rpc library.
Hence, we need to install it manually.

1. Get libtirpc from https://www.linuxfromscratch.org/blfs/view/svn/basicnet/libtirpc.html
2. Unzip, cd into dir.
3. ./configure --disable-gssapi -prefix=$HOME
4. make install -j48

Apply patch to PUMGEN:

```patch
diff --git a/CMakeLists.txt b/CMakeLists.txt
index a5e7f24..efd2487 100644
--- a/CMakeLists.txt
+++ b/CMakeLists.txt
@@ -48,6 +48,7 @@ if (PARASOLID)
   target_compile_definitions(pumgen PUBLIC PARASOLID)
 endif()
 
+target_link_libraries(pumgen PUBLIC /path/to/libtirpc.so.3.0.0)
 if (NETCDF)
   find_package(NetCDF REQUIRED)
   target_sources(pumgen PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/src/input/NetCDFPartition.cpp)
```

## Installing on a LMU server

In your ~/.bashrc you will need (adapt to your own spack directory)
```
    export SPACK_ROOT=/export/dump/ulrich/spack
    export PATH=$SPACK_ROOT/bin:$PATH
    . /export/dump/ulrich/spack/share/spack/setup-env.sh
    export CXXFLAGS="-no-pie -fPIC ${CXXFLAGS}"
    export FC=mpif90
    export CXX=mpiCC
    export CC=mpicc
```
Then load gcc with `module load gcc/12.2.0`  
Install pumgen with `spack install --dirty pumgen +with_simmetrix %gcc@12.2.0`  
Load the installed module with `spack load pumgen %gcc`.
For some yet unknown reason, this pumgen is not functional (with simmodeler), so we need to manually recompile it.

Clone the PUMGen repository:

```
git clone https://github.com/SeisSol/PUMGen.git
git submodule update --init
```

edit the CMakeLists as follow (fixes yaml include file not found):
```diff
--- a/CMakeLists.txt
+++ b/CMakeLists.txt
@@ -83,6 +83,8 @@ if (SIMMETRIX)
     # easi
     find_package(easi 1.0.0 REQUIRED)
     target_link_libraries(pumgen PUBLIC easi::easi)
+    find_package(yaml-cpp 0.6 REQUIRED)
+    target_include_directories(pumgen PRIVATE ${YAML_CPP_INCLUDE_DIR})
 
     target_sources(pumgen PUBLIC 
       ${CMAKE_CURRENT_SOURCE_DIR}/src/input/AnalysisAttributes.cpp
```
and finally, install pumgen with:
```
mkdir build && cd build
cmake -DSIMMETRIX=ON -DSIM_MPI=openmpi4 ..
make -j install
```

## Know issues

Depending of the operating system, there might be problems of rpc dependency when compiling pumi with Simmetrix support.
This is the case on supermucNG.
An issue is opened, https://github.com/SCOREC/core/issues/367, but not fixed yet.

# Manually compiling dependencies and pumgen

To compile PUMGen, you need the following libraries:

## HDF5

Note that on most supercomputers, HDF5 is preinstalled and this step can be skipped if a hdf5/mpi module is loaded.
Else, see [here](https://seissol.readthedocs.io/en/latest/compilation.html#installing-hdf5) for the installation process.

## netCDF (optional/deprecated)

NetCDF is required to convert old SeisSol meshes.
See [here](https://seissol.readthedocs.io/en/latest/compilation.html#installing-netcdf) for the installation process. 

## Simmetrix (optional)
The Sim Modeling Suite from Simmetrix is optional. To use it, you need a valid Simmetrix license for the SimModeling Suite library. If you have the license you should be able to download the library from http://simmetrix.com/index.php/support/support-downloads. See [here](https://github.com/SeisSol/Meshing/tree/master/SimModelerDownloadingBuilding) for the installation process. 

When compiling with simmetrix, you also need to install easi. Follow the instructions [here](https://easyinit.readthedocs.io/en/latest/getting_started.html).

## PUMI

Clone PUMI (https://github.com/SCOREC/core) with:

    git clone https://github.com/SCOREC/core.git
    cd core
    git checkout tags/v2.2.7
    git submodule update --init

Only v2.2.7 is currently supported.

Building without Simmetrix support:

    mkdir build && cd build
    cmake .. \
      -DCMAKE_C_FLAGS="-O2 -g -Wall" \
      -DCMAKE_CXX_FLAGS="-O2 -g -Wall" \
      -DCMAKE_INSTALL_PREFIX=$path_to_pumi
    make -j $ncpu
    make install

(depending of the mpi environement, you may need to used `which mpicxx` instead of `which mpiCC`)

Building with Simmetrix support:

    mkdir build && cd build
    cmake .. \
      -DCMAKE_C_FLAGS="-O2 -g -Wall" \
      -DCMAKE_CXX_FLAGS="-O2 -g -Wall" \
      -DCMAKE_INSTALL_PREFIX=$path_to_pumi \
      -DENABLE_SIMMETRIX=ON \
      -DSIM_MPI=$mpi_name \
      -DSIMMETRIX_LIB_DIR=$path_to_SimModeler_lib \
      -DSIMMODSUITE_INCLUDE_DIR=$path_to_SimModeler_include_dir
    make -j $ncpu
    make install

Where `$mpi_name` is the mpi implementation (see the name of the preinstalled libSimPartitionedMesh-xxx.a, e.g. mpi, mpich3, openmpi3 or openmpi4. On SuperMUC-NG we use mpich3).

As an illustration, the different path could be:

    export myLibs=(set your myLibs here)
    export path_to_SimModeler=$myLibs/SimModelerLib/16.0-220101/
    export mpi_name=mpich3
    export path_to_pumi=$myLibs/core/
    export path_to_SimModeler_lib=$path_to_SimModeler/lib/x64_rhel8_gcc83
    export path_to_SimModeler_include_dir=$path_to_SimModeler/include
    export path_to_hdf5=$HDF5_BASE

Where $myLibs point to the folder where user libraries are installed.



# Compiling PUMGen

    git clone https://github.com/SeisSol/PUMGen.git
    git submodule update --init
    mkdir build
    cd build
    cmake .. -DCMAKE_PREFIX_PATH=$path_to_pumi -DSIMMETRIX=ON \
        -DSIMMETRIX_ROOT=$path_to_SimModeler -DSIM_MPI=$mpi_name \
        -DCMAKE_BUILD_TYPE=Release\
        -DCMAKE_C_COMPILER="`which mpicc`" -DCMAKE_CXX_COMPILER="`which mpiCC`"
    make -j $ncpu

pumgen can be compiled without simmetrix using ``-DSIMMETRIX=OFF``.  
The argument of ``-DCMAKE_C_COMPILER`` and ``-DCMAKE_CXX_COMPILER`` should match the compiler used for pumi.

