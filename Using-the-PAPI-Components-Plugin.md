# Overview

TAU includes a plugin for performing asynchronous, periodic measurement of hardware and Operating System metrics in order to measure the utilization of the machine.  This page gives an overview of how to install and use this functionality on Summit, a POWER9 system at ORNL.

This plugin will use whatever components have been configured with PAPI (see https://icl.cs.utk.edu/papi/docs/d3/d76/group__papi__components.html for details and examples).  On Summit, the interesting components are lmsensors, nvml and net.  Regardless of whether PAPI is even configured with TAU, the plugin will also read from various /proc virtual files, including (but not limited to) `/proc/stat`, `/proc/net/dev`, `/proc/self/io`, `/proc/meminfo`, `/proc/self/statm`.  Support for these might be migrated into PAPI in the near future.

## Installation

### Installing PAPI 5.7 with component support

To use the components supported by PAPI, one needs to configure PAPI with the component support.  In this example, we'll use lmsensors, nvml and net.  This example uses the GCC compilers.

```bash
cd $HOME/src
wget http://icl.utk.edu/projects/papi/downloads/papi-5.7.0.tar.gz
tar -xzf papi-5.7.0.tar.gz
cd papi-5.7.0/src
module load cuda/9.2.148 gcc/8.1.1
./configure --prefix=/path/to/papi/installation --with-components="nvml lmsensors net"
make
make install
```

### Installing TAU

Full instructions for installing TAU are at [https://github.com/UO-OACISS/tau2/wiki/Installing-TAU#installing-tau-on-summit-ornl](https://github.com/UO-OACISS/tau2/wiki/Installing-TAU#installing-tau-on-summit-ornl).  Briefly, to configure and build TAU with the specified PAPI build, do:

```bash
module unload darshan-runtime
git clone https://github.com/UO-OACISS/tau2.git
cd tau2
./configure -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/path/to/papi/installation -pthread -mpi -iowrapper -cuda=${OLCF_CUDA_ROOT} -prefix=/path/to/installation
make -j install
```

## Usage

Full instructions for running `tau_exec` are at [https://github.com/UO-OACISS/tau2/wiki/Using-TAU-to-Profile-and-or-Trace-ADIOS#running-with-tau](https://github.com/UO-OACISS/tau2/wiki/Using-TAU-to-Profile-and-or-Trace-ADIOS#running-with-tau).  In order to use the PAPI component plugin, add the `-papi_components` plugin flag.

## Filtering

By default, hundreds or thousands of counters are collected, depending on availability.  To filter this set of events, a JSON configuration file can be used.  An example configuration file would look like:

```json
{
  "/proc/stat": {
    "comment": "This will exclude all core-specific readings.",
    "exclude": ["^cpu[0-9]+.*"]
  },
  "/proc/meminfo": {
    "comment": "This will include three readings.",
    "include": [".*MemAvailable.*", ".*MemFree.*", ".*MemTotal.*"]
  },
  "/proc/net/dev": {
    "comment": "This will include only the first ethernet device.",
    "include": [".*eno1.*"]
  },
  "lmsensors": {
    "comment": "This will include all power readings.",
    "include": [".*power.*"]
  },
  "net": {
    "comment": "This will include only the first ethernet device.",
    "include": [".*eno1.*"]
  },
  "nvml": {
    "disable": true,
    "comment": "This will include only the utilization metrics.  The 'disable' flag is used to disable this component entirely.",
    "include": [".*utilization.*"]
  }
}
```

## Example output