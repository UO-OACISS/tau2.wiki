This is an overview of how to compare different I/O engines in ADIOS2 on Summit, and the results.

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

```

# Results

_Note: **Invalid results - the ADIOS2 HDF5 engine results were misconfigured** - see [Scaling Results](#scaling-results), below.  The results in this section are retained to show the type of data that can be collected._

The results show that the HDF5 implementations are dominated by calls to `MPI_File_set_view()`, `MPI_File_write_at_all()` and `MPI_File_write_at()` calls.  Here is a view comparing a profile of rank 0 from each of the three runs:

![ParaProf comparison of runs.](images/hdf5_study/comparison-inclusive.png)

## HDF5 native API:

Here is the full profile from the native HDF5 run:

```bash
FUNCTION SUMMARY (mean):
---------------------------------------------------------------------------------------
%Time    Exclusive    Inclusive       #Call      #Subrs  Inclusive Name
              msec   total msec                          usec/call 
---------------------------------------------------------------------------------------
100.0        0.269     2:11.182           1     30.0069  131182492 .TAU application
100.0          669     2:11.182    0.333333     56.4931  393546073 main 
 99.0           27     2:09.915     6.66667     7033.06   19487256 Write 
 96.0           33     2:05.907     3333.33     43333.3      37772 putHDF5Array 
 52.7        3,280     1:09.070     3333.33     48092.2      20721 herr_t H5Dset_extent(hid_t, const hsize_t *) C
 45.6       59,742       59,760     6666.67       10000       8964 MPI_File_write_at_all()
 43.7       57,305       57,305     13333.3           0       4298 MPI_File_set_view()
 43.2        2,324       56,688     3333.33       56891      17006 herr_t H5Dwrite(hid_t, hid_t, hid_t, hid_t, hid_t, const void *) C
  3.0            1        3,920     166.667     1333.33      23521 defineHDF5Array 
  3.0           28        3,914     166.667     1694.64      23489 hid_t H5Dcreate2(hid_t, const char *, hid_t, hid_t, hid_t, hid_t, hid_t) C
  2.3        2,974        2,974     3636.33           0        818 MPI_Barrier()
  2.2        2,920        2,920      161.92      161.92      18037 MPI_File_write_at()
  0.8        1,006        1,006        9798           0        103 MPI_Bcast()
  0.3          311          335    0.333333      384.09    1007786 MPI_Init()
  0.1       0.0118          186    0.333333    0.333333     559586 openStream 
  0.1            5          186    0.333333     2.33333     559550 hdf5Stream 
  0.1           91           91        6680           0         14 MPI_Allreduce()
  0.1       0.0971           85    0.333333     2.33681     255940 hid_t H5Fcreate(const char *, unsigned int, hid_t, hid_t) C
  0.1           82           84    0.333333     1.29167     254585 MPI_File_open()
  0.1           79           79           1     2.83333      79089 MPI_Comm_dup()
  0.1       0.0205           78    0.333333     1.33333     235640 herr_t H5Pset_fapl_mpio(hid_t, MPI_Comm, MPI_Info) C
  0.1         0.18           69    0.333333     333.667     209638 Close 
  0.1            1           67    0.333333     4.45486     203497 herr_t H5Fclose(hid_t) C
  0.0           29           29       20000           0          1 MPI_Type_free()
  0.0           28           28     10500.7     1.66667          3 herr_t H5open() C
  0.0           28           28     3500.33           0          8 hid_t H5Pcreate(hid_t) C
  0.0           28           28     16587.7           0          2 MPI_Status_set_elements()
  0.0           25           26     3500.33    0.333333          7 herr_t H5Pclose(hid_t) C
  0.0           21           21     16666.7           0          1 MPI_Type_commit()
  0.0           16           16     139.979           0        120 write()
  0.0           16           16     6833.33           0          2 herr_t H5Sclose(hid_t) C
  0.0           11           11     3333.33           0          3 hid_t H5Dget_space(hid_t) C
  0.0           10           10     6666.67           0          2 MPI_Type_create_struct()
  0.0            9            9     3333.33           0          3 herr_t H5Pset_dxpl_mpio(hid_t, H5FD_mpio_xfer_t) C
  0.0            8            8     3333.33           0          3 MPI_Type_create_hindexed()
  0.0            8            8        3500           0          2 hid_t H5Screate_simple(int, const hsize_t *, const hsize_t *) C
  0.0            6            6     3333.33           0          2 herr_t H5Sselect_hyperslab(hid_t, H5S_seloper_t, const hsize_t *, const hsize_t *, const hsize_t *, const hsize_t *) C
  0.0            6            6     3333.33           0          2 MPI_Type_contiguous()
  0.0            5            5     3333.33           0          2 MPI_Type_create_hvector()
  0.0            5            5     3333.33           0          2 MPI_Type_vector()
  0.0            5            5     3333.33           0          2 fillArray 
  0.0            3            3    0.333333           0      11384 MPI_Finalize()
  0.0            3            3     23.6285           0        135 open()
  0.0            3            3     111.062           0         27 fopen()
  0.0            2            2     3333.33           0          1 MPI_Type_get_extent()
  0.0            1            1     166.667           0          9 herr_t H5Dclose(hid_t) C
  0.0            1            1     83.3542           0         14 read()
  0.0            1            1      23.059           0         44 close()
  0.0        0.902        0.902     166.667           0          5 herr_t H5Pset_chunk(hid_t, int, const hsize_t *) C
  0.0        0.592        0.592     3.73611           0        158 fopen64()
  0.0        0.521        0.521     222.118           0          2 fwrite()
  0.0        0.133        0.464    0.333333    0.333333       1391 MPI_File_close()
  0.0        0.401        0.401           1           0        401 socket()
  0.0        0.297        0.318    0.333333    0.944444        953 MPI_Comm_split()
  0.0        0.228        0.228     17.7951           0         13 fclose()
  0.0        0.187        0.187    0.666667           0        280 MPI_Comm_free()
  0.0        0.113        0.113     3.33333           0         34 writev()
  0.0     0.000222         0.11  0.00694444   0.0138889      15804 MPI_File_get_size()
  0.0         0.11         0.11   0.0138889           0       7886 lseek()
  0.0       0.0763       0.0763           3           0         25 fscanf()
  0.0       0.0534       0.0534    0.666667           0         80 recv()
  0.0       0.0318       0.0318    0.333333           0         95 connect()
  0.0       0.0278       0.0278    0.666667           0         42 pthread_create
  0.0       0.0207       0.0207    0.333333           0         62 send()
  0.0       0.0185       0.0185    0.888889           0         21 fseek()
  0.0       0.0164       0.0164           1           0         16 hid_t H5FD_mpio_init() C
  0.0       0.0143       0.0143           1           0         14 MPI_Comm_rank()
  0.0       0.0138       0.0138    0.666667    0.333333         21 hid_t H5FD_sec2_init() C
  0.0        0.013        0.013    0.666667           0         20 MPI_Comm_set_errhandler()
  0.0       0.0124       0.0124    0.666667           0         19 MPI_Comm_size()
  0.0       0.0119       0.0119     2.66667           0          4 lseek64()
  0.0       0.0114       0.0114    0.666667           0         17 MPI_Finalized()
  0.0      0.00874      0.00874    0.333333           0         26 rewind()
  0.0      0.00725      0.00725    0.333333           0         22 herr_t H5check_version(unsigned int, unsigned int, unsigned int) C
  0.0       0.0069       0.0069    0.333333           0         21 MPI_Comm_set_attr()
  0.0      0.00674      0.00674    0.333333           0         20 MPI_Comm_create_keyval()
  0.0      0.00571      0.00571    0.333333           0         17 createGroup 
  0.0      0.00443      0.00443    0.333333           0         13 MPI_Comm_free_keyval()
  0.0            0            0    0.666667     22.5764          0 progress_engine
