# Requirements

To compile PUMGen, you need the following libraries:

## HDF5

(note that on most supercomputers, HDF5 is preinstalled and this step can be skipped if a hdf5/mpi module is loaded).

http://www.hdfgroup.org/HDF5/release/obtainsrc.html

    CC=mpicc ./configure --enable-parallel --prefix=/path/to/hdf5
    make -j $ncpu
    make install

Where ncpu can be obtained by:

    ncpu=$(lscpu | grep "^CPU(" | awk '{print $2}')

## Simmetrix (optional)
The Sim Modeling Suite from Simmetrix is optional. To use it, you need a valid Simmetrix license for the Sim Modeling Suite library. If you have the license you should be able to download the library from http://simmetrix.com/support_area/Support.php. See [here](https://github.com/SeisSol/Meshing/tree/master/SimModelerDownloadingBuilding) for the installation process. 

## PUMI
https://github.com/SCOREC/core

Without Simmetrix support:

    mkdir build && cd build
    cmake .. \
      -DCMAKE_C_COMPILER="`which mpicc`" \
      -DCMAKE_CXX_COMPILER="`which mpiCC`" \
      -DCMAKE_C_FLAGS="-O2 -g -Wall" \
      -DCMAKE_CXX_FLAGS="-O2 -g -Wall" \
      -DCMAKE_INSTALL_PREFIX=$path_to_pumi
    make -j $ncpu
    make install

(depending of the mpi environement, you may need to used `which mpicxx` instead of `which mpiCC`)

With Simmetrix support:

    mkdir build && cd build
    cmake .. \
      -DCMAKE_C_COMPILER="`which mpicc`" \
      -DCMAKE_CXX_COMPILER="`which mpiCC`" \
      -DCMAKE_C_FLAGS="-O2 -g -Wall" \
      -DCMAKE_CXX_FLAGS="-O2 -g -Wall" \
      -DCMAKE_INSTALL_PREFIX=$path_to_pumi \
      -DENABLE_SIMMETRIX=ON \
      -DSIM_MPI=$mpi_name \
      -DSIMMETRIX_LIB_DIR=$path_to_SimModeler_lib \
      -DSIMMODSUITE_INCLUDE_DIR=$path_to_SimModeler_include_dir
    make -j $ncpu
    make install

Where `$mpi_name` is the mpi implementation (see the name of the preinstalled libSimPartitionedMesh-xxx.a, e.g. mpi, mpich3, openmpi3 or openmpi4. on supermucNG we use mpich3)

As an illustration, the different path could be:

    export myLibs=(set your myLibs here)
    export path_to_SimModeler=$myLibs/SimModelerLib/15.0-200822/
    export mpi_name=mpich3
    export path_to_pumi=$myLibs/core/
    export path_to_SimModeler_lib=$path_to_SimModeler/lib/x64_rhel7_gcc48
    export path_to_SimModeler_include_dir=$path_to_SimModeler/include
    export path_to_hdf5=$HDF5_BASE

Where $myLibs point to the folder where user libraries are installed.

## netCDF (optional/deprecated)
NetCDF is required to convert old SeisSol meshes.

http://www.unidata.ucar.edu/downloads/netcdf/index.jsp (NetCDF-C Releases)

    CPPFLAGS=-I/path/to/hdf5/include CC=mpicc LDFLAGS=-L/path/to/hdf5/lib LIBS=-ldl ./configure --disable-shared --prefix=/path/to/netcdf
    make -j $ncpu
    make install



# Getting PUMGen

    git clone https://github.com/SeisSol/PUMGen.git
    git submodule update --init

# Compiling PUMGen

## With cmake (recommended):

    mkdir build
    cd build
    cmake .. -DCMAKE_PREFIX_PATH=$path_to_pumi -DSIMMETRIX=ON \
        -DSIMMETRIX_ROOT=$path_to_SimModeler -DCMAKE_BUILD_TYPE=Release\
        -DCMAKE_C_COMPILER=icc -DCMAKE_CXX_COMPILER=icpc 
    make -j $ncpu

pumgen can be compiled with simmetrix using ``-DSIMMETRIX=OFF``.  
The argument of ``-DCMAKE_C_COMPILER`` and ``-DCMAKE_CXX_COMPILER`` should match the compiler used for pumi.

## With scons:

Without Simmetrix:

    scons prefixPath=$path_to_hdf5:$path_to_pumi:$path_to_parmetis \
         cc=mpicc cxx=mpicxx

With Simmetrix:

    scons simModSuite=yes mpiLib=$mpi_name \
        prefixPath=$path_to_hdf5:$path_to_pumi:$path_to_SimModeler:$path_to_parmetis \
        cc=mpicc cxx=mpiCC

