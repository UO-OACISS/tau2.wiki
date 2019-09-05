_Instructions tested with ADIOS2 v2.4.0 release on September 5, 2019_

ADIOS2 performance can be measured using the tau_exec program which is included in TAU (https://github.com/UO-OACISS/tau2).  TAU configuration should auto-detect the architecture that it is building on, and with systems that require cross-compilation (Cray) it will build the measurement library for the compute nodes and the front-end tools for the login nodes.  To configure/install TAU, do one of the following:

## TAU installation

### ...with Spack

With a recent Spack (http://github.com:spack/spack) installation, do:

```
spack install tau@develop
```

By default, that will build TAU with binutils, libdwarf, libelf, libunwind (all used for sampling, call site resolution and compiler-based instrumentation for address resolution), otf2 (for tracing support), papi (hardware counter support), PDT (auto-instrumentation support), pthread (for threading support).  That is, the TAU configuration in Spack will look something like: `tau@develop%gcc@8.1.0~bgq+binutils~comm~craycnl~cuda~gasnet+libdwarf+libelf+libunwind~likwid~mpi~ompt~opari~openmp+otf2+papi+pdt~phase~ppc64le+pthreads~python~scorep~shmem~x86_64`.  If your only interest is in using TAU to measure ADIOS2, you can save time/space by installing TAU without PDT:

```
spack install tau@develop~pdt
```

### ...or Manually

TAU will download and build many dependencies, with the exception of PAPI - usually pre-installed on systems.  TAU assumes the GCC compilers by default.  For ABI compatibility, TAU requires you build with the same compiler and MPI configuration used with ADIOS2 and the application(s).  By default TAU will install in-place, in `tau2/$arch`.

```
$ git clone https://github.com/UO-OACISS/tau2.git
$ cd tau2
$ ./configure -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/path/to/papi -pthread -mpi -prefix=/path/to/installation
$ make -j install
```

When using different compilers (i.e. PGI), you specify them on the configuration line like so:

```
$ ./configure -cc=pgcc -c++=pgc++ -fortran=pgi ...
```

## Running with TAU

Using TAU at runtime just requires the `tau_exec` wrapper script at runtime.  First, make sure that TAU is in your path.  If you installed with Spack and you have used either `spack bootstrap` or installed modules with Spack, you can use `spack load tau`.  For all others:

```
# bash:
$ export PATH=$PATH:/home/users/khuck/src/tau2/x86_64/bin
# csh:
> setenv PATH $PATH:/home/users/khuck/src/tau2/x86_64/bin
```

The primary argument passed to `tau_exec` is the TAU configuration (because many different TAU configurations/builds can live in the same installation directory).  To see which configurations are available, use the `tau-config` program.  In the following example, there is only one configuration.

```
$ tau-config --list-matching
shared-papi-mpi-pthread
```

By replacing the dashes (`-`) with commas (`,`), add `tau_exec` to the mpirun/srun/jsrun command.  For example:

```
$ mpirun -n 12 ./heatSimulation sim.bp  4 3  5 10 10 10 :  \
         -n 2 ./heatAnalysis sim.bp analysis.bp 2 1
```

becomes (to measure the heatSimulation application):

```
$ mpirun -n 12 tau_exec -T shared,papi,mpi,pthread ./heatSimulation sim.bp  4 3  5 10 10 10 :  \
         -n 2 ./heatAnalysis sim.bp analysis.bp 2 1
```

Other useful arguments to `tau_exec`:
* `-ebs` will enable sampling
* `-memory` will enable memory usage tracking (malloc/free)
* `-io` will enable the posix IO wrapper
* `-papi_components` will enable a plugin to read OS/HW metrics periodically (see tau2/examples/papi_components for more information)
