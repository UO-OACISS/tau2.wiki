This is an overview of how to compare different I/O engines in ADIOS2 on Summit, and the results.

## The benchmark

The benchmark basically is a weak-scaling test which mimics the I/O pattern of a simulation runs like this:

The simulation code runs thousands of steps. At the end of each step, the simulation code can write out hundreds (or even thousands) of variables. These variables can be 2D or 3D global arrays. In our measurement, each variable is very small (each process writes a 10x10 block of a 2D array), but they can be large too. The output data of each step is appended to the same dataset. 

For PnetCDF, the code defines an extra “NC_UNLIMITED” dimension as the “step” dimension. For HDF5, two different implementations were tried. One is similar to PnetCDF, which is creating an “extendible dataset” whose dimension can grow dynamically (native HDF5). The other is creating a new group for each simulation step and create new datasets for all variables under that group (HDF5 engine).

The ADIOS2 and HDF5 implementations can be found here: [https://github.com/ornladios/ADIOS2/tree/master/source/utils/adios_iotest](https://github.com/ornladios/ADIOS2/tree/master/source/utils/adios_iotest)

The PnetCDF version can be found here:
[https://github.com/UO-OACISS/tau2/issues/1#issuecomment-538103611](https://github.com/UO-OACISS/tau2/issues/1#issuecomment-538103611)

# Building the software

## Building ADIOS2

The khuck/ADIOS2 fork of ORNL-ADIOS/ADIOS2 contains extra instrumentation in the adios_iotest code, no other changes from the main fork master (as of Sept. 11, 2019).  This test can be done with the main fork with the same result, just no instrumented events from the adios_iotest application.  The interesting details come from the MPI and HDF5 measurements.

```bash
cd $HOME/src
# Get the code
git clone https://github.com/khuck/ADIOS2.git
cd ADIOS2
# Remember where the code is
sourcedir=`pwd`
# Load required modules
module load gcc/8.1.1 cmake hdf5 sz bzip2 zfp
# Set up build location (has to be on drive compute nodes can access)
rm -rf $MEMBERWORK/gen010/adios2_build_hdf5
mkdir $MEMBERWORK/gen010/adios2_build_hdf5
cd $MEMBERWORK/gen010/adios2_build_hdf5
# Configure ADIOS2
cmake \
-DCMAKE_C_COMPILER=`which gcc` -DCMAKE_CXX_COMPILER=`which g++` -DCMAKE_Fortran_COMPILER=`which gfortran` -DCMAKE_INSTALL_PREFIX=`pwd` -DHDF5=ON -DCMAKE_BUILD_TYPE=Release $sourcedir
# Build
make -j8 -l4
```

## Build PDT (to generate HDF5 library wrapper)

```bash
# Get the code
cd $HOME/src
wget http://tau.uoregon.edu/pdt.tgz
tar -xzf pdt.tgz
cd pdtoolkit-3.25.1
# Configure to install in place
./configure -GNU
# Build
make -j8 install
```

## Build TAU

```bash
# Unload the Darshan wrapper, it is incompatible with TAU
module unload darshan-runtime
# Get the code
cd $HOME/src
git clone http://github.com/UO-OACISS/tau2
cd tau2
# Configure (set prefix to $MEMBERWORK because we'll use tau_exec at runtime)
./configure  -pdt=$HOME/src/pdtoolkit-3.25.1 -tag=adios2_hdf5 -dwarf=download -elf=download -unwind=download -otf=download -pthread -mpi -iowrapper -prefix=$MEMBERWORK/tau2_adios2
# Build
make -j8 install
```

## Build the HDF5 library wrapper

This is a manual process, as the automated process currently only supports C code, but the HDF5 headers are C++.

```bash
# Has to be accessible on compute nodes
cd $MEMBERWORK/gen010
mkdir hdf5_wrapper
cd hdf5_wrapper
# Make a soft link to the library headers and libraries
ln -s ${OLCF_HDF5_ROOT}/include/*.h .
ln -s ${OLCF_HDF5_ROOT}/lib/*.so .
# Set your path to use the PDT and TAU tools
export PATH=$HOME/src/pdtoolkit-3.25.1/ibm64linux/bin:$PATH
export PATH=$MEMBERWORK/gen010/tau2_adios2/ibm64linux/bin:$PATH
# Generate the PDB file from the header
cxxparse hdf5.h `tau_cc.sh -tau:showincludes`
```

The PDB file will contain many symbols we don't need nor want.  We can selectively generate the wrapper using a selective instrumentation file.  Create a file called `select.tau` with the contents:

```
BEGIN_INCLUDE_LIST
"#H5#"
END_INCLUDE_LIST
```

Then generate the wrapper:

```bash
# Generate the wrapper code
export TAU_MAKEFILE=$MEMBERWORK/gen010/tau2_adios2/ibm64linux/lib/Makefile.tau-adios2_hdf5-gnu-mpi-pthread-pdt
tau_wrap hdf5.h.pdb hdf5.h -o wr.cpp -w libhdf5.so -r libhdf5.so -c++ -f ./select.tau
cd hdf5_wrapper
```

Now we can compile our wrapper. Unfortunately, there is a bug in the tau_wrap code, so we have to edit the Makefile.  Change `CC=$(TAU_CC)` to `CC=$(TAU_CXX)`.  Then, change `EXTRA_FLAGS=` to `EXTRA_FLAGS=-fpermissive`.  Now compile the wrapper.

```bash
make
```

## Build the PnetCDF library wrapper

This is a less manual process, as the headers are C.

```bash
module load parallel-netcdf/1.8.1
# Has to be accessible on compute nodes
cd $MEMBERWORK/gen010
mkdir pnetcdf_wrapper
cd pnetcdf_wrapper
# Make a soft link to the library headers and libraries
ln -s ${OLCF_PARALLEL_NETCDF_ROOT}/include/*.h .
ln -s ${OLCF_PARALLEL_NETCDF_ROOT}/lib/*.a .
# Set your path to use the PDT and TAU tools
export PATH=$HOME/src/pdtoolkit-3.25.1/ibm64linux/bin:$PATH
export PATH=$MEMBERWORK/gen010/tau2_adios2/ibm64linux/bin:$PATH
# Generate the PDB file from the header
cparse pnetcdf.h `tau_cc.sh -tau:showincludes`
```

The PDB file will contain many symbols we don't need nor want.  We can selectively generate the wrapper using a selective instrumentation file.  There are also two functions declared in the header that aren't in the library.  Create a file called `select.tau` with the contents:

```
BEGIN_INCLUDE_LIST
"#ncmpi#"
END_INCLUDE_LIST

BEGIN_EXCLUDE_LIST
"#ncmpi_put_att_ubyte#"
"#ncmpi_get_att_ubyte#"
END_EXCLUDE_LIST
```

Then generate the wrapper:

```bash
# Generate the wrapper code
export TAU_MAKEFILE=$MEMBERWORK/gen010/tau2_adios2/ibm64linux/lib/Makefile.tau-adios2_hdf5-gnu-mpi-pthread-pdt
tau_wrap pnetcdf.h.pdb pnetcdf.h -o wr.c -w libpnetcdf.a libpnetcdf.a -c -f ./select.tau
cd pnetcdf_wrapper
```

Now we can compile our wrapper.

```bash
make
```

Because the PnetCDF library is a static library, the wrapping will be done at link time instead of runtime.  To link with the wrapper, change the program link in your makefile to use:

```bash
LIBS=@$(PNETCDF_WRAPPER_DIR)/link_options.tau $(shell tau_cc.sh -tau:showsharedlibs)
```

# Running the tests

The input deck was changed from 100 iterations to 20, as HDF5 1.10.5 was crashing after 22 iterations (also happened on other platforms).

To run the tests, the following submission script was used:

```bash
#!/bin/bash
# Begin LSF Directives
#BSUB -P GEN010TOOLS
#BSUB -W 10
#BSUB -nnodes 1
#BSUB -alloc_flags "smt4"
#BSUB -J tau-test
#BSUB -o tau-test.%J
#BSUB -e tau-test.%J

module unload darshan-runtime
module load gcc/8.1.1 hdf5 sz bzip2 zfp

NSETS=96
NMPIS=96
NCORES=7
NSETSNODE=6
NGPUS=0
X=12
Y=8
 
export TAU_PROFILE_FORMAT=merged
export TAU_CALLPATH=1
export TAU_CALLPATH_DEPTH=100

cmd="jsrun \
--nrs ${NSETS} \
--gpu_per_rs ${NGPUS} \
--cpu_per_rs ${NCORES} \
--rs_per_host ${NSETSNODE} \
--np ${NMPIS} \
--latency_priority CPU-CPU \
--launch_distribution cyclic \
--bind packed:1"

tau="tau_exec -T adios2_hdf5,gnu,mpi,pthread,pdt -io \
-loadlib=${MEMBERWORK}/gen010/hdf5_wrapper/hdf5_wrapper/libhdf5_wrap.so"

# Native

export TAU_PROFILE_PREFIX=native
rm -rf stream_T1.h5
$cmd $tau ${MEMBERWORK}/gen010/adios2_build_hdf5/bin/adios_iotest -a 1 \
-c ${MEMBERWORK}/gen010/hdf5_test/hdf5_500var_20steps.txt -d $X $Y \
--hdf5 -v -w -t 

# Engine

export TAU_PROFILE_PREFIX=engine
rm -rf stream_T1.h5
$cmd $tau ${MEMBERWORK}/gen010/adios2_build_hdf5/bin/adios_iotest -a 1 \
-c ${MEMBERWORK}/gen010/hdf5_test/hdf5_500var_20steps.txt -d $X $Y \
-x ${MEMBERWORK}/gen010/hdf5_test/pipe2_hdf5.xml -v -w -t

# BP4

export TAU_PROFILE_PREFIX=bp4
rm -rf stream_T1.h5
$cmd $tau ${MEMBERWORK}/gen010/adios2_build_hdf5/bin/adios_iotest -a 1 \
-c ${MEMBERWORK}/gen010/hdf5_test/hdf5_500var_20steps.txt -d $X $Y \
-x ${MEMBERWORK}/gen010/hdf5_test/pipe2_bp4.xml -v -w -t

# BP3

export TAU_PROFILE_PREFIX=bp3
rm -rf stream_T1.h5
$cmd $tau ${MEMBERWORK}/gen010/adios2_build_hdf5/bin/adios_iotest -a 1 \
-c ${MEMBERWORK}/gen010/hdf5_test/hdf5_500var_20steps.txt -d $X $Y \
-x ${MEMBERWORK}/gen010/hdf5_test/pipe2_bp3.xml -v -w -t

# PnetCDF

export TAU_PROFILE_PREFIX=pnetcdf
rm -rf testfile.nc
tau="tau_exec -T adios2_hdf5,gnu,mpi,pdt,pthread -io"

$cmd $tau ./pnetcdf_test_block -l 10 -w -x $X -y $Y -v $VARS -s $STEPS testfile.nc > wr_${WR_PROC}proc_${VARS}vars_${STEPS}steps
```

# Scaling Results

Update: because of a code change in ADIOS2, the ADIOS2 HDF5 engine had poor performance by default.  A few months ago, they made some changes in the code which makes HDF5 engine use "independent I/O" as a default option. to get high performance for this case, the method should use "collective I/O".

Enabling the "collective I/O" for HDF5 engine is done by adding the engine parameter in the "pipe2_hdf5.xml", like this:

```xml
   <io name="io_T1">
       <engine type="HDF5">
	  <parameter key="H5CollectiveMPIO" value="yes"/>
       </engine>
   </io>
```

Here are the updated results, executed on Summit with the following configurations:

```bash
# jsrun command:
cmd="jsrun -n 400 -a 1 -c 1 -r 20"
# TAU wrapper command:
tau="tau_exec -T adios2_hdf5,gnu,mpi,pthread,pdt -io -loadlib=${MEMBERWORK}/gen010/hdf5_wrapper/hdf5_wrapper/libhdf5_wrap.so"

# Native HDF5
$cmd $tau ./adios_iotest -a 1 -c ./hdf5_500var_20steps.txt -d 20 20 --hdf5 -v -w -t

# ADIOS2 HDF5 Engine
$cmd $tau ./adios_iotest -a 1 -c ./hdf5_500var_20steps.txt -d 20 20 -x ./pipe2_hdf5.xml -v -w -t

# ADIOS2 BP4 Engine
$cmd $tau ./adios_iotest -a 1 -c ./bp4_500var_20steps.txt -d 20 20 -x ./pipe2_bp4.xml -v -w -t

# ADIOS2 BP3 Engine
$cmd $tau ./adios_iotest -a 1 -c ./bp4_500var_20steps.txt -d 20 20 -x ./pipe2_bp3.xml -v -w -t

# Native PnetCDF
tau="tau_exec -T adios2_hdf5,gnu,mpi,pdt,pthread -io"
$cmd $tau ./pnetcdf_test_block -l 10 -w -x 20 -y 20 -v $VARS -s $STEPS testfile.nc > wr_${WR_PROC}proc_${VARS}vars_${STEPS}steps
```

![Comparison between methods.](images/hdf5_study/comparison-exclusive.jpg)

## HDF5 native performance:

![ParaProf view of HDF5 callpath profile.](images/hdf5_study/native-treetable.jpg)

## ADIOS2 HDF5 Engine:

![ParaProf view of HDF5 engine callpath profile.](images/hdf5_study/engine-treetable.jpg)

## ADIOS2 BP4 Engine:

![ParaProf view of BP4 engine callpath profile.](images/hdf5_study/bp4-treetable.jpg)

## ADIOS2 BP3 Engine:

![ParaProf view of BP3 engine callpath profile.](images/hdf5_study/bp3-treetable.jpg)

## PnetCDF native:

![ParaProf view of PnetCDF callpath profile.](images/hdf5_study/pnetcdf-treetable.jpg)
