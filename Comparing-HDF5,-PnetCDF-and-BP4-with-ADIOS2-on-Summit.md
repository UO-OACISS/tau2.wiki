This is an overview of how to compare different I/O engines in ADIOS2 on Summit, and the results.

# Building the software

## Building ADIOS2

The khuck/ADIOS2 fork of ORNL-ADIOS/ADIOS2 contains extra instrumentation in the adios_iotest code, no other changes from the main fork master.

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

# Running the tests


