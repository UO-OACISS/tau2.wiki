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

The input deck was changed from 100 iterations to 20, as HDF5 1.10.5 was crashing after 22 iterations (also happened on other platforms).  Also, the input configuration was changed to write to the NVME on Summit.

To run the tests, the following submission script was used:

```bash
#!/bin/bash
# Begin LSF Directives
#BSUB -P GEN010TOOLS
#BSUB -W 10
#BSUB -nnodes 1
#BSUB -alloc_flags "NVME"
#BSUB -J tau-test
#BSUB -o tau-test.%J
#BSUB -e tau-test.%J

module unload darshan-runtime
module load gcc/8.1.1 hdf5 sz bzip2 zfp

NSETS=6
NMPIS=6
NCORES=7
NSETSNODE=6
NGPUS=0
X=3
Y=2
 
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
jsrun -n 1 rm -rf /mnt/bb/$USER/stream_T1.h5
$cmd $tau ${MEMBERWORK}/gen010/adios2_build_hdf5/bin/adios_iotest -a 1 \
-c ${MEMBERWORK}/gen010/hdf5_test/hdf5_500var_20steps.txt -d $X $Y \
--hdf5 -v -w -t 

# Engine

export TAU_PROFILE_PREFIX=engine
jsrun -n 1 rm -rf /mnt/bb/$USER/stream_T1.h5
$cmd $tau ${MEMBERWORK}/gen010/adios2_build_hdf5/bin/adios_iotest -a 1 \
-c ${MEMBERWORK}/gen010/hdf5_test/hdf5_500var_20steps.txt -d $X $Y \
-x ${MEMBERWORK}/gen010/hdf5_test/pipe2_hdf5.xml -v -w -t

# BP4

export TAU_PROFILE_PREFIX=bp4
jsrun -n 1 rm -rf /mnt/bb/$USER/stream_T1.h5
$cmd $tau ${MEMBERWORK}/gen010/adios2_build_hdf5/bin/adios_iotest -a 1 \
-c ${MEMBERWORK}/gen010/hdf5_test/hdf5_500var_20steps.txt -d $X $Y \
-x ${MEMBERWORK}/gen010/hdf5_test/pipe2_bp4.xml -v -w -t

# Cleanup the NVMe
jsrun -n 1 rm -rf /mnt/bb/$USER/stream_T1.h5
```

