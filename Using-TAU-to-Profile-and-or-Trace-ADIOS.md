_Instructions tested with current ADIOS2 master branch on September 5, 2019_

ADIOS2 performance can be measured using the tau_exec program which is included in TAU (https://github.com/UO-OACISS/tau2).  To configure/install TAU, do one of the following:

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

TAU will download and build many dependencies, with the exception of PAPI - usually pre-installed on systems.  TAU assumes the GCC compilers by default.  It is _highly_ recommended (in the MPI case, required) you build with the same compiler and MPI configuration used with ADIOS2 and the application(s).

```
$ git clone https://github.com/UO-OACISS/tau2.git
$ cd tau2
$ ./configure -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/path/to/papi -pthread -prefix=/path/to/installation
$ make -j install
```

When using different compilers (i.e. PGI), you specify them on the configuration line like so:

```
$ ./configure -cc=pgcc -c++=pgc++ -fortran=pgi ...
```