```

Here is a ParaProf view of the same data:

![ParaProf view of native exclusive times.](images/hdf5_study/native-exclusive.png)
![ParaProf view of native nested inclusive times.](images/hdf5_study/native-treetable.png)

## HDF5 engine from ADIOS2:

Here is the full profile from the ADIOS2 HDF5 engine run:

```bash
FUNCTION SUMMARY (mean):
---------------------------------------------------------------------------------------
%Time    Exclusive    Inclusive       #Call      #Subrs  Inclusive Name
              msec   total msec                          usec/call 
---------------------------------------------------------------------------------------
100.0      -0.0617     2:56.588           1          30  176588422 .TAU application
100.0          669     2:56.588    0.333333     62.5104  529764837 main 
 99.3        0.248     2:55.407     6.66667     6.66667   26311055 Write 
 99.3           27     2:55.406     6.66667     7053.06   26311018 writeADIOS 
 91.3           49     2:41.184     3333.33       36673      48355 putADIOSArray 
 85.8     2:31.549     2:31.597     33376.7     33333.7       4542 MPI_File_write_at()
 85.5           54     2:30.943     3333.33     33333.3      45283 herr_t H5Dwrite(hid_t, hid_t, hid_t, hid_t, hid_t, const void *) C
  8.0       14,086       14,086     13.3333           0    1056450 MPI_Allreduce()
  5.7          100       10,110     3333.33     38.1493       3033 hid_t H5Dcreate2(hid_t, const char *, hid_t, hid_t, hid_t, hid_t, hid_t) C
  5.5        9,693        9,693          15           0     646222 MPI_Barrier()
  0.2            7          344    0.333333      21.559    1032517 herr_t H5Fclose(hid_t) C
  0.1          119          141    0.333333     380.267     425839 MPI_Init()
  0.0           47           47     33333.7           0          1 MPI_Status_set_elements() [THROTTLED]
  0.0           32           42     6.66667     6333.33       6423 IO::GetAvailableVariables
  0.0       0.0122           22    0.333333    0.333333      66507 openStream 
  0.0       0.0128           22    0.333333    0.333333      66471 adiosStream 
  0.0        0.587           22    0.333333          10      66432 IO::Open
  0.0           19           19     6666.67           0          3 hid_t H5Screate_simple(int, const hsize_t *, const hsize_t *) C
  0.0           18           18        6667           0          3 herr_t H5Sclose(hid_t) C
  0.0           17           17     139.948           0        121 write()
  0.0           14           14     1.33333     3.77778      11094 MPI_Comm_dup()
  0.0           13           13        6500           0          2 IO::InquireVariable
  0.0           12           12     3333.33           0          4 herr_t H5Dclose(hid_t) C
  0.0            9            9     3333.33           0          3 hid_t H5Dget_space(hid_t) C
  0.0       0.0987            6    0.333333     2.33681      20614 hid_t H5Fcreate(const char *, unsigned int, hid_t, hid_t) C
  0.0            3            6    0.333333     1.29167      19223 MPI_File_open()
  0.0            6            6     3333.33           0          2 herr_t H5Sselect_hyperslab(hid_t, H5S_seloper_t, const hsize_t *, const hsize_t *, const hsize_t *, const hsize_t *) C
  0.0            5            5     3333.33           0          2 fillArray 
  0.0            5            5        3337           0          2 herr_t H5open() C
  0.0            4            4     3167.67           0          2 IO::other
  0.0            3            3     24.0035           0        162 open()
  0.0            3            3     8.33333           0        407 MPI_Bcast()
  0.0            2            2      110.17           0         22 fopen()
  0.0            2            2    0.333333           0       6461 MPI_Finalize()
  0.0       0.0186            1    0.333333     1.33333       4343 herr_t H5Pset_fapl_mpio(hid_t, MPI_Comm, MPI_Info) C
  0.0        0.503            1     166.667     166.667          7 defineADIOSArray 
  0.0        0.745        0.745     23.3924           0         32 close()
  0.0         0.61         0.61     166.667           0          4 IO::DefineVariable
  0.0        0.522        0.522           1           0        522 socket()
  0.0        0.507        0.507     221.677           0          2 fwrite()
  0.0         0.39        0.411    0.333333    0.944444       1232 MPI_Comm_split()
  0.0        0.359        0.359     6.66667           0         54 hid_t H5Gcreate2(hid_t, const char *, hid_t, hid_t, hid_t) C
  0.0        0.285        0.356    0.333333    0.333333       1069 MPI_File_close()
  0.0        0.246        0.284    0.666667     1.66667        426 hid_t H5Tcreate(H5T_class_t, size_t) C
  0.0        0.268        0.268           1           0        268 MPI_Comm_free()
  0.0        0.215        0.215     16.9062           0         13 fclose()
  0.0        0.192        0.192    0.666667           0        288 recv()
  0.0        0.155        0.155          28           0          6 read()
  0.0        0.154        0.154     3.73958           0         41 fopen64()
  0.0       0.0245        0.114    0.666667    0.333333        171 herr_t H5Pclose(hid_t) C
  0.0        0.112        0.112     3.33333           0         34 writev()
  0.0        0.076        0.076           3           0         25 fscanf()
  0.0        0.051        0.051           7           0          7 IO::GetAvailableAttributes
  0.0       0.0381       0.0381     6.66667           0          6 herr_t H5Gclose(hid_t) C
  0.0       0.0282       0.0282    0.333333           0         85 connect()
  0.0       0.0262       0.0262    0.666667           0         39 pthread_create
  0.0     0.000267       0.0256  0.00694444   0.0138889       3686 MPI_File_get_size()
  0.0       0.0253       0.0253   0.0138889           0       1824 lseek()
  0.0       0.0232       0.0232     1.66667           0         14 MPI_Finalized()
  0.0       0.0218       0.0218     2.33333           0          9 MPI_Comm_rank()
  0.0       0.0201       0.0201    0.333333           0         60 send()
  0.0       0.0197       0.0197    0.333333           0         59 hid_t H5Acreate2(hid_t, const char *, hid_t, hid_t, hid_t, hid_t) C
  0.0       0.0172       0.0172           1           0         17 MPI_Comm_size()
  0.0       0.0167       0.0167           1           0         17 hid_t H5FD_mpio_init() C
  0.0       0.0154       0.0154    0.666667           0         23 hid_t H5Pcreate(hid_t) C
  0.0       0.0137       0.0137    0.666667    0.333333         21 hid_t H5FD_sec2_init() C
  0.0       0.0131       0.0131    0.666667           0         20 MPI_Comm_set_errhandler()
  0.0       0.0128       0.0128    0.333333           0         38 createGroup 
  0.0       0.0124       0.0124     2.66667           0          5 lseek64()
  0.0       0.0105       0.0105     1.33333           0          8 herr_t H5Tinsert(hid_t, const char *, size_t, hid_t) C
  0.0      0.00914      0.00914    0.333333           0         27 rewind()
  0.0      0.00784      0.00784    0.666667           0         12 size_t H5Tget_size(hid_t) C
  0.0       0.0073       0.0073    0.333333           0         22 herr_t H5check_version(unsigned int, unsigned int, unsigned int) C
  0.0      0.00725      0.00725    0.333333           0         22 herr_t H5Awrite(hid_t, hid_t, const void *) C
  0.0      0.00687      0.00687    0.333333           0         21 MPI_Comm_set_attr()
  0.0      0.00682      0.00682    0.333333           0         20 hid_t H5Screate(H5S_class_t) C
  0.0      0.00681      0.00681    0.333333           0         20 MPI_Comm_create_keyval()
  0.0      0.00589      0.00589    0.333333           0         18 herr_t H5Aclose(hid_t) C
  0.0      0.00439      0.00439    0.333333           0         13 MPI_Comm_free_keyval()
  0.0            0            0    0.666667     22.5451          0 progress_engine 