# Results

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
100.0        0.138        2,003           1          30    2003099 .TAU application
100.0          669        2,002    0.333333     688.889    6008365 main 
 60.0           28        1,202     6.66667     9728.89     180313 Write 
 53.8           31        1,077     3333.33     43333.3        323 putHDF5Array 
 25.1          112          503     3333.33     38769.6        151 herr_t H5Dset_extent(hid_t, const hsize_t *) C
 21.7           81          434     3333.33     56666.7        130 herr_t H5Dwrite(hid_t, hid_t, hid_t, hid_t, hid_t, const void *) C
 15.5          310          310     13333.3           0         23 MPI_File_set_view()
 13.9          265          277     6666.67       10000         42 MPI_File_write_at_all()
  5.2           89          103    0.333333     331.556     310490 MPI_Init()
  2.8           56           56     3413.33           0         17 MPI_Barrier()
  2.0            1           39     166.667     1333.33        238 defineHDF5Array 
  1.7           11           34     166.667     1675.33        207 hid_t H5Dcreate2(hid_t, const char *, hid_t, hid_t, hid_t, hid_t, hid_t) C
  1.7           34           34        4618           0          7 MPI_Bcast()
  1.6           31           31        6680           0          5 MPI_Allreduce()
  1.4           27           27       20000           0          1 MPI_Type_free()
  1.3           26           26     3500.33           0          8 hid_t H5Pcreate(hid_t) C
  1.2           23           24     10500.7     1.66667          2 herr_t H5open() C
  1.2           23           23     3500.33    0.333333          7 herr_t H5Pclose(hid_t) C
  1.0           20           20     16666.7           0          1 MPI_Type_commit()
  0.9       0.0129           18    0.333333    0.333333      54356 openStream 
  0.9            1           18    0.333333     2.33333      54318 hdf5Stream 
  0.8           16           16     6833.33           0          2 herr_t H5Sclose(hid_t) C
  0.8           15           15     12500.7           0          1 MPI_Status_set_elements()
  0.8           14           15     818.722     818.722         19 MPI_File_write_at()
  0.5           10           10     3333.33           0          3 hid_t H5Dget_space(hid_t) C
  0.5            9            9     6666.67           0          1 MPI_Type_create_struct()
  0.4            8            8     3333.33           0          3 herr_t H5Pset_dxpl_mpio(hid_t, H5FD_mpio_xfer_t) C
  0.4            7            7        3500           0          2 hid_t H5Screate_simple(int, const hsize_t *, const hsize_t *) C
  0.4            7            7     3547.22           0          2 fwrite()
  0.4            7            7     3333.33           0          2 MPI_Type_create_hindexed()
  0.3            6            6     88.2778           0         78 write()
  0.3            6            6     3333.33           0          2 herr_t H5Sselect_hyperslab(hid_t, H5S_seloper_t, const hsize_t *, const hsize_t *, const hsize_t *, const hsize_t *) C
  0.3            6            6     3333.33           0          2 MPI_Type_contiguous()
  0.3        0.293            5    0.333333     333.667      17223 Close 
  0.3            5            5     3333.33           0          2 fillArray 
  0.3            5            5     3333.33           0          2 MPI_Type_vector()
  0.3            5            5     3333.33           0          2 MPI_Type_create_hvector()
  0.2       0.0939            4    0.333333     2.38889      12128 hid_t H5Fcreate(const char *, unsigned int, hid_t, hid_t) C
  0.2            1            3    0.333333     80.8889      11344 herr_t H5Fclose(hid_t) C
  0.2            3            3    0.333333         1.5      10982 MPI_File_open()
  0.2            3            3     111.111           0         29 fopen()
  0.1            2            2     3333.33           0          1 MPI_Type_get_extent()
  0.1            1            1     166.667           0          8 herr_t H5Dclose(hid_t) C
  0.1            1            1     23.8889           0         50 open()
  0.1            1            1     81.2222           0         12 read()
  0.0        0.877        0.877     166.667           0          5 herr_t H5Pset_chunk(hid_t, int, const hsize_t *) C
  0.0        0.857        0.857    0.333333           0       2572 MPI_Finalize()
  0.0        0.707        0.707     23.1111           0         31 close()
  0.0        0.622        0.687           1     2.83333        687 MPI_Comm_dup()
  0.0        0.498        0.498     4.77778           0        104 fopen64()
  0.0        0.497        0.497           1           0        497 socket()
  0.0        0.262        0.262     18.8333           0         14 fclose()
  0.0       0.0187        0.249    0.333333     1.33333        748 herr_t H5Pset_fapl_mpio(hid_t, MPI_Comm, MPI_Info) C
  0.0        0.204        0.226    0.333333    0.944444        677 MPI_Comm_split()
  0.0         0.18         0.18    0.666667           0        270 MPI_Comm_free()
  0.0        0.167        0.167    0.888889           0        188 fseek()
  0.0        0.143        0.153    0.333333    0.333333        459 MPI_File_close()
  0.0        0.107        0.107     3.33333           0         32 writev()
  0.0       0.0754       0.0754           3           0         25 fscanf()
  0.0       0.0715       0.0715    0.666667           0        107 recv()
  0.0       0.0289       0.0289    0.666667           0         43 pthread_create
  0.0       0.0251       0.0251    0.333333           0         75 connect()
  0.0       0.0193       0.0193    0.333333           0         58 send()
  0.0       0.0147       0.0147           1           0         15 MPI_Comm_rank()
  0.0       0.0139       0.0139    0.666667    0.333333         21 hid_t H5FD_sec2_init() C
  0.0       0.0135       0.0135           1           0         14 hid_t H5FD_mpio_init() C
  0.0       0.0126       0.0126     2.66667           0          5 lseek64()
  0.0       0.0125       0.0125    0.666667           0         19 MPI_Finalized()
  0.0      0.00878       0.0117    0.111111    0.222222        106 MPI_File_get_size()
  0.0       0.0117       0.0117    0.666667           0         18 MPI_Comm_set_errhandler()
  0.0       0.0107       0.0107    0.666667           0         16 MPI_Comm_size()
  0.0       0.0085       0.0085    0.333333           0         26 rewind()
  0.0        0.008        0.008    0.333333           0         24 MPI_Comm_set_attr()
  0.0      0.00661      0.00661    0.333333           0         20 MPI_Comm_create_keyval()
  0.0      0.00644      0.00644    0.333333           0         19 herr_t H5check_version(unsigned int, unsigned int, unsigned int) C
  0.0      0.00561      0.00561    0.333333           0         17 MPI_Comm_free_keyval()
  0.0      0.00556      0.00556    0.333333           0         17 createGroup 
  0.0      0.00294      0.00294    0.222222           0         13 lseek()
  0.0            0            0    0.666667     19.8333          0 progress_engine 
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
100.0      -0.0523        1,945           1          30    1945327 .TAU application
100.0          670        1,945    0.333333     695.167    5835534 main 
 60.9        0.241        1,185     6.66667     6.66667     177809 Write 
 60.9           29        1,185     6.66667     9748.89     177773 writeADIOS 
 53.9           47        1,048     3333.33       36673        315 putADIOSArray 
 42.1           46          819     3333.33     33333.3        246 herr_t H5Dwrite(hid_t, hid_t, hid_t, hid_t, hid_t, const void *) C
 40.4          751          786     34027.3     33333.7         23 MPI_File_write_at()
  5.4           95          105     3333.33     400.389         32 hid_t H5Dcreate2(hid_t, const char *, hid_t, hid_t, hid_t, hid_t, hid_t) C
  2.9           45           57    0.333333     327.278     171008 MPI_Init()
  2.7           51           51          15           0       3462 MPI_Barrier()
  2.2           32           43     6.66667     6333.33       6461 IO::GetAvailableVariables
  1.8           34           34     33333.7           0          1 MPI_Status_set_elements() [THROTTLED]
  1.0           19           19     6666.67           0          3 hid_t H5Screate_simple(int, const hsize_t *, const hsize_t *) C
  0.9           16           16        6667           0          2 herr_t H5Sclose(hid_t) C
  0.8            7           15    0.333333     309.944      46179 herr_t H5Fclose(hid_t) C
  0.7       0.0132           13    0.333333    0.333333      41264 openStream 
  0.7       0.0133           13    0.333333    0.333333      41225 adiosStream 
  0.7        0.355           13    0.333333          10      41185 IO::Open
  0.7           13           13        6500           0          2 IO::InquireVariable
  0.6           11           11     3333.33           0          3 herr_t H5Dclose(hid_t) C
  0.6           11           11     1.33333     3.77778       8495 MPI_Comm_dup()
  0.5            8            8     3333.33           0          3 hid_t H5Dget_space(hid_t) C
  0.4            8            8     3546.83           0          2 fwrite()
  0.4            7            7     88.1667           0         88 write()
  0.3            6            6     3333.33           0          2 herr_t H5Sselect_hyperslab(hid_t, H5S_seloper_t, const hsize_t *, const hsize_t *, const hsize_t *, const hsize_t *) C
  0.3            5            5     3333.33           0          2 fillArray 
  0.3            4            4     3167.67           0          2 IO::other
  0.2            4            4        3337           0          1 herr_t H5open() C
  0.1       0.0938            2    0.333333     2.38889       6055 hid_t H5Fcreate(const char *, unsigned int, hid_t, hid_t) C
  0.1            1            1     13.3333           0        139 MPI_Allreduce()
  0.1            1            1    0.333333         1.5       4917 MPI_File_open()
  0.1            1            1     110.222           0         12 fopen()
  0.1        0.569            1     166.667     166.667          8 defineADIOSArray 
  0.0         0.85         0.85    0.333333           0       2549 MPI_Finalize()
  0.0        0.747        0.747     23.8889           0         31 open()
  0.0        0.695        0.695     166.667           0          4 IO::DefineVariable
  0.0        0.647        0.647     23.4444           0         28 close()
  0.0        0.625        0.625     8.33333           0         75 MPI_Bcast()
  0.0        0.385        0.385           1           0        385 socket()
  0.0       0.0176        0.331    0.333333     1.33333        992 herr_t H5Pset_fapl_mpio(hid_t, MPI_Comm, MPI_Info) C
  0.0        0.311        0.311     6.66667           0         47 hid_t H5Gcreate2(hid_t, const char *, hid_t, hid_t, hid_t) C
  0.0        0.275        0.296    0.333333    0.944444        889 MPI_Comm_split()
  0.0        0.252        0.292    0.666667     1.66667        439 hid_t H5Tcreate(H5T_class_t, size_t) C
  0.0        0.262        0.262           1           0        262 MPI_Comm_free()
  0.0        0.257        0.257     4.83333           0         53 fopen64()
  0.0        0.231        0.231          18           0         13 fclose()
  0.0        0.206        0.216    0.333333    0.333333        648 MPI_File_close()
  0.0        0.152        0.152          28           0          5 read()
  0.0        0.116        0.116    0.333333           0        347 connect()
  0.0        0.114        0.114     3.33333           0         34 writev()
  0.0       0.0221         0.11    0.666667    0.333333        164 herr_t H5Pclose(hid_t) C
  0.0       0.0747       0.0747           3           0         25 fscanf()
  0.0       0.0478       0.0478           7           0          7 IO::GetAvailableAttributes
  0.0       0.0328       0.0328     6.66667           0          5 herr_t H5Gclose(hid_t) C
  0.0       0.0255       0.0255    0.666667           0         38 pthread_create
  0.0       0.0224       0.0224     1.66667           0         13 MPI_Finalized()
  0.0       0.0223       0.0223     2.33333           0         10 MPI_Comm_rank()
  0.0       0.0201       0.0201    0.333333           0         60 send()
  0.0       0.0168       0.0168    0.666667           0         25 recv()
  0.0       0.0165       0.0165           1           0         16 MPI_Comm_size()
  0.0       0.0164       0.0164    0.333333           0         49 hid_t H5Acreate2(hid_t, const char *, hid_t, hid_t, hid_t, hid_t) C
  0.0       0.0147       0.0147    0.666667           0         22 hid_t H5Pcreate(hid_t) C
  0.0       0.0143       0.0143           1           0         14 hid_t H5FD_mpio_init() C
  0.0        0.014        0.014    0.666667    0.333333         21 hid_t H5FD_sec2_init() C
  0.0       0.0128       0.0128    0.666667           0         19 MPI_Comm_set_errhandler()
  0.0       0.0122       0.0122     2.66667           0          5 lseek64()
  0.0      0.00872       0.0108    0.111111    0.222222         98 MPI_File_get_size()
  0.0       0.0102       0.0102    0.333333           0         31 createGroup 
  0.0      0.00928      0.00928     1.33333           0          7 herr_t H5Tinsert(hid_t, const char *, size_t, hid_t) C
  0.0      0.00906      0.00906    0.333333           0         27 rewind()
  0.0      0.00811      0.00811    0.333333           0         24 hid_t H5Screate(H5S_class_t) C
  0.0      0.00794      0.00794    0.333333           0         24 herr_t H5Awrite(hid_t, hid_t, const void *) C
  0.0      0.00728      0.00728    0.333333           0         22 MPI_Comm_create_keyval()
  0.0      0.00717      0.00717    0.333333           0         22 MPI_Comm_set_attr()
  0.0      0.00711      0.00711    0.666667           0         11 size_t H5Tget_size(hid_t) C
  0.0      0.00683      0.00683    0.333333           0         20 herr_t H5Aclose(hid_t) C
  0.0      0.00661      0.00661    0.333333           0         20 herr_t H5check_version(unsigned int, unsigned int, unsigned int) C
  0.0      0.00528      0.00528    0.333333           0         16 MPI_Comm_free_keyval()
  0.0      0.00211      0.00211    0.222222           0         10 lseek()
  0.0            0            0    0.666667     19.7222          0 progress_engine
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
100.0      0.00117        1,018           1          30    1018370 .TAU application
100.0          670        1,018    0.333333     692.167    3054651 main 
 19.2       0.0504          195     6.66667     6.66667      29302 Write 
 19.2           23          195     6.66667     9748.89      29295 writeADIOS 
 13.6          120          138    0.333333     327.611     416320 MPI_Init()
  4.5           46           46           7           0       6592 MPI_Barrier()
  4.2           31           42     6.66667     6333.33       6374 IO::GetAvailableVariables
  3.7       0.0551           37     6.66667     13.3333       5625 BP4Writer::EndStep
  3.1           21           32     6.66667     6666.67       4804 BP4Writer::PerformPuts
  2.5           19           25     3333.33     3333.33          8 putADIOSArray 
  1.7           16           16     9833.33           0          2 IO::InquireVariable
  1.0       0.0136           10    0.333333    0.333333      30746 openStream 
  1.0       0.0147           10    0.333333    0.333333      30706 adiosStream 
  1.0        0.022           10    0.333333     2.33333      30662 IO::Open
  1.0           10           10    0.666667     1.88889      15107 MPI_Comm_dup()
  1.0            9            9        6501           0          2 IO::other
  0.8            8            8        97.5           0         85 write()
  0.8            8            8     110.222           0         73 fopen()
  0.8            7            7     3546.83           0          2 fwrite()
  0.7            7            7     13.3333           0        566 MPI_Allreduce()
  0.5        0.134            5     6.66667     13.3333        813 BP4Writer::Flush
  0.5            5            5     3333.33           0          2 fillArray 
  0.5            2            4           7        63.5        667 BP4Writer::WriteCollectiveMetadataFile
  0.2            2            2           7           0        306 MPI_Gatherv()
  0.1        0.577            1     166.667     166.667          8 defineADIOSArray 
  0.1        0.875        0.875     22.0556           0         40 open()
  0.1        0.771        0.771    0.333333           0       2313 MPI_Finalize()
  0.1        0.698        0.698     166.667           0          4 IO::DefineVariable
  0.1        0.645        0.645        22.5           0         29 close()
  0.1       0.0737        0.635           7     6.66667         91 BP4Writer::WriteData
  0.0        0.452        0.452           1           0        452 socket()
  0.0       0.0746        0.364    0.333333     1.16667       1093 BP4Writer::Open
  0.0        0.292        0.292           7           0         42 MPI_Gather()
  0.0        0.259         0.28    0.333333    0.944444        840 MPI_Comm_split()
  0.0        0.274        0.274    0.666667           0        411 MPI_Bcast()
  0.0        0.224        0.224     18.0556           0         12 fclose()
  0.0        0.221        0.221          37           0          6 read()
  0.0        0.207        0.207     4.88889           0         42 fopen64()
  0.0       0.0157        0.117    0.333333     1.44444        352 BP4Writer::Close
  0.0         0.11         0.11     3.38889           0         32 writev()
  0.0       0.0903       0.0903    0.333333           0        271 MPI_Comm_free()
  0.0       0.0859       0.0859           3           0         29 fscanf()
  0.0       0.0733       0.0733     36.3333           0          2 MPI_Comm_rank()
  0.0       0.0134       0.0728    0.333333     1.83333        218 BP4Writer::WriteProfilingJSONFile
  0.0       0.0354       0.0354     14.3333           0          2 MPI_Comm_size()
  0.0       0.0262       0.0262    0.666667           0         39 pthread_create
  0.0       0.0228       0.0228     6.66667           0          3 BP4Writer::BeginStep
  0.0       0.0212       0.0212    0.333333           0         64 connect()
  0.0       0.0197       0.0197    0.333333           0         59 send()
  0.0       0.0184       0.0184    0.666667           0         28 recv()
  0.0       0.0166       0.0166     1.33333           0         12 MPI_Finalized()
  0.0       0.0124       0.0124     2.66667           0          5 lseek64()
  0.0       0.0104       0.0104    0.333333           0         31 createGroup 
  0.0      0.00883      0.00883    0.333333           0         27 rewind()
  0.0      0.00317      0.00317     1.11111           0          3 BP4Writer::PopulateMetadataIndexFileContent
  0.0      0.00122      0.00122    0.111111           0         11 lseek()
  0.0            0            0    0.666667     20.0556          0 progress_engine 
```

Here is a ParaProf view of the same data:

![ParaProf view of BP4 exclusive times.](images/hdf5_study/bp4-exclusive.png)
![ParaProf view of BP4 nested inclusive times.](images/hdf5_study/bp4-treetable.png)

