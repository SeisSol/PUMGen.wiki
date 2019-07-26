# Prerequirements

To compile PUMGen, you need the following libraries:

## HDF5
http://www.hdfgroup.org/HDF5/release/obtainsrc.html

    CC=mpicc ./configure --enable-parallel --prefix=/path/to/hdf5
    make
    make install

## Simmetrix (optional)
The Sim Modeling Suite from Simmetrix is optional. To use it, you need a valid Simmetrix license for the Sim Modeling Suite library. If you have the license you should be able to download the library from http://simmetrix.com/support_area/Support.php. The master requires at least version 10.0-161210.

Extract all packages into a single directory and compile MPI wrapper for your MPI version:

    cd code/PartitionWrapper
    cp Makefile.custom Makefile
    # Edit the Makefile and change PQUAL, CC and CXX to match your system
    make PARALLEL=mpi
    cp lib/libSimPartitionWrapper-*.a ../../lib/x64_rhel6_gcc44/

## PUMI
https://github.com/SCOREC/core

Without Simmetrix support:

    mkdir build && cd build
    cmake .. \
      -DCMAKE_C_COMPILER="`which mpicc`" \
      -DCMAKE_CXX_COMPILER="`which mpiCC`" \ (or which mpicxx)
      -DCMAKE_C_FLAGS="-O2 -g -Wall" \
      -DCMAKE_CXX_FLAGS="-O2 -g -Wall" \
      -DCMAKE_INSTALL_PREFIX=<path to pumi> \
      -DENABLE_SIMMETRIX=OFF \
      -DPARMETIS_INCLUDE_DIR=<path to parmetis> \
    make
    make install

With Simmetrix support:

    mkdir build && cd build
    cmake .. \
      -DCMAKE_C_COMPILER="`which mpicc`" \
      -DCMAKE_CXX_COMPILER="`which mpiCC`" \ (or which mpicxx)
      -DCMAKE_C_FLAGS="-O2 -g -Wall" \
      -DCMAKE_CXX_FLAGS="-O2 -g -Wall" \
      -DCMAKE_INSTALL_PREFIX=<path to pumi> \
      -DENABLE_SIMMETRIX=ON \
      -DPARMETIS_INCLUDE_DIR=<path to parmetis> \
      -DSIM_MPI=<mpi-name> \
      -DSIMMETRIX_LIB_DIR=<path to SimModeler lib> \
      -DSIMMODSUITE_INCLUDE_DIR=<path to SimModeler include dir>
    make
    make install

Where `<mpi-name>` is the name us set `PQUAL` to in the Simmetrix Makefile (e.g. mpich2 on supermuc2).

As an illustration, the different path could be:

    path_to_pumi=$myLibs/core/
    path_to_parmetis=/lrz/sys/libraries/parmetis/4.0.2/ibmmpi/include
    path_to_SimModeler_lib=$myLibs/SimModelerLib/14.0-190617dev/lib/x64_rhel6_gcc44
    path_to_SimModeler_include_dir=$myLibs/SimModelerLib/14.0-190617dev/include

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

    scons prefixPath=/path/to/hdf5:/path/to/pumi:/path/to/parmetis \
         cc=mpicc cxx=mpicxx

With Simmetrix:

    scons simModSuite=yes mpiLib=<mpi-name> \
        prefixPath=/path/to/hdf5:/path/to/pumi:/path/to/parmetis:/path/to/simmetrix \
        cc=mpicc cxx=mpicxx

