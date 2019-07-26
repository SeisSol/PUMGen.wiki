# Prerequirements

To compile PUMGen, you need the following libraries:

## HDF5
http://www.hdfgroup.org/HDF5/release/obtainsrc.html

    CC=mpicc ./configure --enable-parallel --prefix=/path/to/hdf5
    make
    make install

## Simmetrix (optional)
The Sim Modeling Suite from Simmetrix is optional. To use it, you need a valid Simmetrix license for the Sim Modeling Suite library. If you have the license you should be able to download the library from http://simmetrix.com/support_area/Support.php. See [here](https://github.com/SeisSol/Meshing/tree/master/SimModelerDownloadingBuilding) for the installation process. The master requires at least version 10.0-161210.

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
    make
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
      -DPARMETIS_INCLUDE_DIR=$path_to_parmetis \
      -DSIM_MPI=$mpi_name \
      -DSIMMETRIX_LIB_DIR=$path_to_SimModeler_lib \
      -DSIMMODSUITE_INCLUDE_DIR=$path_to_SimModeler_include_dir
    make
    make install

Where `$mpi_name` corresponds to the variable `PQUAL` in the Simmetrix Makefile (e.g. mpich2 on supermuc).

As an illustration, the different path could be:

    export myLibs=(set you myLibs here)
    export path_to_SimModeler=$myLibs/SimModelerLib/14.0-190617dev/
    export mpi_name=mpich2
    export path_to_pumi=$myLibs/core/
    export path_to_parmetis=$PARMETIS_INC
    export path_to_SimModeler_lib=$path_to_SimModeler/lib/x64_rhel6_gcc44
    export path_to_SimModeler_include_dir=$path_to_SimModeler/include
    export path_to_hdf5=$HDF5_BASE

Where $myLibs point to the folder where user libraries are installed.

If you are using the Simulation Modeling Suite version 10.x, use this [PUMI fork](https://github.com/rettenbs/core). 





## netCDF (optional/deprecated)
NetCDF is required to convert old SeisSol meshes.

http://www.unidata.ucar.edu/downloads/netcdf/index.jsp (NetCDF-C Releases)

    CPPFLAGS=-I/path/to/hdf5/include CC=mpicc LDFLAGS=-L/path/to/hdf5/lib LIBS=-ldl ./configure --disable-shared --prefix=/path/to/netcdf
    make
    make install



# Getting PUMGen

    git clone --recursive https://github.com/SeisSol/PUMGen.git

# Compiling PUMGen

Without Simmetrix:

    scons prefixPath=$path_to_hdf5:$path_to_pumi:$path_to_parmetis \
         cc=mpicc cxx=mpicxx

With Simmetrix:

    scons simModSuite=yes mpiLib=$mpi_name \
        prefixPath=$path_to_hdf5:$path_to_pumi:$path_to_SimModeler:$path_to_parmetis \
        cc=mpicc cxx=mpiCC

Note that this latest step currently does not work with python 3.* and scons3.*.