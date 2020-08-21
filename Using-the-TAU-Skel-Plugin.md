# Using the TAU Skel Plugin

## Overview

The TAU "Skel" plugin is used to capture MPI Collective operations and POSIX I/O operations in a trace.  The resulting trace is used to generate a skeleton proxy application that will replicate the communication and I/O patterns for an application that cannot be shared otherwise (private repo, export controlled, etc.).  This page explains how to configure TAU to use the skeleton plugin, and how to use it to generate the skel data.  The trace data is written as a directory of JSON files that (currently) use the Python3 Plotly Gantt chart format. (we are considering switching to the Google Trace Event format).  Each function event (one trace record) contains something _like_ the following data:

```json
[
{"timestamp": 1597984506044769, "duration": 10243, "step": 0, "type": "MPI", "function": "MPI_Comm_split", "comm_in": "0x651860", "color": 1, "key": 0, "comm_out": "0x0272a3a0"},
{"timestamp": 1597984506055084, "duration": 4028, "step": 0, "type": "POSIX", "function": "fopen64", "path": "simulation/settings-files.json", "mode": "r", "return": "0x2736780"},
{"timestamp": 1597984506059153, "duration": 45, "step": 0, "type": "POSIX", "function": "read", "fd": 30, "pathname": "simulation/settings-files.json", "return": 389},
{"timestamp": 1597984506059324, "duration": 10, "step": 0, "type": "POSIX", "function": "fclose", "fp": "0x2736780", "pathname": "simulation/settings-files.json"},
{"timestamp": 1597984506059587, "duration": 2107, "step": 0, "type": "MPI", "function": "MPI_Cart_create", "comm": "0x272a3a0", "ndims": 3, "dims": [4,3,3], "periods": [1,1,1], "reorder": 0, "comm_out": "0x2737d00"},
{"timestamp": 1597984506078406, "duration": 4663, "step": 0, "type": "MPI", "function": "MPI_Comm_dup", "comm_in": "0x272a3a0", "comm_out": "0x028292e0"}, 
{"timestamp": 1597984506084255, "duration": 1136, "step": 0, "type": "POSIX", "function": "fopen64", "path": "adios2.xml", "mode": "r", "return": "0x282a700"},
{"timestamp": 1597984506085429, "duration": 62, "step": 0, "type": "POSIX", "function": "read", "fd": 30, "pathname": "adios2.xml", "return": 5447}, 
{"timestamp": 1597984506085524, "duration": 5, "step": 0, "type": "POSIX", "function": "read", "fd": 30, "pathname": "adios2.xml", "return": 0},
{"timestamp": 1597984506085532, "duration": 101, "step": 0, "type": "POSIX", "function": "fclose", "fp": "0x282a700", "pathname": "adios2.xml"},
{"timestamp": 1597984506085713, "duration": 37, "step": 0, "type": "MPI", "function": "MPI_Bcast", "size": 8, "root": 0, "comm": "0x028292e0"},
{"timestamp": 1597984506085755, "duration": 32, "step": 0, "type": "MPI", "function": "MPI_Bcast", "size": 5447, "root": 0, "comm": "0x028292e0"},
{"timestamp": 1597984506086357, "duration": 404, "step": 0, "type": "MPI", "function": "MPI_Comm_dup", "comm_in": "0x28292e0", "comm_out": "0x0284c970"},
{"timestamp": 1597984506087581, "duration": 19, "step": 0, "type": "MPI", "function": "MPI_Barrier", "comm": "0x0284c970"},

{"timestamp": 1597984510084519, "duration": 1, "step": 0, "type": "none", "function": "program exit"}
]
```

The MPI functions are captured using the interposition library technique built into the MPI interface standard.  The POSIX functions are captured by using the dynamic library support (`dl`) to replace the actual POSIX functions (e.g. `open`, `close`, `read`) with wrapped versions.  Therefore no instrumentation or modification of the original application is required.

## Configuring and Building TAU from scratch

TAU does not have any additional dependencies for the skel plugin.  As expected, the I/O wrapper and MPI support are required.  To configure TAU by building from source, do the following (assuming GCC compilers, which are the default):

```bash
# Clone the public mirror of the TAU master branch
git clone https://github.com/UO-OACISS/tau2
# Enter the TAU directory
cd tau2
# Configure
./configure -mpi -iowrapper
# Make
make -j install
# Add the TAU utilities (e.g. tau_exec) to your path
export PATH=$PATH:`pwd`/ibm64linux/bin
```

## Building TAU with Spack

If you are using Spack, installing TAU for this support is even easier.  Note: the IO wrapper and pthread support are enabled by default, but to be pedantic/explicit do the following:

```bash
spack install tau@develop +mpi +io +pthreads
```

To build without any TAU unrelated dependencies that aren't needed for the Skel support, disable some default dependencies:

```bash
spack install tau@develop +mpi +io +pthreads ~binutils ~otf2 ~pdt 
```