```

Here is a ParaProf view of the same data:

![ParaProf view of HDF5 engine exclusive times.](images/hdf5_study/engine-exclusive.png)
![ParaProf view of HDF5 engine nested inclusive times.](images/hdf5_study/engine-treetable.png)

## ADIOS2 BP4 engine:

Here is the full profile from the ADIOS2 BP4 engine run:

```bash
FUNCTION SUMMARY (mean):
---------------------------------------------------------------------------------------
%Time    Exclusive    Inclusive       #Call      #Subrs  Inclusive Name
              msec   total msec                          usec/call 
---------------------------------------------------------------------------------------
100.0      -0.0604        1,088           1          30    1088226 .TAU application
100.0          669        1,088    0.333333     59.5104    3264254 main 
 26.3         0.05          286     6.66667     6.66667      42926 Write 
 26.3           20          286     6.66667     7053.06      42919 writeADIOS 
  9.0           97           97     13.3333           0       7317 MPI_Allreduce()
  7.3           56           79    0.333333     380.326     238466 MPI_Init()
  5.3           57           57           7           0       8225 MPI_Barrier()
  3.9           31           42     6.66667     6333.33       6356 IO::GetAvailableVariables
  3.6       0.0549           38     6.66667     13.3333       5824 BP4Writer::EndStep
  2.9           21           31     6.66667     6666.67       4789 BP4Writer::PerformPuts
  2.5        0.012           26    0.333333    0.333333      80672 openStream 
  2.5       0.0125           26    0.333333    0.333333      80636 adiosStream 
  2.5       0.0267           26    0.333333     2.33333      80598 IO::Open
  2.3           19           24     3333.33     3333.33          7 putADIOSArray 
  2.0           21           21    0.333333           0      64761 MPI_Finalize()
  1.7           18           18     146.785           0        126 write()
  1.5           16           16     9833.33           0          2 IO::InquireVariable
  1.3       0.0881           14    0.333333     1.01042      43154 BP4Writer::Open
  1.2           12           12     22.2049           0        575 open()
  1.2           12           12    0.666667     1.88889      19103 MPI_Comm_dup()
  0.9            9            9        6501           0          2 IO::other
  0.6        0.137            6     6.66667     13.3333       1027 BP4Writer::Flush
  0.5            5            5     3333.33           0          2 fillArray 
  0.5            1            5           7     60.2188        730 BP4Writer::WriteCollectiveMetadataFile
  0.3            2            2           7           0        429 MPI_Gatherv()
  0.3       0.0149            2    0.333333     1.34028       8775 BP4Writer::Close
  0.2            2            2      110.17           0         23 fopen()
  0.2            2            2           7           0        363 MPI_Gather()
  0.2       0.0131            2    0.333333     1.67708       6527 BP4Writer::WriteProfilingJSONFile
  0.1       0.0725            1           7     6.66667        230 BP4Writer::WriteData
  0.1            1            1     22.3958           0         61 close()
  0.1        0.493            1     166.667     166.667          7 defineADIOSArray 
  0.1        0.677        0.697    0.333333    0.944444       2092 MPI_Comm_split()
  0.1        0.601        0.601     166.667           0          4 IO::DefineVariable
  0.0        0.499        0.499           1           0        499 socket()
  0.0        0.492        0.492     221.677           0          2 fwrite()
  0.0        0.377        0.377    0.666667           0        566 MPI_Bcast()
  0.0         0.22         0.22     3.74306           0         59 fopen64()
  0.0        0.213        0.213     16.9097           0         13 fclose()
  0.0        0.208        0.208     32.6562           0          6 read()
  0.0        0.131        0.131    0.666667           0        197 recv()
  0.0         0.11         0.11     3.33681           0         33 writev()
  0.0        0.107        0.107    0.333333           0        320 MPI_Comm_free()
  0.0       0.0761       0.0761           3           0         25 fscanf()
  0.0       0.0687       0.0687     36.3333           0          2 MPI_Comm_rank()
  0.0       0.0357       0.0357     14.3333           0          2 MPI_Comm_size()
  0.0       0.0276       0.0276    0.333333           0         83 connect()
  0.0       0.0263       0.0263    0.666667           0         39 pthread_create
  0.0         0.02         0.02    0.333333           0         60 send()
  0.0       0.0183       0.0183     6.66667           0          3 BP4Writer::BeginStep
  0.0       0.0162       0.0162     1.33333           0         12 MPI_Finalized()
  0.0       0.0123       0.0123     2.66667           0          5 lseek64()
  0.0       0.0101       0.0101    0.333333           0         30 createGroup 
  0.0       0.0086       0.0086    0.333333           0         26 rewind()
  0.0     0.000205     0.000205   0.0694444           0          3 BP4Writer::PopulateMetadataIndexFileContent
  0.0     6.25E-05     6.25E-05  0.00694444           0          9 lseek()
  0.0            0            0    0.666667     22.5694          0 progress_engine
```

Here is a ParaProf view of the same data:

![ParaProf view of BP4 exclusive times.](images/hdf5_study/bp4-exclusive.png)
![ParaProf view of BP4 nested inclusive times.](images/hdf5_study/bp4-treetable.png)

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
$cmd $tau ./adios_iotest -a 1 -c ./bp4_500var_20steps.txt -d 20 20 -x ./pipe2_bp4.xml -v -w -t

# ADIOS2 HDF5 Engine
$cmd $tau ./adios_iotest -a 1 -c ./hdf5_500var_20steps.txt -d 20 20 -x ./pipe2_hdf5.xml -v -w -t

# ADIOS2 BP4 Engine
$cmd $tau ./adios_iotest -a 1 -c ./hdf5_500var_20steps.txt -d 20 20 --hdf5 -v -w -t
```

![Comparison between methods.](images/hdf5_study/comparison-exclusive.jpg)

## HDF5 native performance:

![ParaProf view of HDF5 callpath profile.](images/hdf5_study/native-treetable.jpg)

## ADIOS2 HDF5 Engine:

![ParaProf view of HDF5 callpath profile.](images/hdf5_study/engine-treetable.jpg)

## ADIOS2 BP4 Engine:

![ParaProf view of HDF5 callpath profile.](images/hdf5_study/bp4-treetable.jpg)
