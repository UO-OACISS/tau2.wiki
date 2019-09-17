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

By default, hundreds or thousands of counters are collected, depending on availability.  To filter this set of events, a JSON configuration file can be used.  TAU will look for `tau_components.json` in the working directory.  An example configuration file would look like:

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

```bash
USER EVENTS Profile :NODE 0, CONTEXT 0, THREAD 0
---------------------------------------------------------------------------------------
NumSamples   MaxValue   MinValue  MeanValue  Std. Dev.  Event Name
---------------------------------------------------------------------------------------
         4  2.418E+04  1.086E+04  2.084E+04       5760  Heap Memory Used (KB)
         4  4.382E+04  2.364E+04  3.868E+04       8687  Memory Footprint (VmRSS) (KB)
         4  4.382E+04  2.364E+04  3.868E+04       8687  Peak Memory Usage Resident Set Size (VmHWM) (KB)
         4       1.96       1.96       1.96  2.107E-08  System load
         4          0          0          0          0  cpu: Guest %
         4          0          0          0          0  cpu: I/O Wait %
         4          0          0          0          0  cpu: IRQ %
         4      98.58      98.31      98.46      0.113  cpu: Idle %
         4          0          0          0          0  cpu: Nice %
         4          0          0          0          0  cpu: Steal %
         4     0.4923    0.01364     0.2492      0.186  cpu: System %
         4      1.554     0.9299      1.286     0.2336  cpu: User %
         4          0          0          0          0  cpu: soft IRQ %
         4  3.286E+05       6000   1.42E+05  1.407E+05  eno1:rx:bytes
         4          0          0          0          0  eno1:rx:compressed
         4          0          0          0          0  eno1:rx:drops
         4          0          0          0          0  eno1:rx:errors
         4          0          0          0          0  eno1:rx:fifo
         4          0          0          0          0  eno1:rx:frames
         4          0          0          0          0  eno1:rx:multicast
         4       1300        100        700        600  eno1:rx:packets
         4  3.983E+05          0  1.799E+05   1.82E+05  eno1:tx:bytes
         4          0          0          0          0  eno1:tx:carrier
         4          0          0          0          0  eno1:tx:collisions
         4          0          0          0          0  eno1:tx:compressed
         4          0          0          0          0  eno1:tx:drops
         4          0          0          0          0  eno1:tx:errors
         4          0          0          0          0  eno1:tx:fifo
         4       1900          0        850      861.7  eno1:tx:packets
         4          0          0          0          0  io:cancelled_write_bytes
         4  3.307E+08  1.482E+06  9.894E+07  1.361E+08  io:rchar
         4          0          0          0          0  io:read_bytes
         4   2.52E+04       2600       9375       9319  io:syscr
         4   1.34E+04          0       5250       4955  io:syscw
         4  4.603E+05          0  1.398E+05  1.862E+05  io:wchar
         4          0          0          0          0  io:write_bytes
         4  8.539E+04  8.536E+04  8.537E+04      10.61  meminfo:MemAvailable (MB)
         4  1.932E+04  1.929E+04   1.93E+04      14.11  meminfo:MemFree (MB)
         4  1.316E+05  1.316E+05  1.316E+05          0  meminfo:MemTotal (MB)
         4  1.258E+06  1.207E+06  1.245E+06  2.209E+04  program size (kB)
         3      26.23      22.03      23.79       1.78  rapl::RAPL_ENERGY_PKG (CPU Socket Power in Watts)
         4  1.096E+04       6023       9706       2127  resident set size (kB)
         4       4030       1956       3512      898.1  resident shared pages
---------------------------------------------------------------------------------------
```

Without the filter, you can see that the counters collected is quite extensive: 

```bash
Last login: Mon Sep 16 15:57:05 on ttys001
Tuning and Analysis Utilities Version GIT Master
khuck@eduroam062-144:~$ ssh summit
****************************************************************************
                          NOTICE TO USERS

This is a Federal computer system and is the property of the United States
Government.  It is for authorized use only.  Users (authorized or
unauthorized) have no explicit or implicit expectation of privacy.

Any or all uses of this system and all files on this system may be
intercepted, monitored, recorded, copied, audited, inspected, and disclosed
to authorized site, Department of Energy, and law enforcement personnel, as
well as authorized officials of other agencies, both domestic and foreign.
By using this system, the user consents to such interception, monitoring,
recording, copying, auditing, inspection, and disclosure at the discretion
of authorized site or Department of Energy personnel.

Unauthorized or improper use of this system may result in administrative
disciplinary action and civil and criminal penalties.  By continuing to use
this system you indicate your awareness of and consent to these terms and
conditions of use.  LOG OFF IMMEDIATELY if you do not agree to the
conditions stated in this warning.
****************************************************************************
PASSCODE: 
Warning: No xauth data; using fake authentication data for X11 forwarding.
Last login: Mon Sep 16 16:50:36 2019 from 172.58.46.164
[khuck@login2.summit ~]$ cd $MEMBERWORK/gen010/hdf5_test
[khuck@login2.summit hdf5_test]$ ls
bp4-tauprofile.xml.gz     hdf5_500var_20steps.txt        runjob-memberwork-lipeng.sh  tau-test.633702
bp4_write_perf.txt        native-tauprofile.xml.gz       runjob-memberwork.sh         tau-test.635110
engine-tauprofile.xml.gz  native_write_perf.txt          runjob.sh                    tau-test.639114
engine_write_perf.txt     pipe2_bp4.xml                  tau-test.632344
hdf5_500var_100steps.txt  pipe2_hdf5.xml                 tau-test.632722
hdf5_500var_10steps.txt   runjob-memberwork-16-nodes.sh  tau-test.632742
[khuck@login2.summit hdf5_test]$ cp runjob-memberwork-lipeng.sh runjob-memberwork-lipeng-400.sh
[khuck@login2.summit hdf5_test]$ vi !$
vi runjob-memberwork-lipeng-400.sh
[khuck@login2.summit hdf5_test]$ mkdir 1node
[khuck@login2.summit hdf5_test]$ mv *tauprofile.xml 1node/.
mv: cannot stat '*tauprofile.xml': No such file or directory
[khuck@login2.summit hdf5_test]$ ls -latr
total 73814
-rw-r--r--  1 khuck khuck   70286 Sep 11 12:20 hdf5_500var_10steps.txt
-rw-r--r--  1 khuck khuck   70288 Sep 11 12:20 hdf5_500var_100steps.txt
-rw-r--r--  1 khuck khuck    2079 Sep 11 14:11 pipe2_bp4.xml
-rwxrwxr-x  1 khuck khuck    1597 Sep 11 16:20 runjob-memberwork.sh
-rwxrwxr-x  1 khuck khuck    1646 Sep 11 16:43 runjob.sh
-rw-rw-r--  1 khuck khuck 1685251 Sep 11 16:44 tau-test.632344
-rw-r--r--  1 khuck khuck   70286 Sep 11 19:31 hdf5_500var_20steps.txt
-rw-rw-r--  1 khuck khuck 1684292 Sep 11 19:32 tau-test.632722
-rwxrwxr-x  1 khuck khuck    1603 Sep 11 19:47 runjob-memberwork-16-nodes.sh
-rw-rw-r--  1 khuck khuck 1695086 Sep 11 20:03 tau-test.632742
-rw-rw-r--  1 khuck khuck 1687339 Sep 12 14:22 tau-test.633702
-rwxrwxr-x  1 khuck khuck    1640 Sep 13 11:34 runjob-memberwork-lipeng.sh
-rw-rw-r--  1 khuck khuck 1687461 Sep 13 11:49 tau-test.635110
drwx------ 19 khuck khuck  262144 Sep 13 12:48 ..
-rw-r--r--  1 khuck khuck    2137 Sep 16 16:52 pipe2_hdf5.xml
-rw-r--r--  1 khuck khuck     380 Sep 16 16:53 native_write_perf.txt
-rw-r--r--  1 khuck khuck 1400093 Sep 16 16:53 native-tauprofile.xml.gz
-rw-r--r--  1 khuck khuck     380 Sep 16 16:53 engine_write_perf.txt
-rw-r--r--  1 khuck khuck 1264255 Sep 16 16:53 engine-tauprofile.xml.gz
-rw-r--r--  1 khuck khuck     380 Sep 16 16:53 bp4_write_perf.txt
-rw-r--r--  1 khuck khuck 1100257 Sep 16 16:53 bp4-tauprofile.xml.gz
-rw-rw-r--  1 khuck khuck 1687502 Sep 16 16:53 tau-test.639114
-rwxrwxr-x  1 khuck khuck    1644 Sep 16 23:51 runjob-memberwork-lipeng-400.sh
drwxrwxr-x  3 khuck khuck  262144 Sep 16 23:52 .
drwxrwxr-x  2 khuck khuck    4096 Sep 16 23:52 1node
[khuck@login2.summit hdf5_test]$ vi runjob-memberwork-lipeng-400.sh 
[khuck@login2.summit hdf5_test]$ mv *.gz 1node/.
[khuck@login2.summit hdf5_test]$ ls
1node                     hdf5_500var_20steps.txt        runjob-memberwork-lipeng-400.sh  tau-test.632722
bp4_write_perf.txt        native_write_perf.txt          runjob-memberwork-lipeng.sh      tau-test.632742
engine_write_perf.txt     pipe2_bp4.xml                  runjob-memberwork.sh             tau-test.633702
hdf5_500var_100steps.txt  pipe2_hdf5.xml                 runjob.sh                        tau-test.635110
hdf5_500var_10steps.txt   runjob-memberwork-16-nodes.sh  tau-test.632344                  tau-test.639114
[khuck@login2.summit hdf5_test]$ ls -latr
total 70102
-rw-r--r--  1 khuck khuck   70286 Sep 11 12:20 hdf5_500var_10steps.txt
-rw-r--r--  1 khuck khuck   70288 Sep 11 12:20 hdf5_500var_100steps.txt
-rw-r--r--  1 khuck khuck    2079 Sep 11 14:11 pipe2_bp4.xml
-rwxrwxr-x  1 khuck khuck    1597 Sep 11 16:20 runjob-memberwork.sh
-rwxrwxr-x  1 khuck khuck    1646 Sep 11 16:43 runjob.sh
-rw-rw-r--  1 khuck khuck 1685251 Sep 11 16:44 tau-test.632344
-rw-r--r--  1 khuck khuck   70286 Sep 11 19:31 hdf5_500var_20steps.txt
-rw-rw-r--  1 khuck khuck 1684292 Sep 11 19:32 tau-test.632722
-rwxrwxr-x  1 khuck khuck    1603 Sep 11 19:47 runjob-memberwork-16-nodes.sh
-rw-rw-r--  1 khuck khuck 1695086 Sep 11 20:03 tau-test.632742
-rw-rw-r--  1 khuck khuck 1687339 Sep 12 14:22 tau-test.633702
-rwxrwxr-x  1 khuck khuck    1640 Sep 13 11:34 runjob-memberwork-lipeng.sh
-rw-rw-r--  1 khuck khuck 1687461 Sep 13 11:49 tau-test.635110
drwx------ 19 khuck khuck  262144 Sep 13 12:48 ..
-rw-r--r--  1 khuck khuck    2137 Sep 16 16:52 pipe2_hdf5.xml
-rw-r--r--  1 khuck khuck     380 Sep 16 16:53 native_write_perf.txt
-rw-r--r--  1 khuck khuck     380 Sep 16 16:53 engine_write_perf.txt
-rw-r--r--  1 khuck khuck     380 Sep 16 16:53 bp4_write_perf.txt
-rw-rw-r--  1 khuck khuck 1687502 Sep 16 16:53 tau-test.639114
-rwxrwxr-x  1 khuck khuck    1644 Sep 16 23:51 runjob-memberwork-lipeng-400.sh
drwxrwxr-x  3 khuck khuck  262144 Sep 16 23:53 .
drwxrwxr-x  2 khuck khuck    4096 Sep 16 23:53 1node
[khuck@login2.summit hdf5_test]$ mv *write_perf.txt 1node/.
[khuck@login2.summit hdf5_test]$ ls
1node                     pipe2_hdf5.xml                   runjob.sh        tau-test.635110
hdf5_500var_100steps.txt  runjob-memberwork-16-nodes.sh    tau-test.632344  tau-test.639114
hdf5_500var_10steps.txt   runjob-memberwork-lipeng-400.sh  tau-test.632722
hdf5_500var_20steps.txt   runjob-memberwork-lipeng.sh      tau-test.632742
pipe2_bp4.xml             runjob-memberwork.sh             tau-test.633702
[khuck@login2.summit hdf5_test]$ ls -latr
total 70101
-rw-r--r--  1 khuck khuck   70286 Sep 11 12:20 hdf5_500var_10steps.txt
-rw-r--r--  1 khuck khuck   70288 Sep 11 12:20 hdf5_500var_100steps.txt
-rw-r--r--  1 khuck khuck    2079 Sep 11 14:11 pipe2_bp4.xml
-rwxrwxr-x  1 khuck khuck    1597 Sep 11 16:20 runjob-memberwork.sh
-rwxrwxr-x  1 khuck khuck    1646 Sep 11 16:43 runjob.sh
-rw-rw-r--  1 khuck khuck 1685251 Sep 11 16:44 tau-test.632344
-rw-r--r--  1 khuck khuck   70286 Sep 11 19:31 hdf5_500var_20steps.txt
-rw-rw-r--  1 khuck khuck 1684292 Sep 11 19:32 tau-test.632722
-rwxrwxr-x  1 khuck khuck    1603 Sep 11 19:47 runjob-memberwork-16-nodes.sh
-rw-rw-r--  1 khuck khuck 1695086 Sep 11 20:03 tau-test.632742
-rw-rw-r--  1 khuck khuck 1687339 Sep 12 14:22 tau-test.633702
-rwxrwxr-x  1 khuck khuck    1640 Sep 13 11:34 runjob-memberwork-lipeng.sh
-rw-rw-r--  1 khuck khuck 1687461 Sep 13 11:49 tau-test.635110
drwx------ 19 khuck khuck  262144 Sep 13 12:48 ..
-rw-r--r--  1 khuck khuck    2137 Sep 16 16:52 pipe2_hdf5.xml
-rw-rw-r--  1 khuck khuck 1687502 Sep 16 16:53 tau-test.639114
-rwxrwxr-x  1 khuck khuck    1644 Sep 16 23:51 runjob-memberwork-lipeng-400.sh
drwxrwxr-x  3 khuck khuck  262144 Sep 16 23:53 .
drwxrwxr-x  2 khuck khuck    4096 Sep 16 23:53 1node
[khuck@login2.summit hdf5_test]$ bjob | grep khuck
[khuck@login2.summit hdf5_test]$ mv tau-test.639114 1node/.
[khuck@login2.summit hdf5_test]$ ls -latr
total 53717
-rw-r--r--  1 khuck khuck   70286 Sep 11 12:20 hdf5_500var_10steps.txt
-rw-r--r--  1 khuck khuck   70288 Sep 11 12:20 hdf5_500var_100steps.txt
-rw-r--r--  1 khuck khuck    2079 Sep 11 14:11 pipe2_bp4.xml
-rwxrwxr-x  1 khuck khuck    1597 Sep 11 16:20 runjob-memberwork.sh
-rwxrwxr-x  1 khuck khuck    1646 Sep 11 16:43 runjob.sh
-rw-rw-r--  1 khuck khuck 1685251 Sep 11 16:44 tau-test.632344
-rw-r--r--  1 khuck khuck   70286 Sep 11 19:31 hdf5_500var_20steps.txt
-rw-rw-r--  1 khuck khuck 1684292 Sep 11 19:32 tau-test.632722
-rwxrwxr-x  1 khuck khuck    1603 Sep 11 19:47 runjob-memberwork-16-nodes.sh
-rw-rw-r--  1 khuck khuck 1695086 Sep 11 20:03 tau-test.632742
-rw-rw-r--  1 khuck khuck 1687339 Sep 12 14:22 tau-test.633702
-rwxrwxr-x  1 khuck khuck    1640 Sep 13 11:34 runjob-memberwork-lipeng.sh
-rw-rw-r--  1 khuck khuck 1687461 Sep 13 11:49 tau-test.635110
drwx------ 19 khuck khuck  262144 Sep 13 12:48 ..
-rw-r--r--  1 khuck khuck    2137 Sep 16 16:52 pipe2_hdf5.xml
-rwxrwxr-x  1 khuck khuck    1644 Sep 16 23:51 runjob-memberwork-lipeng-400.sh
drwxrwxr-x  3 khuck khuck  262144 Sep 16 23:53 .
drwxrwxr-x  2 khuck khuck    4096 Sep 16 23:53 1node
[khuck@login2.summit hdf5_test]$ bsub runjob-memberwork-lipeng-400.sh 
Job <639656> is submitted to default queue <batch>.
[khuck@login2.summit hdf5_test]$ ls -latr
total 1315285
-rw-r--r--  1 khuck khuck      70286 Sep 11 12:20 hdf5_500var_10steps.txt
-rw-r--r--  1 khuck khuck      70288 Sep 11 12:20 hdf5_500var_100steps.txt
-rw-r--r--  1 khuck khuck       2079 Sep 11 14:11 pipe2_bp4.xml
-rwxrwxr-x  1 khuck khuck       1597 Sep 11 16:20 runjob-memberwork.sh
-rwxrwxr-x  1 khuck khuck       1646 Sep 11 16:43 runjob.sh
-rw-rw-r--  1 khuck khuck    1685251 Sep 11 16:44 tau-test.632344
-rw-r--r--  1 khuck khuck      70286 Sep 11 19:31 hdf5_500var_20steps.txt
-rw-rw-r--  1 khuck khuck    1684292 Sep 11 19:32 tau-test.632722
-rwxrwxr-x  1 khuck khuck       1603 Sep 11 19:47 runjob-memberwork-16-nodes.sh
-rw-rw-r--  1 khuck khuck    1695086 Sep 11 20:03 tau-test.632742
-rw-rw-r--  1 khuck khuck    1687339 Sep 12 14:22 tau-test.633702
-rwxrwxr-x  1 khuck khuck       1640 Sep 13 11:34 runjob-memberwork-lipeng.sh
-rw-rw-r--  1 khuck khuck    1687461 Sep 13 11:49 tau-test.635110
drwx------ 19 khuck khuck     262144 Sep 13 12:48 ..
-rw-r--r--  1 khuck khuck       2137 Sep 16 16:52 pipe2_hdf5.xml
-rwxrwxr-x  1 khuck khuck       1644 Sep 16 23:51 runjob-memberwork-lipeng-400.sh
drwxrwxr-x  2 khuck khuck       4096 Sep 16 23:53 1node
drwxrwxr-x  3 khuck khuck     262144 Sep 16 23:56 .
-rw-r--r--  1 khuck khuck        147 Sep 17 00:02 write_perf.txt
-rw-rw-r--  1 khuck khuck     355926 Sep 17 00:02 tau-test.639656
-rw-r--r--  1 khuck khuck 1258704136 Sep 17 00:02 stream_T1.h5
[khuck@login2.summit hdf5_test]$ grep Step tau-test.639656 
--> Steps is set to: 20
Step 1: 
Step 2: 
Step 3: 
Step 4: 
Step 5: 
Step 6: 
Step 7: 
Step 8: 
[khuck@login2.summit hdf5_test]$ grep Step tau-test.639656 
--> Steps is set to: 20
Step 1: 
Step 2: 
Step 3: 
Step 4: 
Step 5: 
Step 6: 
Step 7: 
Step 8: 
Step 9: 
Step 10: 
[khuck@login2.summit hdf5_test]$ bkill 639656
Job <639656>: Job has already finished
[khuck@login2.summit hdf5_test]$ !vi
vi runjob-memberwork-lipeng-400.sh 
[khuck@login2.summit hdf5_test]$ ls -latr
total 1591589
-rw-r--r--  1 khuck khuck      70286 Sep 11 12:20 hdf5_500var_10steps.txt
-rw-r--r--  1 khuck khuck      70288 Sep 11 12:20 hdf5_500var_100steps.txt
-rw-r--r--  1 khuck khuck       2079 Sep 11 14:11 pipe2_bp4.xml
-rwxrwxr-x  1 khuck khuck       1597 Sep 11 16:20 runjob-memberwork.sh
-rwxrwxr-x  1 khuck khuck       1646 Sep 11 16:43 runjob.sh
-rw-rw-r--  1 khuck khuck    1685251 Sep 11 16:44 tau-test.632344
-rw-r--r--  1 khuck khuck      70286 Sep 11 19:31 hdf5_500var_20steps.txt
-rw-rw-r--  1 khuck khuck    1684292 Sep 11 19:32 tau-test.632722
-rwxrwxr-x  1 khuck khuck       1603 Sep 11 19:47 runjob-memberwork-16-nodes.sh
-rw-rw-r--  1 khuck khuck    1695086 Sep 11 20:03 tau-test.632742
-rw-rw-r--  1 khuck khuck    1687339 Sep 12 14:22 tau-test.633702
-rwxrwxr-x  1 khuck khuck       1640 Sep 13 11:34 runjob-memberwork-lipeng.sh
-rw-rw-r--  1 khuck khuck    1687461 Sep 13 11:49 tau-test.635110
drwx------ 19 khuck khuck     262144 Sep 13 12:48 ..
-rw-r--r--  1 khuck khuck       2137 Sep 16 16:52 pipe2_hdf5.xml
drwxrwxr-x  2 khuck khuck       4096 Sep 16 23:53 1node
-rw-r--r--  1 khuck khuck        189 Sep 17 00:04 write_perf.txt
-rw-r--r--  1 khuck khuck 1557998088 Sep 17 00:04 stream_T1.h5
-rw-rw-r--  1 khuck khuck     399464 Sep 17 00:04 tau-test.639656
-rwxrwxr-x  1 khuck khuck       1644 Sep 17 00:07 runjob-memberwork-lipeng-400.sh
drwxrwxr-x  3 khuck khuck     262144 Sep 17 00:07 .
[khuck@login2.summit hdf5_test]$ rm stream_T1.h5 
[khuck@login2.summit hdf5_test]$ ls
1node                     pipe2_hdf5.xml                   runjob.sh        tau-test.635110
hdf5_500var_100steps.txt  runjob-memberwork-16-nodes.sh    tau-test.632344  tau-test.639656
hdf5_500var_10steps.txt   runjob-memberwork-lipeng-400.sh  tau-test.632722  write_perf.txt
hdf5_500var_20steps.txt   runjob-memberwork-lipeng.sh      tau-test.632742
pipe2_bp4.xml             runjob-memberwork.sh             tau-test.633702
[khuck@login2.summit hdf5_test]$ ls -latr
total 70101
-rw-r--r--  1 khuck khuck   70286 Sep 11 12:20 hdf5_500var_10steps.txt
-rw-r--r--  1 khuck khuck   70288 Sep 11 12:20 hdf5_500var_100steps.txt
-rw-r--r--  1 khuck khuck    2079 Sep 11 14:11 pipe2_bp4.xml
-rwxrwxr-x  1 khuck khuck    1597 Sep 11 16:20 runjob-memberwork.sh
-rwxrwxr-x  1 khuck khuck    1646 Sep 11 16:43 runjob.sh
-rw-rw-r--  1 khuck khuck 1685251 Sep 11 16:44 tau-test.632344
-rw-r--r--  1 khuck khuck   70286 Sep 11 19:31 hdf5_500var_20steps.txt
-rw-rw-r--  1 khuck khuck 1684292 Sep 11 19:32 tau-test.632722
-rwxrwxr-x  1 khuck khuck    1603 Sep 11 19:47 runjob-memberwork-16-nodes.sh
-rw-rw-r--  1 khuck khuck 1695086 Sep 11 20:03 tau-test.632742
-rw-rw-r--  1 khuck khuck 1687339 Sep 12 14:22 tau-test.633702
-rwxrwxr-x  1 khuck khuck    1640 Sep 13 11:34 runjob-memberwork-lipeng.sh
-rw-rw-r--  1 khuck khuck 1687461 Sep 13 11:49 tau-test.635110
drwx------ 19 khuck khuck  262144 Sep 13 12:48 ..
-rw-r--r--  1 khuck khuck    2137 Sep 16 16:52 pipe2_hdf5.xml
drwxrwxr-x  2 khuck khuck    4096 Sep 16 23:53 1node
-rw-r--r--  1 khuck khuck     189 Sep 17 00:04 write_perf.txt
-rw-rw-r--  1 khuck khuck  399464 Sep 17 00:04 tau-test.639656
-rwxrwxr-x  1 khuck khuck    1644 Sep 17 00:07 runjob-memberwork-lipeng-400.sh
drwxrwxr-x  3 khuck khuck  262144 Sep 17 00:07 .
[khuck@login2.summit hdf5_test]$ rm tau-test.639656
[khuck@login2.summit hdf5_test]$ more write_perf.txt 
54.960654, 54.960614
62.731070, 62.731055
62.905076, 62.905061
62.513453, 62.513439
62.681460, 62.681440
63.316348, 63.316326
64.234341, 64.234312
63.172524, 63.172511
62.884562, 62.884549
[khuck@login2.summit hdf5_test]$ !bsub
bsub runjob-memberwork-lipeng-400.sh 
Job <639665> is submitted to default queue <batch>.
[khuck@login2.summit hdf5_test]$ ls -latr
total 790997
-rw-r--r--  1 khuck khuck     70286 Sep 11 12:20 hdf5_500var_10steps.txt
-rw-r--r--  1 khuck khuck     70288 Sep 11 12:20 hdf5_500var_100steps.txt
-rw-r--r--  1 khuck khuck      2079 Sep 11 14:11 pipe2_bp4.xml
-rwxrwxr-x  1 khuck khuck      1597 Sep 11 16:20 runjob-memberwork.sh
-rwxrwxr-x  1 khuck khuck      1646 Sep 11 16:43 runjob.sh
-rw-rw-r--  1 khuck khuck   1685251 Sep 11 16:44 tau-test.632344
-rw-r--r--  1 khuck khuck     70286 Sep 11 19:31 hdf5_500var_20steps.txt
-rw-rw-r--  1 khuck khuck   1684292 Sep 11 19:32 tau-test.632722
-rwxrwxr-x  1 khuck khuck      1603 Sep 11 19:47 runjob-memberwork-16-nodes.sh
-rw-rw-r--  1 khuck khuck   1695086 Sep 11 20:03 tau-test.632742
-rw-rw-r--  1 khuck khuck   1687339 Sep 12 14:22 tau-test.633702
-rwxrwxr-x  1 khuck khuck      1640 Sep 13 11:34 runjob-memberwork-lipeng.sh
-rw-rw-r--  1 khuck khuck   1687461 Sep 13 11:49 tau-test.635110
drwx------ 19 khuck khuck    262144 Sep 13 12:48 ..
-rw-r--r--  1 khuck khuck      2137 Sep 16 16:52 pipe2_hdf5.xml
drwxrwxr-x  2 khuck khuck      4096 Sep 16 23:53 1node
-rwxrwxr-x  1 khuck khuck      1644 Sep 17 00:07 runjob-memberwork-lipeng-400.sh
drwxrwxr-x  3 khuck khuck    262144 Sep 17 00:10 .
-rw-r--r--  1 khuck khuck        84 Sep 17 00:13 write_perf.txt
-rw-rw-r--  1 khuck khuck    292961 Sep 17 00:13 tau-test.639665
-rw-r--r--  1 khuck khuck 722929224 Sep 17 00:13 stream_T1.h5
[khuck@login2.summit hdf5_test]$ grep Step tau-test.639665 
--> Steps is set to: 20
Step 1: 
Step 2: 
Step 3: 
Step 4: 
Step 5: 
[khuck@login2.summit hdf5_test]$ tail -f write_perf.txt 
54.337416, 54.337394
62.080704, 62.080690
62.648694, 62.648665
62.410976, 62.410962
62.859014, 62.859000
62.306889, 62.306873
62.251398, 62.251384
62.451106, 62.451078
62.483121, 62.483096
63.449651, 63.449635
62.400567, 62.400548
63.367524, 63.367461
62.912348, 62.912314
63.042960, 63.042935
63.061284, 63.061260
62.871177, 62.871160
63.370664, 63.370649
64.086504, 64.086480
62.865904, 62.865890
63.167806, 63.167791
^C
[khuck@login2.summit hdf5_test]$ ls -latr
total 464406
-rw-r--r--  1 khuck khuck     70286 Sep 11 12:20 hdf5_500var_10steps.txt
-rw-r--r--  1 khuck khuck     70288 Sep 11 12:20 hdf5_500var_100steps.txt
-rw-r--r--  1 khuck khuck      2079 Sep 11 14:11 pipe2_bp4.xml
-rwxrwxr-x  1 khuck khuck      1597 Sep 11 16:20 runjob-memberwork.sh
-rwxrwxr-x  1 khuck khuck      1646 Sep 11 16:43 runjob.sh
-rw-rw-r--  1 khuck khuck   1685251 Sep 11 16:44 tau-test.632344
-rw-r--r--  1 khuck khuck     70286 Sep 11 19:31 hdf5_500var_20steps.txt
-rw-rw-r--  1 khuck khuck   1684292 Sep 11 19:32 tau-test.632722
-rwxrwxr-x  1 khuck khuck      1603 Sep 11 19:47 runjob-memberwork-16-nodes.sh
-rw-rw-r--  1 khuck khuck   1695086 Sep 11 20:03 tau-test.632742
-rw-rw-r--  1 khuck khuck   1687339 Sep 12 14:22 tau-test.633702
-rwxrwxr-x  1 khuck khuck      1640 Sep 13 11:34 runjob-memberwork-lipeng.sh
-rw-rw-r--  1 khuck khuck   1687461 Sep 13 11:49 tau-test.635110
drwx------ 19 khuck khuck    262144 Sep 13 12:48 ..
-rw-r--r--  1 khuck khuck      2137 Sep 16 16:52 pipe2_hdf5.xml
drwxrwxr-x  2 khuck khuck      4096 Sep 16 23:53 1node
-rwxrwxr-x  1 khuck khuck      1644 Sep 17 00:07 runjob-memberwork-lipeng-400.sh
-rw-r--r--  1 khuck khuck       420 Sep 17 00:30 native_write_perf.txt
-rw-r--r--  1 khuck khuck 140891709 Sep 17 00:30 native-tauprofile.xml
-rw-r--r--  1 khuck khuck       380 Sep 17 00:31 engine_write_perf.txt
-rw-r--r--  1 khuck khuck 135741039 Sep 17 00:31 engine-tauprofile.xml
-rw-r--r--  1 khuck khuck       380 Sep 17 00:31 bp4_write_perf.txt
-rw-r--r--  1 khuck khuck 127116084 Sep 17 00:31 bp4-tauprofile.xml
drwxrwxr-x  3 khuck khuck    262144 Sep 17 00:31 .
-rw-rw-r--  1 khuck khuck   1730712 Sep 17 00:31 tau-test.639665
[khuck@login2.summit hdf5_test]$ cat native_write_perf.txt 
54.337416, 54.337394
62.080704, 62.080690
62.648694, 62.648665
62.410976, 62.410962
62.859014, 62.859000
62.306889, 62.306873
62.251398, 62.251384
62.451106, 62.451078
62.483121, 62.483096
63.449651, 63.449635
62.400567, 62.400548
63.367524, 63.367461
62.912348, 62.912314
63.042960, 63.042935
63.061284, 63.061260
62.871177, 62.871160
63.370664, 63.370649
64.086504, 64.086480
62.865904, 62.865890
63.167806, 63.167791
[khuck@login2.summit hdf5_test]$ cat engine_write_perf.txt 
2.521754, 2.521352
2.562978, 2.562940
2.450246, 2.450219
2.540543, 2.540529
2.451324, 2.451298
2.519474, 2.519458
2.510623, 2.510605
2.541318, 2.541298
3.203950, 3.203923
2.545284, 2.545268
2.879736, 2.879714
2.774422, 2.774392
2.503043, 2.503024
2.626595, 2.626579
2.745800, 2.745781
2.469159, 2.469135
2.790671, 2.790637
3.194194, 3.194166
2.519870, 2.519847
3.357765, 3.357738
[khuck@login2.summit hdf5_test]$ cat bp4_write_perf.txt 
0.167682, 0.075914
0.148308, 0.023869
0.077821, 0.014438
0.077650, 0.014115
0.077390, 0.014176
0.076994, 0.014353
0.076422, 0.011472
0.075887, 0.011477
0.076272, 0.011505
0.081296, 0.011674
0.076120, 0.011688
0.076071, 0.011666
0.077515, 0.011427
0.076461, 0.011441
0.076970, 0.011445
0.074559, 0.016081
0.075450, 0.011363
0.076401, 0.011510
0.075761, 0.011418
0.075305, 0.011441
[khuck@login2.summit hdf5_test]$ ls -latr
total 464406
-rw-r--r--  1 khuck khuck     70286 Sep 11 12:20 hdf5_500var_10steps.txt
-rw-r--r--  1 khuck khuck     70288 Sep 11 12:20 hdf5_500var_100steps.txt
-rw-r--r--  1 khuck khuck      2079 Sep 11 14:11 pipe2_bp4.xml
-rwxrwxr-x  1 khuck khuck      1597 Sep 11 16:20 runjob-memberwork.sh
-rwxrwxr-x  1 khuck khuck      1646 Sep 11 16:43 runjob.sh
-rw-rw-r--  1 khuck khuck   1685251 Sep 11 16:44 tau-test.632344
-rw-r--r--  1 khuck khuck     70286 Sep 11 19:31 hdf5_500var_20steps.txt
-rw-rw-r--  1 khuck khuck   1684292 Sep 11 19:32 tau-test.632722
-rwxrwxr-x  1 khuck khuck      1603 Sep 11 19:47 runjob-memberwork-16-nodes.sh
-rw-rw-r--  1 khuck khuck   1695086 Sep 11 20:03 tau-test.632742
-rw-rw-r--  1 khuck khuck   1687339 Sep 12 14:22 tau-test.633702
-rwxrwxr-x  1 khuck khuck      1640 Sep 13 11:34 runjob-memberwork-lipeng.sh
-rw-rw-r--  1 khuck khuck   1687461 Sep 13 11:49 tau-test.635110
drwx------ 19 khuck khuck    262144 Sep 13 12:48 ..
-rw-r--r--  1 khuck khuck      2137 Sep 16 16:52 pipe2_hdf5.xml
drwxrwxr-x  2 khuck khuck      4096 Sep 16 23:53 1node
-rwxrwxr-x  1 khuck khuck      1644 Sep 17 00:07 runjob-memberwork-lipeng-400.sh
-rw-r--r--  1 khuck khuck       420 Sep 17 00:30 native_write_perf.txt
-rw-r--r--  1 khuck khuck 140891709 Sep 17 00:30 native-tauprofile.xml
-rw-r--r--  1 khuck khuck       380 Sep 17 00:31 engine_write_perf.txt
-rw-r--r--  1 khuck khuck 135741039 Sep 17 00:31 engine-tauprofile.xml
-rw-r--r--  1 khuck khuck       380 Sep 17 00:31 bp4_write_perf.txt
-rw-r--r--  1 khuck khuck 127116084 Sep 17 00:31 bp4-tauprofile.xml
drwxrwxr-x  3 khuck khuck    262144 Sep 17 00:31 .
-rw-rw-r--  1 khuck khuck   1730712 Sep 17 00:31 tau-test.639665
[khuck@login2.summit hdf5_test]$ gzip *tauprofile.xml
[khuck@login2.summit hdf5_test]$ ls -latr
total 70102
-rw-r--r--  1 khuck khuck    70286 Sep 11 12:20 hdf5_500var_10steps.txt
-rw-r--r--  1 khuck khuck    70288 Sep 11 12:20 hdf5_500var_100steps.txt
-rw-r--r--  1 khuck khuck     2079 Sep 11 14:11 pipe2_bp4.xml
-rwxrwxr-x  1 khuck khuck     1597 Sep 11 16:20 runjob-memberwork.sh
-rwxrwxr-x  1 khuck khuck     1646 Sep 11 16:43 runjob.sh
-rw-rw-r--  1 khuck khuck  1685251 Sep 11 16:44 tau-test.632344
-rw-r--r--  1 khuck khuck    70286 Sep 11 19:31 hdf5_500var_20steps.txt
-rw-rw-r--  1 khuck khuck  1684292 Sep 11 19:32 tau-test.632722
-rwxrwxr-x  1 khuck khuck     1603 Sep 11 19:47 runjob-memberwork-16-nodes.sh
-rw-rw-r--  1 khuck khuck  1695086 Sep 11 20:03 tau-test.632742
-rw-rw-r--  1 khuck khuck  1687339 Sep 12 14:22 tau-test.633702
-rwxrwxr-x  1 khuck khuck     1640 Sep 13 11:34 runjob-memberwork-lipeng.sh
-rw-rw-r--  1 khuck khuck  1687461 Sep 13 11:49 tau-test.635110
drwx------ 19 khuck khuck   262144 Sep 13 12:48 ..
-rw-r--r--  1 khuck khuck     2137 Sep 16 16:52 pipe2_hdf5.xml
drwxrwxr-x  2 khuck khuck     4096 Sep 16 23:53 1node
-rwxrwxr-x  1 khuck khuck     1644 Sep 17 00:07 runjob-memberwork-lipeng-400.sh
-rw-r--r--  1 khuck khuck      420 Sep 17 00:30 native_write_perf.txt
-rw-r--r--  1 khuck khuck 14658383 Sep 17 00:30 native-tauprofile.xml.gz
-rw-r--r--  1 khuck khuck      380 Sep 17 00:31 engine_write_perf.txt
-rw-r--r--  1 khuck khuck 12773759 Sep 17 00:31 engine-tauprofile.xml.gz
-rw-r--r--  1 khuck khuck      380 Sep 17 00:31 bp4_write_perf.txt
-rw-r--r--  1 khuck khuck 11114885 Sep 17 00:31 bp4-tauprofile.xml.gz
-rw-rw-r--  1 khuck khuck  1730712 Sep 17 00:31 tau-test.639665
drwxrwxr-x  3 khuck khuck   262144 Sep 17 00:41 .
[khuck@login2.summit hdf5_test]$ rsync -avz *.gz omega:.
ssh: Could not resolve hostname omega: Name or service not known
rsync: connection unexpectedly closed (0 bytes received so far) [sender]
rsync error: unexplained error (code 255) at io.c(226) [sender=3.1.2]
[khuck@login2.summit hdf5_test]$ rsync -avz *.gz omega.nic.uoregon.edu:.
Password:
X11 forwarding request failed on channel 0
building file list ... done
bp4-tauprofile.xml.gz
engine-tauprofile.xml.gz
native-tauprofile.xml.gz

sent 36,847,982 bytes  received 90 bytes  3,204,180.17 bytes/sec
total size is 38,547,027  speedup is 1.05
[khuck@login2.summit hdf5_test]$ ls
1node                     hdf5_500var_10steps.txt   runjob-memberwork-16-nodes.sh    tau-test.632722
bp4-tauprofile.xml.gz     hdf5_500var_20steps.txt   runjob-memberwork-lipeng-400.sh  tau-test.632742
bp4_write_perf.txt        native-tauprofile.xml.gz  runjob-memberwork-lipeng.sh      tau-test.633702
engine-tauprofile.xml.gz  native_write_perf.txt     runjob-memberwork.sh             tau-test.635110
engine_write_perf.txt     pipe2_bp4.xml             runjob.sh                        tau-test.639665
hdf5_500var_100steps.txt  pipe2_hdf5.xml            tau-test.632344
[khuck@login2.summit hdf5_test]$ vi runjob-memberwork-lipeng-400.sh
[khuck@login2.summit hdf5_test]$ ls -latr
total 107766
-rw-r--r--  1 khuck khuck    70286 Sep 11 12:20 hdf5_500var_10steps.txt
-rw-r--r--  1 khuck khuck    70288 Sep 11 12:20 hdf5_500var_100steps.txt
-rw-r--r--  1 khuck khuck     2079 Sep 11 14:11 pipe2_bp4.xml
-rwxrwxr-x  1 khuck khuck     1597 Sep 11 16:20 runjob-memberwork.sh
-rwxrwxr-x  1 khuck khuck     1646 Sep 11 16:43 runjob.sh
-rw-rw-r--  1 khuck khuck  1685251 Sep 11 16:44 tau-test.632344
-rw-r--r--  1 khuck khuck    70286 Sep 11 19:31 hdf5_500var_20steps.txt
-rw-rw-r--  1 khuck khuck  1684292 Sep 11 19:32 tau-test.632722
-rwxrwxr-x  1 khuck khuck     1603 Sep 11 19:47 runjob-memberwork-16-nodes.sh
-rw-rw-r--  1 khuck khuck  1695086 Sep 11 20:03 tau-test.632742
-rw-rw-r--  1 khuck khuck  1687339 Sep 12 14:22 tau-test.633702
-rwxrwxr-x  1 khuck khuck     1640 Sep 13 11:34 runjob-memberwork-lipeng.sh
-rw-rw-r--  1 khuck khuck  1687461 Sep 13 11:49 tau-test.635110
drwx------ 19 khuck khuck   262144 Sep 13 12:48 ..
-rw-r--r--  1 khuck khuck     2137 Sep 16 16:52 pipe2_hdf5.xml
drwxrwxr-x  2 khuck khuck     4096 Sep 16 23:53 1node
-rw-r--r--  1 khuck khuck      420 Sep 17 00:30 native_write_perf.txt
-rw-r--r--  1 khuck khuck 14658383 Sep 17 00:30 native-tauprofile.xml.gz
-rw-r--r--  1 khuck khuck      380 Sep 17 00:31 engine_write_perf.txt
-rw-r--r--  1 khuck khuck 12773759 Sep 17 00:31 engine-tauprofile.xml.gz
-rw-r--r--  1 khuck khuck      380 Sep 17 00:31 bp4_write_perf.txt
-rw-r--r--  1 khuck khuck 11114885 Sep 17 00:31 bp4-tauprofile.xml.gz
-rw-rw-r--  1 khuck khuck  1730712 Sep 17 00:31 tau-test.639665
-rwxrwxr-x  1 khuck khuck     1639 Sep 17 00:51 runjob-memberwork-lipeng-400.sh
drwxrwxr-x  3 khuck khuck   262144 Sep 17 00:51 .
[khuck@login2.summit hdf5_test]$ rm *.xml.gz
[khuck@login2.summit hdf5_test]$ !bsub
bsub runjob-memberwork-lipeng-400.sh 
Job <639695> is submitted to default queue <batch>.
[khuck@login2.summit hdf5_test]$ ls -latr
total 1626583
-rw-r--r--  1 khuck khuck      70286 Sep 11 12:20 hdf5_500var_10steps.txt
-rw-r--r--  1 khuck khuck      70288 Sep 11 12:20 hdf5_500var_100steps.txt
-rw-r--r--  1 khuck khuck       2079 Sep 11 14:11 pipe2_bp4.xml
-rwxrwxr-x  1 khuck khuck       1597 Sep 11 16:20 runjob-memberwork.sh
-rwxrwxr-x  1 khuck khuck       1646 Sep 11 16:43 runjob.sh
-rw-rw-r--  1 khuck khuck    1685251 Sep 11 16:44 tau-test.632344
-rw-r--r--  1 khuck khuck      70286 Sep 11 19:31 hdf5_500var_20steps.txt
-rw-rw-r--  1 khuck khuck    1684292 Sep 11 19:32 tau-test.632722
-rwxrwxr-x  1 khuck khuck       1603 Sep 11 19:47 runjob-memberwork-16-nodes.sh
-rw-rw-r--  1 khuck khuck    1695086 Sep 11 20:03 tau-test.632742
-rw-rw-r--  1 khuck khuck    1687339 Sep 12 14:22 tau-test.633702
-rwxrwxr-x  1 khuck khuck       1640 Sep 13 11:34 runjob-memberwork-lipeng.sh
-rw-rw-r--  1 khuck khuck    1687461 Sep 13 11:49 tau-test.635110
drwx------ 19 khuck khuck     262144 Sep 13 12:48 ..
-rw-r--r--  1 khuck khuck       2137 Sep 16 16:52 pipe2_hdf5.xml
drwxrwxr-x  2 khuck khuck       4096 Sep 16 23:53 1node
-rw-r--r--  1 khuck khuck        420 Sep 17 00:30 native_write_perf.txt
-rw-r--r--  1 khuck khuck        380 Sep 17 00:31 engine_write_perf.txt
-rw-r--r--  1 khuck khuck        380 Sep 17 00:31 bp4_write_perf.txt
-rw-rw-r--  1 khuck khuck    1730712 Sep 17 00:31 tau-test.639665
-rwxrwxr-x  1 khuck khuck       1639 Sep 17 00:51 runjob-memberwork-lipeng-400.sh
drwxrwxr-x  3 khuck khuck     262144 Sep 17 00:59 .
-rw-r--r--  1 khuck khuck        189 Sep 17 01:07 write_perf.txt
-rw-rw-r--  1 khuck khuck     397891 Sep 17 01:07 tau-test.639695
-rw-r--r--  1 khuck khuck 1574016392 Sep 17 01:08 stream_T1.h5
[khuck@login2.summit hdf5_test]$ cat write_perf.txt 
56.200697, 56.200672
62.748862, 62.748841
64.103314, 64.103289
66.214573, 66.214559
66.208205, 66.208187
63.632028, 63.632009
63.668264, 63.668246
63.481601, 63.481580
63.236994, 63.236971
[khuck@login2.summit hdf5_test]$ cat write_perf.txt 
56.200697, 56.200672
62.748862, 62.748841
64.103314, 64.103289
66.214573, 66.214559
66.208205, 66.208187
63.632028, 63.632009
63.668264, 63.668246
63.481601, 63.481580
63.236994, 63.236971
64.115749, 64.115727
63.017242, 63.017221
63.999461, 63.999441
64.144310, 64.144297
64.088973, 64.088957
63.941765, 63.941753
[khuck@login2.summit hdf5_test]$ ls -latr
total 2707927
-rw-r--r--  1 khuck khuck      70286 Sep 11 12:20 hdf5_500var_10steps.txt
-rw-r--r--  1 khuck khuck      70288 Sep 11 12:20 hdf5_500var_100steps.txt
-rw-r--r--  1 khuck khuck       2079 Sep 11 14:11 pipe2_bp4.xml
-rwxrwxr-x  1 khuck khuck       1597 Sep 11 16:20 runjob-memberwork.sh
-rwxrwxr-x  1 khuck khuck       1646 Sep 11 16:43 runjob.sh
-rw-rw-r--  1 khuck khuck    1685251 Sep 11 16:44 tau-test.632344
-rw-r--r--  1 khuck khuck      70286 Sep 11 19:31 hdf5_500var_20steps.txt
-rw-rw-r--  1 khuck khuck    1684292 Sep 11 19:32 tau-test.632722
-rwxrwxr-x  1 khuck khuck       1603 Sep 11 19:47 runjob-memberwork-16-nodes.sh
-rw-rw-r--  1 khuck khuck    1695086 Sep 11 20:03 tau-test.632742
-rw-rw-r--  1 khuck khuck    1687339 Sep 12 14:22 tau-test.633702
-rwxrwxr-x  1 khuck khuck       1640 Sep 13 11:34 runjob-memberwork-lipeng.sh
-rw-rw-r--  1 khuck khuck    1687461 Sep 13 11:49 tau-test.635110
drwx------ 19 khuck khuck     262144 Sep 13 12:48 ..
-rw-r--r--  1 khuck khuck       2137 Sep 16 16:52 pipe2_hdf5.xml
drwxrwxr-x  2 khuck khuck       4096 Sep 16 23:53 1node
-rw-r--r--  1 khuck khuck        420 Sep 17 00:30 native_write_perf.txt
-rw-r--r--  1 khuck khuck        380 Sep 17 00:31 engine_write_perf.txt
-rw-r--r--  1 khuck khuck        380 Sep 17 00:31 bp4_write_perf.txt
-rw-rw-r--  1 khuck khuck    1730712 Sep 17 00:31 tau-test.639665
-rwxrwxr-x  1 khuck khuck       1639 Sep 17 00:51 runjob-memberwork-lipeng-400.sh
drwxrwxr-x  3 khuck khuck     262144 Sep 17 00:59 .
-rw-r--r--  1 khuck khuck        315 Sep 17 01:14 write_perf.txt
-rw-rw-r--  1 khuck khuck     523824 Sep 17 01:14 tau-test.639695
-rw-r--r--  1 khuck khuck 2680744648 Sep 17 01:14 stream_T1.h5
[khuck@login2.summit hdf5_test]$ wc write_perf.txt 
 15  30 315 write_perf.txt
[khuck@login2.summit hdf5_test]$ ls -latr
total 453510
-rw-r--r--  1 khuck khuck     70286 Sep 11 12:20 hdf5_500var_10steps.txt
-rw-r--r--  1 khuck khuck     70288 Sep 11 12:20 hdf5_500var_100steps.txt
-rw-r--r--  1 khuck khuck      2079 Sep 11 14:11 pipe2_bp4.xml
-rwxrwxr-x  1 khuck khuck      1597 Sep 11 16:20 runjob-memberwork.sh
-rwxrwxr-x  1 khuck khuck      1646 Sep 11 16:43 runjob.sh
-rw-rw-r--  1 khuck khuck   1685251 Sep 11 16:44 tau-test.632344
-rw-r--r--  1 khuck khuck     70286 Sep 11 19:31 hdf5_500var_20steps.txt
-rw-rw-r--  1 khuck khuck   1684292 Sep 11 19:32 tau-test.632722
-rwxrwxr-x  1 khuck khuck      1603 Sep 11 19:47 runjob-memberwork-16-nodes.sh
-rw-rw-r--  1 khuck khuck   1695086 Sep 11 20:03 tau-test.632742
-rw-rw-r--  1 khuck khuck   1687339 Sep 12 14:22 tau-test.633702
-rwxrwxr-x  1 khuck khuck      1640 Sep 13 11:34 runjob-memberwork-lipeng.sh
-rw-rw-r--  1 khuck khuck   1687461 Sep 13 11:49 tau-test.635110
drwx------ 19 khuck khuck    262144 Sep 13 12:48 ..
-rw-r--r--  1 khuck khuck      2137 Sep 16 16:52 pipe2_hdf5.xml
drwxrwxr-x  2 khuck khuck      4096 Sep 16 23:53 1node
-rw-rw-r--  1 khuck khuck   1730712 Sep 17 00:31 tau-test.639665
-rwxrwxr-x  1 khuck khuck      1639 Sep 17 00:51 runjob-memberwork-lipeng-400.sh
-rw-r--r--  1 khuck khuck       420 Sep 17 01:19 native_write_perf.txt
-rw-r--r--  1 khuck khuck 126511730 Sep 17 01:19 native-tauprofile.xml
-rw-r--r--  1 khuck khuck       380 Sep 17 01:20 engine_write_perf.txt
-rw-r--r--  1 khuck khuck 125760818 Sep 17 01:20 engine-tauprofile.xml
-rw-r--r--  1 khuck khuck       380 Sep 17 01:20 bp4_write_perf.txt
-rw-r--r--  1 khuck khuck 123548173 Sep 17 01:20 bp4-tauprofile.xml
drwxrwxr-x  3 khuck khuck    262144 Sep 17 01:20 .
-rw-rw-r--  1 khuck khuck   1730693 Sep 17 01:20 tau-test.639695
[khuck@login2.summit hdf5_test]$ gzip *tauprofile.xml
[khuck@login2.summit hdf5_test]$ ls -latr
total 86486
-rw-r--r--  1 khuck khuck    70286 Sep 11 12:20 hdf5_500var_10steps.txt
-rw-r--r--  1 khuck khuck    70288 Sep 11 12:20 hdf5_500var_100steps.txt
-rw-r--r--  1 khuck khuck     2079 Sep 11 14:11 pipe2_bp4.xml
-rwxrwxr-x  1 khuck khuck     1597 Sep 11 16:20 runjob-memberwork.sh
-rwxrwxr-x  1 khuck khuck     1646 Sep 11 16:43 runjob.sh
-rw-rw-r--  1 khuck khuck  1685251 Sep 11 16:44 tau-test.632344
-rw-r--r--  1 khuck khuck    70286 Sep 11 19:31 hdf5_500var_20steps.txt
-rw-rw-r--  1 khuck khuck  1684292 Sep 11 19:32 tau-test.632722
-rwxrwxr-x  1 khuck khuck     1603 Sep 11 19:47 runjob-memberwork-16-nodes.sh
-rw-rw-r--  1 khuck khuck  1695086 Sep 11 20:03 tau-test.632742
-rw-rw-r--  1 khuck khuck  1687339 Sep 12 14:22 tau-test.633702
-rwxrwxr-x  1 khuck khuck     1640 Sep 13 11:34 runjob-memberwork-lipeng.sh
-rw-rw-r--  1 khuck khuck  1687461 Sep 13 11:49 tau-test.635110
drwx------ 19 khuck khuck   262144 Sep 13 12:48 ..
-rw-r--r--  1 khuck khuck     2137 Sep 16 16:52 pipe2_hdf5.xml
drwxrwxr-x  2 khuck khuck     4096 Sep 16 23:53 1node
-rw-rw-r--  1 khuck khuck  1730712 Sep 17 00:31 tau-test.639665
-rwxrwxr-x  1 khuck khuck     1639 Sep 17 00:51 runjob-memberwork-lipeng-400.sh
-rw-r--r--  1 khuck khuck      420 Sep 17 01:19 native_write_perf.txt
-rw-r--r--  1 khuck khuck 11196472 Sep 17 01:19 native-tauprofile.xml.gz
-rw-r--r--  1 khuck khuck      380 Sep 17 01:20 engine_write_perf.txt
-rw-r--r--  1 khuck khuck 11015741 Sep 17 01:20 engine-tauprofile.xml.gz
-rw-r--r--  1 khuck khuck      380 Sep 17 01:20 bp4_write_perf.txt
-rw-r--r--  1 khuck khuck 10549352 Sep 17 01:20 bp4-tauprofile.xml.gz
-rw-rw-r--  1 khuck khuck  1730693 Sep 17 01:20 tau-test.639695
drwxrwxr-x  3 khuck khuck   262144 Sep 17 01:31 .
[khuck@login2.summit hdf5_test]$ rsync -avz *.gz omega.nic.uoregon.edu:.
Password:
X11 forwarding request failed on channel 0
building file list ... done
bp4-tauprofile.xml.gz
engine-tauprofile.xml.gz
native-tauprofile.xml.gz

sent 31,413,953 bytes  received 64,676 bytes  4,197,150.53 bytes/sec
total size is 32,761,565  speedup is 1.04
[khuck@login2.summit hdf5_test]$ packet_write_wait: Connection to 128.219.134.72 port 22: Broken pipe
khuck@eduroam062-144:~$ 
khuck@eduroam062-144:~$ ssh summit
****************************************************************************
                          NOTICE TO USERS

This is a Federal computer system and is the property of the United States
Government.  It is for authorized use only.  Users (authorized or
unauthorized) have no explicit or implicit expectation of privacy.

Any or all uses of this system and all files on this system may be
intercepted, monitored, recorded, copied, audited, inspected, and disclosed
to authorized site, Department of Energy, and law enforcement personnel, as
well as authorized officials of other agencies, both domestic and foreign.
By using this system, the user consents to such interception, monitoring,
recording, copying, auditing, inspection, and disclosure at the discretion
of authorized site or Department of Energy personnel.

Unauthorized or improper use of this system may result in administrative
disciplinary action and civil and criminal penalties.  By continuing to use
this system you indicate your awareness of and consent to these terms and
conditions of use.  LOG OFF IMMEDIATELY if you do not agree to the
conditions stated in this warning.
****************************************************************************
PASSCODE: 
Warning: No xauth data; using fake authentication data for X11 forwarding.
Last login: Mon Sep 16 23:45:26 2019 from eduroam062-144.wl.anl-external.org
[khuck@login2.summit ~]$ cd $MEMBERWORK/gen010
-bash: cd: /gpfs/alpine/scratch/khuck/gen010: Stale file handle
[khuck@login2.summit ~]$ cd $MEMBERWORK/gen010
-bash: cd: /gpfs/alpine/scratch/khuck/gen010: Stale file handle
[khuck@login2.summit ~]$ cd /gpfs/alpine/scratch/khuck
-bash: cd: /gpfs/alpine/scratch/khuck: Stale file handle
[khuck@login2.summit ~]$ cd /gpfs
[khuck@login2.summit gpfs]$ cd alpine
-bash: cd: alpine: Stale file handle
[khuck@login2.summit gpfs]$ ls
ls: cannot access alpine: Stale file handle
alpine  alpinetds  automountdir
[khuck@login2.summit gpfs]$ cd
[khuck@login2.summit ~]$ cd src/papi
-bash: cd: src/papi: No such file or directory
[khuck@login2.summit ~]$ cd
[khuck@login2.summit ~]$ cd src
[khuck@login2.summit src]$ ls
ADIOS2       RAPIDS       allreduce      libfabric-1.6.2         pdt.tgz           sos_flow_experiments  test
ADIOS2.mine  Rice         allreduce.tgz  libfabric-1.6.2.tar.gz  pdtoolkit-3.23    super-project-svn
GTC_s        XGC-Devel    chaos          libunwind               pdtoolkit-3.25.1  sweep3d
MONA         adios2_greg  junmin.tar     nbody                   pio1_7_1          tau-2.23.2b3
MPAS         adiosvm      kevin.tgz      openmp_mpi              sos_flow          tau2
[khuck@login2.summit src]$ cd tau2
[khuck@login2.summit tau2]$ cat .all_configs 
 -openmp -mpi
 -openmp -mpi -cc=cc -c++=CC -fortran=cray -arch=xt3
 -DISABLESHARED -arch=craycnl -mpi -mpiinc=/opt/cray/mpt/5.6.3/gni/mpich2-cray/74/include -mpilib=/opt/cray/mpt/5.6.3/gni/mpich2-cray/74/lib -pdt=/ccs/home/khuck/src/pdtoolkit-3.19 -papi=/opt/cray/papi/5.0.1/perf_events/no-cuda/ -c++=CC\ -hgnu -pthread
 -DISABLESHARED -arch=craycnl -mpi -mpiinc=/opt/cray/mpt/5.6.3/gni/mpich2-cray/74/include -mpilib=/opt/cray/mpt/5.6.3/gni/mpich2-cray/74/lib -pdt=/ccs/home/khuck/src/pdtoolkit-3.19 -papi=/opt/cray/papi/5.0.1/perf_events/no-cuda/ -c++=CC\ -hgnu -openmp -opari
 -DISABLESHARED -arch=craycnl -mpi -mpiinc=/opt/cray/mpt/5.6.3/gni/mpich2-cray/74/include -mpilib=/opt/cray/mpt/5.6.3/gni/mpich2-cray/74/lib -pdt=/ccs/home/khuck/src/pdtoolkit-3.19 -papi=/opt/cray/papi/5.0.1/perf_events/no-cuda/ -c++=crayCC -cc=craycc -fortran=cray -openmp -opari
 -DISABLESHARED -arch=craycnl -mpi -mpiinc=/opt/cray/mpt/5.6.3/gni/mpich2-cray/74/include -mpilib=/opt/cray/mpt/5.6.3/gni/mpich2-cray/74/lib -pdt=/ccs/home/khuck/src/pdtoolkit-3.19 -papi=/opt/cray/papi/5.0.1/perf_events/no-cuda/ -fortran=cray -openmp -opari
 -DISABLESHARED -arch=craycnl -mpi -mpiinc=/opt/cray/mpt/5.6.3/gni/mpich2-cray/74/include -mpilib=/opt/cray/mpt/5.6.3/gni/mpich2-cray/74/lib -pdt=/ccs/home/khuck/src/pdtoolkit-3.19 -papi=/opt/cray/papi/5.0.1/perf_events/no-cuda/ -fortran=cray -openmp -opari1
 --help
 -pdt=/ccs/home/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -mpi -mpiinc=/opt/cray/mpt/6.2.0/gni/mpich2-pgi/121/include -mpilib=/opt/cray/mpt/6.2.0/gni/mpich2-pgi/121/lib -fortran=pgi
 -pdt=/ccs/home/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -mpi -mpiinc=/opt/cray/mpt/6.2.0/gni/mpich2-pgi/121/include -mpilib=/opt/cray/mpt/6.2.0/gni/mpich2-pgi/121/lib -fortran=pgi -arch=craycnl
 -pdt=/ccs/home/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -mpi -mpiinc=/opt/cray/mpt/6.2.0/gni/mpich2-pgi/121/include -mpilib=/opt/cray/mpt/6.2.0/gni/mpich2-pgi/121/lib -fortran=pgi -bfd=download -unwind=download -arch=craycnl
 -pdt=/ccs/home/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -mpi -mpiinc=/opt/cray/mpt/6.2.0/gni/mpich2-cray/81/include -mpilib=/opt/cray/mpt/6.2.0/gni/mpich2-cray/81/lib -fortran=cray -bfd=download -unwind=download -arch=craycnl
 -pdt=/ccs/home/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -mpi -mpiinc=/opt/cray/mpt/6.2.0/gni/mpich2-gnu/48/include -mpilib=/opt/cray/mpt/6.2.0/gni/mpich2-gnu/48/lib -fortran=gfortran -bfd=download -unwind=download -arch=craycnl
 -pdt=/ccs/home/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -mpi -mpiinc=/opt/cray/mpt/6.2.0/gni/mpich2-gnu/48/include -mpilib=/opt/cray/mpt/6.2.0/gni/mpich2-gnu/48/lib -fortran=cray -bfd=download -unwind=download -arch=craycnl
 -pdt=/ccs/home/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -mpi -mpiinc=/opt/cray/mpt/6.2.0/gni/mpich2-gnu/48/include -mpilib=/opt/cray/mpt/6.2.0/gni/mpich2-gnu/48/lib -fortran=cray -bfd=download -unwind=download -arch=craycnl -prefix=/lustre/atlas/proj-shared/csc103/khuck
 -pdt=/ccs/home/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -mpi -mpiinc=/opt/cray/mpt/6.2.0/gni/mpich2-gnu/48/include -mpilib=/opt/cray/mpt/6.2.0/gni/mpich2-gnu/48/lib -fortran=cray -bfd=download -unwind=download -arch=craycnl -prefix=/lustre/atlas/proj-shared/csc103/khuck -prefix=/lustre/atlas/proj-shared/csc103/khuck/tau2
 -pdt=/ccs/home/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -mpi -mpiinc=/opt/cray/mpt/6.2.0/gni/mpich2-gnu/48/include -mpilib=/opt/cray/mpt/6.2.0/gni/mpich2-gnu/48/lib -fortran=cray -bfd=download -unwind=download -arch=craycnl -prefix=/lustre/atlas/proj-shared/csc103/khuck -prefix=/lustre/atlas/proj-shared/csc103/khuck/tau2 -cuda=/opt/nvidia/cudatoolkit/5.5.20-1.0402.7700.8.1
 -pdt=/ccs/home/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -fortran=cray -bfd=download -unwind=download -arch=craycnl -prefix=/lustre/atlas/proj-shared/csc103/khuck -cuda=/opt/nvidia/cudatoolkit/5.5.20-1.0402.7700.8.1
 -pdt=/ccs/home/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -fortran=cray -bfd=download -unwind=download -arch=craycnl -prefix=/lustre/atlas/proj-shared/csc103/khuck/tau2 -cuda=/opt/nvidia/cudatoolkit/5.5.20-1.0402.7700.8.1 -mpi
 -pdt=/ccs/home/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -fortran=cray -bfd=download -unwind=download -arch=craycnl -prefix=/lustre/atlas/proj-shared/csc103/khuck/tau2 -mpi
 -pdt=/ccs/home/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -fortran=cray -bfd=download -unwind=download -arch=craycnl -prefix=/lustre/atlas/proj-shared/csc103/khuck/tau2 -shmem
 -arch=craycnl -mpi -pdt=/ccs/proj/super/TOOLS/pdt/pdtoolkit-3.20 -pdt_c++=/usr/bin/g++ -cuda=/opt/nvidia/cudatoolkit/default -prefix=/lustre/atlas2/csc103/scratch/khuck/tau-2.23.2b3
 -arch=craycnl -mpi -pdt=/ccs/proj/super/TOOLS/pdt/pdtoolkit-3.20 -pdt_c++=/usr/bin/g++ -cuda=/opt/nvidia/cudatoolkit/default -prefix=/lustre/atlas2/csc103/scratch/khuck/tau2
 -arch=craycnl -mpi -pdt=/ccs/proj/super/TOOLS/pdt/pdtoolkit-3.20 -pdt_c++=/usr/bin/g++ -cuda=/opt/nvidia/cudatoolkit/default -prefix=/lustre/atlas2/csc103/scratch/khuck/tau2 -bfd=download -unwind=download -iowrapper
 -arch=craycnl -prefix=/ccs/home/khuck/install/tau-test -jdk=/opt/java/jdk1.7.0_45 -bfd=download
 -arch=craycnl -bfd=download -unwind=download -mpi
 -arch=craycnl -bfd=download -unwind=download -mpi -pdt=/ccs/home/khuck/install/pdtoolkit-3.20
 -ompt=download -arch=craycnl
 -mpi -arch=craycnl -sos=/ccs/home/khuck/src/sos_flow/build-titan -pthread -adios=/ccs/home/khuck/src/chaos/adios/ADIOS-gcc
 -mpi -arch=craycnl -sos=/ccs/home/khuck/src/sos_flow/build-titan -pthread -adios=/ccs/home/khuck/src/chaos/adios/ADIOS-gcc -bfd=download
 -mpi -arch=craycnl -sos=/ccs/home/khuck/src/sos_flow/build-titan -pthread -adios=/ccs/home/khuck/src/chaos/adios/ADIOS-gcc -bfd=download -DISABLESHARED
 -ompt=download -arch=craycnl
 -ompt=download -bfd=download -arch=craycnl
 -ompt=download -bfd=download -arch=craycnl -DISABLESHARED
 -bfd=download -arch=craycnl -DISABLESHARED
 -arch=craycnl -DISABLESHARED
 -mpi -arch=craycnl -sos=/ccs/home/khuck/src/sos_flow/build-titan -pthread -adios=/ccs/home/khuck/src/chaos/adios/ADIOS-gcc -bfd=download -DISABLESHARED
 -prefix=/lustre/atlas/proj-shared/csc103/khuck/tau2 -mpi -arch=craycnl -sos=/ccs/home/khuck/src/sos_flow/build-titan -pthread -adios=/ccs/home/khuck/src/chaos/adios/ADIOS-gcc -bfd=download
 -mpi -arch=craycnl -sos=/ccs/home/khuck/src/sos_flow/build-titan -pthread -adios=/ccs/home/khuck/src/chaos/adios/ADIOS-gcc -bfd=download -useropt=-g#-Og
 -mpi -arch=craycnl -sos=/ccs/home/khuck/src/sos_flow/build-titan -pthread -adios=/ccs/home/khuck/src/chaos/adios/ADIOS-gcc -useropt=-g#-Og
 -prefix=/lustre/atlas/proj-shared/csc103/khuck/tau2 -mpi -arch=craycnl -sos=/ccs/home/khuck/src/sos_flow/build-titan -pthread -adios=/ccs/home/khuck/src/chaos/adios/ADIOS-gcc -bfd=download -useropt=-g#-Og

 -prefix=/lustre/atlas/proj-shared/csc103/khuck/tau2 -mpi -arch=craycnl -sos=/ccs/home/khuck/src/sos_flow/build-titan -pthread -adios=/ccs/home/khuck/src/chaos/adios/ADIOS-gcc -bfd=download
 -prefix=/lustre/atlas/scratch/khuck/csc143/tau2 -mpi -arch=craycnl -pthread -bfd=download
 -prefix=/lustre/atlas/scratch/khuck/csc143/tau2 -mpi -arch=craycnl -pthread -bfd=download -otf=download
 -mpi -pthread -bfd=download -otf=download -arch=ibm64linux -prefix=/gpfs/alpine/scratch/khuck/csc143/tau2_master
 -prefix=/gpfs/alpine/scratch/khuck/gen010/tau2 -mpi -pthread -bfd=download -otf=download -arch=ibm64linux
 -unwind=download -prefix=/gpfs/alpine/scratch/khuck/gen010/tau2 -mpi -pthread -bfd=download -otf=download -arch=ibm64linux
 -unwind=/gpfs/alpine/scratch/khuck/gen010/libunwind/master -prefix=/gpfs/alpine/scratch/khuck/gen010/tau2 -mpi -pthread -bfd=download -otf=download -arch=ibm64linux
 -unwind=download -prefix=/gpfs/alpine/scratch/khuck/gen010/tau2 -mpi -pthread -bfd=download -otf=download -arch=ibm64linux
 -bfd=download -unwind=download -otf2=download -prefix=/ccs/proj/gen010/tau2/summit-xlc-16.01.0001.0003
 -bfd=download -unwind=download -otf=download -prefix=/ccs/proj/gen010/tau2/summit-xlc-16.01.0001.0003
 -bfd=download -unwind=download -otf=download -prefix=/ccs/proj/gen010/tau2/summit-xlc-16.01.0001.0003 -pdt=/ccs/proj/gen010/tau2/pdt-3.25.1 -pdt_c++=g++ -mpi -cc=xlc -c++=xlC -fortran=ibm
 -bfd=download -unwind=download -otf=download -prefix=/ccs/proj/gen010/tau2/summit-xlc-16.01.0001.0003 -pdt=/ccs/proj/gen010/tau2/pdt-3.25.1 -pdt_c++=g++ -mpi -cc=xlc -c++=xlC -fortran=ibm -pthread
 -bfd=download -prefix=/gpfs/alpine/world-shared/gen010/tau2/summit-xlc-16.01.0001.0003
 -papi=/autofs/nccs-svm1_sw/summit/.swci/0-core/opt/spack/20180914/linux-rhel7-ppc64le/gcc-4.8.5/papi-5.6.0-xhd3soyh4mzxlhqmtinhylnchxuqkshb -bfd=download -unwind=download -otf=download -prefix=/ccs/proj/gen010/tau2/summit-xlc-16.01.0001.0003 -pdt=/ccs/proj/gen010/tau2/pdt-3.25.1 -pdt_c++=g++ -mpi -cc=xlc -c++=xlC -fortran=ibm -pthread
 -papi=/autofs/nccs-svm1_sw/summit/.swci/0-core/opt/spack/20180914/linux-rhel7-ppc64le/gcc-4.8.5/papi-5.6.0-xhd3soyh4mzxlhqmtinhylnchxuqkshb -bfd=download -unwind=download -otf=download -prefix=/gpfs/alpine/world-shared/gen010/tau2/summit-xlc-16.01.0001.0003 -pdt=/ccs/proj/gen010/tau2/pdt-3.25.1 -pdt_c++=g++ -mpi -cc=xlc -c++=xlC -fortran=ibm -pthread
 -mpi -bfd=download -unwind=download -otf=download -pdt=/ccs/proj/gen010/tau2/pdt-3.25.1 -pdt_c++=g++
 -pdt=/ccs/home/khuck/src/pdtoolkit-3.25.1 -tag=adios2_hdf5 -dwarf=download -elf=download -unwind=download -otf=download -pthread -mpi -iowrapper
 -pdt=/ccs/home/khuck/src/pdtoolkit-3.25.1 -tag=adios2_hdf5 -dwarf=download -elf=download -unwind=download -otf=download -pthread -mpi -iowrapper -prefix=/gpfs/alpine/scratch/khuck/gen010/tau2_adios2
[khuck@login2.summit tau2]$ cat .all_configs | grep papi
 -DISABLESHARED -arch=craycnl -mpi -mpiinc=/opt/cray/mpt/5.6.3/gni/mpich2-cray/74/include -mpilib=/opt/cray/mpt/5.6.3/gni/mpich2-cray/74/lib -pdt=/ccs/home/khuck/src/pdtoolkit-3.19 -papi=/opt/cray/papi/5.0.1/perf_events/no-cuda/ -c++=CC\ -hgnu -pthread
 -DISABLESHARED -arch=craycnl -mpi -mpiinc=/opt/cray/mpt/5.6.3/gni/mpich2-cray/74/include -mpilib=/opt/cray/mpt/5.6.3/gni/mpich2-cray/74/lib -pdt=/ccs/home/khuck/src/pdtoolkit-3.19 -papi=/opt/cray/papi/5.0.1/perf_events/no-cuda/ -c++=CC\ -hgnu -openmp -opari
 -DISABLESHARED -arch=craycnl -mpi -mpiinc=/opt/cray/mpt/5.6.3/gni/mpich2-cray/74/include -mpilib=/opt/cray/mpt/5.6.3/gni/mpich2-cray/74/lib -pdt=/ccs/home/khuck/src/pdtoolkit-3.19 -papi=/opt/cray/papi/5.0.1/perf_events/no-cuda/ -c++=crayCC -cc=craycc -fortran=cray -openmp -opari
 -DISABLESHARED -arch=craycnl -mpi -mpiinc=/opt/cray/mpt/5.6.3/gni/mpich2-cray/74/include -mpilib=/opt/cray/mpt/5.6.3/gni/mpich2-cray/74/lib -pdt=/ccs/home/khuck/src/pdtoolkit-3.19 -papi=/opt/cray/papi/5.0.1/perf_events/no-cuda/ -fortran=cray -openmp -opari
 -DISABLESHARED -arch=craycnl -mpi -mpiinc=/opt/cray/mpt/5.6.3/gni/mpich2-cray/74/include -mpilib=/opt/cray/mpt/5.6.3/gni/mpich2-cray/74/lib -pdt=/ccs/home/khuck/src/pdtoolkit-3.19 -papi=/opt/cray/papi/5.0.1/perf_events/no-cuda/ -fortran=cray -openmp -opari1
 -papi=/autofs/nccs-svm1_sw/summit/.swci/0-core/opt/spack/20180914/linux-rhel7-ppc64le/gcc-4.8.5/papi-5.6.0-xhd3soyh4mzxlhqmtinhylnchxuqkshb -bfd=download -unwind=download -otf=download -prefix=/ccs/proj/gen010/tau2/summit-xlc-16.01.0001.0003 -pdt=/ccs/proj/gen010/tau2/pdt-3.25.1 -pdt_c++=g++ -mpi -cc=xlc -c++=xlC -fortran=ibm -pthread
 -papi=/autofs/nccs-svm1_sw/summit/.swci/0-core/opt/spack/20180914/linux-rhel7-ppc64le/gcc-4.8.5/papi-5.6.0-xhd3soyh4mzxlhqmtinhylnchxuqkshb -bfd=download -unwind=download -otf=download -prefix=/gpfs/alpine/world-shared/gen010/tau2/summit-xlc-16.01.0001.0003 -pdt=/ccs/proj/gen010/tau2/pdt-3.25.1 -pdt_c++=g++ -mpi -cc=xlc -c++=xlC -fortran=ibm -pthread
[khuck@login2.summit tau2]$ cd ..
[khuck@login2.summit src]$ ls
ADIOS2       RAPIDS       allreduce      libfabric-1.6.2         pdt.tgz           sos_flow_experiments  test
ADIOS2.mine  Rice         allreduce.tgz  libfabric-1.6.2.tar.gz  pdtoolkit-3.23    super-project-svn
GTC_s        XGC-Devel    chaos          libunwind               pdtoolkit-3.25.1  sweep3d
MONA         adios2_greg  junmin.tar     nbody                   pio1_7_1          tau-2.23.2b3
MPAS         adiosvm      kevin.tgz      openmp_mpi              sos_flow          tau2
[khuck@login2.summit src]$ exit
logout
Connection to summit.olcf.ornl.gov closed.
khuck@eduroam062-144:~$ ssh summit
****************************************************************************
                          NOTICE TO USERS

This is a Federal computer system and is the property of the United States
Government.  It is for authorized use only.  Users (authorized or
unauthorized) have no explicit or implicit expectation of privacy.

Any or all uses of this system and all files on this system may be
intercepted, monitored, recorded, copied, audited, inspected, and disclosed
to authorized site, Department of Energy, and law enforcement personnel, as
well as authorized officials of other agencies, both domestic and foreign.
By using this system, the user consents to such interception, monitoring,
recording, copying, auditing, inspection, and disclosure at the discretion
of authorized site or Department of Energy personnel.

Unauthorized or improper use of this system may result in administrative
disciplinary action and civil and criminal penalties.  By continuing to use
this system you indicate your awareness of and consent to these terms and
conditions of use.  LOG OFF IMMEDIATELY if you do not agree to the
conditions stated in this warning.
****************************************************************************
PASSCODE: 
Warning: No xauth data; using fake authentication data for X11 forwarding.
Last login: Tue Sep 17 09:57:17 2019 from eduroam062-144.wl.anl-external.org
[khuck@login2.summit ~]$ cd src     
[khuck@login2.summit src]$ ls
ADIOS2       RAPIDS       allreduce      libfabric-1.6.2         pdt.tgz           sos_flow_experiments  test
ADIOS2.mine  Rice         allreduce.tgz  libfabric-1.6.2.tar.gz  pdtoolkit-3.23    super-project-svn
GTC_s        XGC-Devel    chaos          libunwind               pdtoolkit-3.25.1  sweep3d
MONA         adios2_greg  junmin.tar     nbody                   pio1_7_1          tau-2.23.2b3
MPAS         adiosvm      kevin.tgz      openmp_mpi              sos_flow          tau2
[khuck@login2.summit src]$ cd ..
[khuck@login2.summit ~]$ ls -latr
total 33284
drwxr-xr-x    2 khuck users     4096 Apr 27  2007 www.old
drwx------    2 khuck users     4096 Apr 27  2007 private
-rw-------    1 khuck users     6708 Jul 28  2007 .viminfo.tmp
-rw-r--r--    1 khuck users     2129 Aug 13  2007 .modulesbeginenv.jaguar9
-rw-r--r--    1 khuck users      582 Oct 29  2007 .modulesbeginenv.jaguar12.ccs.ornl.gov
-rw-r--r--    1 khuck users      566 Oct 30  2007 .modulesbeginenv.jaguar13.ccs.ornl.gov
-rw-r--r--    1 khuck khuck     3334 Apr 21  2010 .modulesbeginenv.jaguar15
drwxr-xr-x    2 khuck khuck     4096 Apr 21  2010 xt5
-rw-r--r--    1 khuck khuck     3638 Apr 22  2010 .modulesbeginenv.jaguar12
-rw-r--r--    1 khuck khuck     3637 Apr 22  2010 .modulesbeginenv.jaguar16
-rwxr-xr-x    1 khuck khuck      231 Apr 22  2010 sourceme.gcc
-rw-r--r--    1 khuck khuck     3638 Apr 22  2010 .modulesbeginenv.jaguar14
drwxr-xr-x    2 khuck khuck     4096 Apr 26  2010 contrib
-rw-r--r--    1 khuck khuck     3335 Apr 27  2010 .modulesbeginenv.jaguar13
drwxr-xr-x    4 khuck khuck     4096 Apr 27  2010 elmedico
-rw-r--r--    1 khuck users     1632 Apr 27  2010 .bashrc
drwx------    2 khuck khuck     4096 May 14  2010 .gconf
drwx------    2 khuck khuck     4096 May 14  2010 .gconfd
-rw-r--r--    1 khuck khuck     3569 May 14  2010 .modulesbeginenv.jaguar11
-rw-r--r--    1 khuck khuck     3267 May 14  2010 .modulesbeginenv.jaguar10
-rw-------    1 khuck khuck  1960830 May 17  2010 .fonts.cache-2
-rw-r--r--    1 khuck khuck    31429 May 25  2010 native.txt
-rw-r--r--    1 khuck khuck     3136 Jun 10  2010 .modulesbeginenv.jaguar-ext2
-rw-r--r--    1 khuck khuck     3474 Jun 11  2010 archfind.txt
-rw-r--r--    1 khuck khuck     9849 Jun 11  2010 archfind.c
-rw-r--r--    1 khuck khuck     3098 Jul 12  2010 .modulesbeginenv.jaguar-ext4
-rw-r--r--    1 khuck khuck     9293 Sep 23  2010 pflotran.in
-rwxr-xr-x    1 khuck khuck     3042 Oct 13  2010 archfind
-rwxr-xr-x    1 khuck khuck       90 Oct 15  2010 testit.sh
-rw-------    1 khuck khuck      307 Oct 26  2010 .joe_state
drwxr-xr-x    4 khuck khuck     4096 Feb 13  2011 PFLOTRAN
-rw-r--r--    1 khuck khuck     3053 Feb 24  2011 .modulesbeginenv.jaguar-ext3
-rw-r--r--    1 khuck khuck     3312 Apr  4  2011 .modulesbeginenv.jaguarpf-login7
-rw-------    1 khuck khuck       14 Apr 15  2011 .gnuplot_history
drwxr-xr-x    4 khuck khuck     4096 Apr 15  2011 PEPC
drwx------    2 khuck khuck     4096 Apr 19  2011 .paraver
-rw-r--r--    1 khuck khuck   241072 May 30  2011 npb-serial.tgz
-rw-r--r--    1 khuck khuck     3000 Jun  7  2011 .modulesbeginenv.jaguar-ext1
-rw-r--r--    1 khuck khuck     3648 Jun  9  2011 .modulesbeginenv.jaguarpf-login4
-rw-r--r--    1 khuck khuck     3262 Jun  9  2011 .modulesbeginenv.jaguarpf-login3
-rw-r--r--    1 khuck khuck     3263 Jun 12  2011 .modulesbeginenv.jaguarpf-login6
-rw-r--r--    1 khuck khuck     3312 Jun 14  2011 .modulesbeginenv.jaguarpf-login8
-rw-r--r--    1 khuck khuck     3280 Jun 14  2011 .modulesbeginenv.jaguarpf-login1
-rw-r--r--    1 khuck khuck     3313 Jun 17  2011 .modulesbeginenv.jaguarpf-login2
-rw-r--r--    1 khuck khuck     3357 Nov 30  2011 .modulesbeginenv.jaguarpf-login5
drwxr-xr-x    4 khuck khuck     4096 Jun 20  2012 gllort
-rw-r--r--    1 khuck khuck  9211946 Jul 18  2012 examples_for_khuck.tar.gz
-rw-r--r--    1 khuck khuck    23496 Aug  8  2012 queue.txt
-rw-r--r--    1 khuck khuck    29251 Aug  8  2012 xtnodestat.txt
-rw-r--r--    1 khuck khuck    23340 Aug  8  2012 showq.txt
drwxr-xr-x    3 khuck khuck     4096 Aug 28  2012 .subversion
lrwxrwxrwx    1 khuck khuck       28 Mar 26  2013 work -> /lustre/widow3/scratch/khuck
lrwxrwxrwx    1 khuck khuck       28 Mar 26  2013 work2 -> /lustre/widow2/scratch/khuck
-rw-r--r--    1 khuck khuck   152355 Jul 16  2013 titan_tau_build.tgz
drwxr-xr-x    8 khuck khuck     4096 Aug  8  2013 titan_tau_build
-rw-r--r--    1 khuck khuck   152534 Aug  8  2013 fixed.tgz
lrwxrwxrwx    1 root  root        43 Dec  6  2013 .yesterday -> /autofs/na3_home1/.snapshot/nightly.0/khuck
-rw-r--r--    1 khuck khuck  5376381 Jan 13  2014 processor
lrwxrwxrwx    1 khuck khuck       35 Sep 10  2014 scratch -> /lustre/atlas2/csc103/scratch/khuck
drwxr-xr-x    4 khuck khuck     4096 Aug 12  2015 install
drwxr-xr-x    3 khuck khuck     4096 Nov  2  2015 intel
drwxr-xr-x    3 khuck khuck     4096 May 10  2017 .matplotlib
drwxrwxr-x    3 khuck khuck     4096 Sep 11  2017 .lmod.d
drwxrw----    3 khuck khuck     4096 Sep 11  2017 .pki
drwx------    2 khuck khuck     4096 Sep 20  2017 .fontconfig
drwxrwxr-x    6 khuck khuck     4096 Sep 20  2017 .cache
-rw-------    1 khuck khuck        0 Sep 25  2017 .odbc.ini
-rw-r--r--    1 khuck khuck  1493428 Oct  6  2017 sos_to_vtk.zip
-rwxr-xr-x    1 khuck khuck    25199 Oct  9  2017 extract-reader.py
-rwxr-xr-x    1 khuck khuck       45 Oct 10  2017 ecp.sh
drwx------    2 khuck khuck     4096 Oct 16  2017 coupling
drwxr-xr-x    5 khuck khuck     4096 Dec  8  2017 .ddt
drwxrwxr-x    2 khuck khuck     4096 Dec  8  2017 pgi-backup
drwxr-xr-x    3 khuck khuck     4096 Dec 18  2017 documentation_tests
-rw-r--r--    1 khuck khuck      766 Jan 21  2018 sos_config.json
-rwxr-xr-x    1 khuck khuck    17026 Jan 23  2018 plot_scatterplot.py
-rwx------    1 khuck khuck    17239 Jan 25  2018 plot_scatterplot_non_periodic.py
lrwxrwxrwx    1 khuck khuck       77 Jan 25  2018 stagerun -> /lustre/atlas/world-shared/csc143/CODAR_demo/titan.gnu/epsi-coupling/stagerun
lrwxrwxrwx    1 khuck khuck       81 Jan 25  2018 setmethod.py -> /lustre/atlas/world-shared/csc143/CODAR_demo/titan.gnu/epsi-coupling/setmethod.py
lrwxrwxrwx    1 khuck khuck       72 Jan 25  2018 sosd -> /lustre/atlas/world-shared/csc143/CODAR_demo/titan.gnu/sos_flow/bin/sosd
lrwxrwxrwx    1 khuck khuck       87 Jan 25  2018 dataspaces_server -> /lustre/atlas/world-shared/csc143/CODAR_demo/titan.gnu/dataspaces/bin/dataspaces_server
lrwxrwxrwx    1 khuck khuck       81 Jan 25  2018 XGC-1_inputs -> /lustre/atlas/world-shared/csc143/CODAR_demo/titan.gnu/epsi-coupling/XGC-1_inputs
drwx------    3 khuck khuck     4096 Jan 25  2018 XGC
drwxr-xr-x    3 khuck users     8192 Jan 25  2018 gtc_bench
drwx------    2 khuck khuck     4096 Jan 25  2018 May22017-32m-4r
drwx------    2 khuck khuck     4096 Jan 25  2018 edge_turb
drwx------    2 khuck khuck     4096 Jan 25  2018 edge_part
drwx------    2 khuck khuck     4096 Jan 25  2018 sos_scatterplot
-rw-------    1 khuck khuck      168 Jan 25  2018 sosd0.out
-rw-------    1 khuck khuck      142 Jan 25  2018 sosd1.out
-rw-------    1 khuck khuck      142 Jan 25  2018 sosd2.out
-rw-------    1 khuck khuck      142 Jan 25  2018 sosd3.out
-rw-------    1 khuck khuck      128 Jan 25  2018 dataspaces.conf
-rwxr-xr-x    1 khuck khuck    14773 Jan 26  2018 plot_scatterplot_sorted.py
-rw-r--r--    1 khuck khuck      446 Jan 31  2018 sos.sql
-rw-rw-r--    1 khuck khuck 12140658 Mar 12  2018 numpy-1.14.2-cp27-cp27m-manylinux1_x86_64.whl
drwxr-xr-x    8 khuck khuck     4096 Apr  2  2018 .allinea
drwxr-xr-x    2 khuck khuck     4096 Apr  2  2018 .cray_lgdb
-rw-r--r--    1 khuck khuck      152 Apr  3  2018 .gitconfig
drwx------    6 khuck khuck     4096 May 22  2018 w-4038372-N70
drwx------   12 khuck khuck     4096 Jun  4  2018 w-4062993-N70-PPN16
drwxr-xr-x   14 khuck khuck     4096 Aug  1  2018 otf2-2.1
-rw-------    1 khuck khuck      306 Aug  2  2018 .pyhistory
-rw-r--r--    1 khuck khuck       26 Aug  2  2018 .gdbinit
drwxr-xr-x    5 khuck khuck     4096 Aug  3  2018 .config
drwxr-xr-x    3 khuck khuck     4096 Aug  3  2018 .local
drwx------    3 khuck khuck     4096 Sep 27  2018 .nv
drwxrwxr-x    4 khuck khuck     4096 Dec 18  2018 PROTEAS
drwx------    2 khuck users     4096 Jan  8  2019 .ssh
-rw-r--r--    1 khuck khuck      294 Jan 18  2019 .wget-hsts
-rw-r--r--    1 khuck khuck       75 Jan 22  2019 loadspack.sh
drwxr-xr-x    4 khuck khuck     4096 Jan 22  2019 .spack
-rw-r--r--    1 khuck khuck     4697 Jan 22  2019 packages.yaml
drwxr-xr-x    8 khuck khuck     4096 Jan 22  2019 spack-configs
drwxr-xr-x    3 khuck khuck     4096 Feb 15  2019 bin
-rw-r--r--    1 khuck khuck     1000 Feb 16  2019 .vimrc
drwxr-xr-x    2 khuck khuck     4096 Mar 13  2019 tmp
-rw-rw-r--    1 khuck khuck        0 Apr  3 20:18 outputTest.txt
-rw-------    1 khuck khuck     5358 Apr 29 16:51 .sqlite_history
-rw-------    1 khuck khuck       54 Jul  3 16:09 .history
drwxrwxr-x    3 khuck khuck     4096 Jul  3 16:30 .cmake
drwxr-xr-x    2 khuck khuck     4096 Aug 15 19:19 .vim
-rwxrwxr-x    1 khuck khuck  2165120 Aug 16 18:29 nvml_power_limiting_test
-rw-------    1 khuck khuck      831 Aug 19 18:04 .lesshst
drwxrwxr-x   10 khuck khuck     4096 Aug 20 10:48 chimbuko-adios-performance-test
drwxr-xr-x   28 khuck users     4096 Sep 12 18:08 src
drwxrwxr-x    3 khuck khuck     4096 Sep 13 18:46 .java
drwxr-xr-x    3 khuck khuck     4096 Sep 13 18:47 .ParaProf
-rw-------    1 khuck khuck    27602 Sep 17 00:51 .viminfo
drwx------    2 khuck khuck     4096 Sep 17 01:21 .lsbatch
drwxr-xr-x 7554 root  root    245760 Sep 17 09:15 ..
-rw-r--r--    1 khuck users    19445 Sep 17 10:04 .bash_history
-rw-------    1 khuck khuck    14934 Sep 17 11:11 .Xauthority
drwx------   53 khuck users    12288 Sep 17 11:11 .
[khuck@login2.summit ~]$ cd chimbuko-adios-performance-test/
[khuck@login2.summit chimbuko-adios-performance-test]$ ls
5.2.1.tar.gz  adiosvm         build-pdt.sh    papi-5.7.0         pdt_install       tau2
ADIOS2        build-adios.sh  build-tau.sh    papi-5.7.0.tar.gz  pdtoolkit-3.25.1
adios_build   build-papi.sh   jemalloc-5.2.1  pdt.tgz            sourceme.sh
[khuck@login2.summit chimbuko-adios-performance-test]$ cd papi-5.7.0/
[khuck@login2.summit papi-5.7.0]$ ls
ChangeLogP400.txt   ChangeLogP414.txt  ChangeLogP510.txt  ChangeLogP541.txt  INSTALL.txt       go.sh
ChangeLogP410.txt   ChangeLogP420.txt  ChangeLogP511.txt  ChangeLogP543.txt  LICENSE.txt       man
ChangeLogP411.txt   ChangeLogP421.txt  ChangeLogP520.txt  ChangeLogP550.txt  README            papi.spec
ChangeLogP412.txt   ChangeLogP440.txt  ChangeLogP530.txt  ChangeLogP551.txt  README.md         src
ChangeLogP4121.txt  ChangeLogP500.txt  ChangeLogP532.txt  ChangeLogP560.txt  RELEASENOTES.txt
ChangeLogP413.txt   ChangeLogP501.txt  ChangeLogP540.txt  ChangeLogP570.txt  doc
[khuck@login2.summit papi-5.7.0]$ cd src
[khuck@login2.summit src]$ head config.log
This file contains any messages produced by compilers while
running configure, to aid debugging if configure makes a mistake.

It was created by PAPI configure 5.7.0.0, which was
generated by GNU Autoconf 2.69.  Invocation command line was

  $ ./configure --prefix=/gpfs/alpine/scratch/khuck/gen010/papi-5.7.0 --with-components=nvml lmsensors net

## --------- ##
## Platform. ##
[khuck@login2.summit src]$ module load gcc/
gcc/4.8.5  gcc/5.4.0  gcc/6.4.0  gcc/7.4.0  gcc/8.1.0  gcc/8.1.1  gcc/9.1.0  
[khuck@login2.summit src]$ module load gcc/8.1.1 cuda/
cuda/10.1.105  cuda/10.1.168  cuda/9.1.85    cuda/9.2.148   
[khuck@login2.summit src]$ module load gcc/8.1.1 cuda/9.2.148

Lmod is automatically replacing "xl/16.1.1-3" with "gcc/8.1.1".


Due to MODULEPATH changes, the following have been reloaded:
  1) spectrum-mpi/10.3.0.1-20190611

[khuck@login2.summit src]$ ./configure --prefix=$HOME/install/papi-5.7.0 --with-components="nvml lmsensors"   
checking for architecture... ppc64le
checking for OS... linux
checking for OS version... 4.14.0-115.8.1.el7a.ppc64le
checking for perf_event workaround level... autodetect
checking for if MIC should be used... no
checking for xlc... no
checking for icc... no
checking for gcc... gcc
checking whether the C compiler works... yes
checking for C compiler default output file name... a.out
checking for suffix of executables... 
checking whether we are cross compiling... no
checking for suffix of object files... o
checking whether we are using the GNU C compiler... yes
checking whether gcc accepts -g... yes
checking for gcc option to accept ISO C89... none needed
checking for xlf... no
checking for ifort... no
checking for gfortran... gfortran
checking whether we are using the GNU Fortran 77 compiler... yes
checking whether gfortran accepts -g... yes
checking for mpicc... mpicc
checking for gawk... gawk
checking how to run the C preprocessor... gcc -E
checking whether ln -s works... yes
checking whether make sets $(MAKE)... yes
checking for ranlib... ranlib
checking for grep that handles long lines and -e... /usr/bin/grep
checking for egrep... /usr/bin/grep -E
checking for ANSI C header files... yes
checking for sys/types.h... yes
checking for sys/stat.h... yes
checking for stdlib.h... yes
checking for string.h... yes
checking for memory.h... yes
checking for strings.h... yes
checking for inttypes.h... yes
checking for stdint.h... yes
checking for unistd.h... yes
checking minix/config.h usability... no
checking minix/config.h presence... no
checking for minix/config.h... no
checking whether it is safe to define __EXTENSIONS__... yes
checking for ANSI C header files... (cached) yes
checking for inline... inline
checking whether time.h and sys/time.h may both be included... yes
checking sys/time.h usability... yes
checking sys/time.h presence... yes
checking for sys/time.h... yes
checking c_asm.h usability... no
checking c_asm.h presence... no
checking for c_asm.h... no
checking intrinsics.h usability... no
checking intrinsics.h presence... no
checking for intrinsics.h... no
checking mach/mach_time.h usability... no
checking mach/mach_time.h presence... no
checking for mach/mach_time.h... no
checking sched.h usability... yes
checking sched.h presence... yes
checking for sched.h... yes
checking for gethrtime... no
checking for read_real_time... no
checking for time_base_to_time... no
checking for clock_gettime... yes
checking for mach_absolute_time... no
checking for sched_getcpu... yes
checking for dlopen and dlerror symbols in base system... not found
checking for dlopen and dlerror symbols in -ldl... found
checking for debug build... 
checking for -Wno-override-init... 1
checking for CPU type... 
checking for ffsll... yes
checking for working gettid... no
checking for working syscall(SYS_gettid)... yes
checking for working MMTIMER... no
checking for working CLOCK_REALTIME_HR POSIX 1b timer... no
checking for working CLOCK_REALTIME POSIX 1b timer... yes
checking for which real time clock to use... clock_realtime
checking for working __thread... yes
checking for high performance thread local storage... __thread
checking for working CLOCK_THREAD_CPUTIME_ID POSIX 1b timer... yes
checking for which virtual timer to use... clock_thread_cputime_id
checking for static user preset events... no
checking for static PAPI preset events... yes
checking for whether to build static library... yes
checking for whether to build shared library... yes
checking for static compile of tests and utilities... no
checking for linking with papi shared library of tests and utilities... no
checking for /sys/class/perfctr... no
checking for /dev/perfctr... no
checking for /sys/kernel/perfmon/version... no
checking for /proc/perfmon... no
checking for /proc/sys/kernel/perf_event_paranoid... yes
checking for libpfm4/include/perfmon/perf_event.h... yes
checking platform... linux-pe
checking for components to build... perf_event perf_event_uncore nvml lmsensors
checking for PAPI event CSV filename to use... papi_events.csv
configure: Compiling genpapifdef with gcc
configure: Generating fpapi.h
configure: Generating f77papi.h
configure: Generating f90papi.h
configure: Rules.pfm4_pe will be included in the generated Makefile
configure: creating ./config.status
config.status: creating Makefile
config.status: creating papi.pc
config.status: creating components/Makefile_comp_tests.target
config.status: creating testlib/Makefile.target
config.status: creating utils/Makefile.target
config.status: creating ctests/Makefile.target
config.status: creating ftests/Makefile.target
config.status: creating validation_tests/Makefile.target
config.status: creating config.h
config.status: config.h is unchanged
[khuck@login2.summit src]$ make -j16
Host architecture   : Linux with perf_event kernel support and libpfm4
gcc -E  -DFORTRANUNDERSCORE papi_fwrappers.c > papi_fwrappers_.c
gcc -E  -DFORTRANDOUBLEUNDERSCORE papi_fwrappers.c > papi_fwrappers__.c
Host CPU component  : perf_event
gcc -E  -DFORTRANCAPS papi_fwrappers.c > upper_PAPI_FWRAPPERS.c
Installation DESTDIR: 
gcc -DPAPI_NO_MEMORY_MANAGEMENT -DSTATIC_PAPI_EVENTS_TABLE  -DUSE_PERFEVENT_RDPMC=1 -DPEINCLUDE=\"libpfm4/include/perfmon/perf_event.h\" -D_REENTRANT -D_GNU_SOURCE -DUSE_COMPILER_TLS -Ilibpfm4/include -fvisibility=hidden -I. -g -Wextra  -Wall -I/sw/summit/cuda/9.2.148/include -I/sw/summit/cuda/9.2.148/include -I/usr/include/sensors -DOSLOCK=\"linux-lock.h\" -DOSCONTEXT=\"linux-context.h\" -O2 -c papi_libpfm4_events.c -o papi_libpfm4_events.o
Installation PREFIX : /ccs/home/khuck/install/papi-5.7.0
gcc -DPAPI_NO_MEMORY_MANAGEMENT -DSTATIC_PAPI_EVENTS_TABLE  -DUSE_PERFEVENT_RDPMC=1 -DPEINCLUDE=\"libpfm4/include/perfmon/perf_event.h\" -D_REENTRANT -D_GNU_SOURCE -DUSE_COMPILER_TLS -Ilibpfm4/include -fvisibility=hidden -I. -g -Wextra  -Wall -I/sw/summit/cuda/9.2.148/include -I/sw/summit/cuda/9.2.148/include -I/usr/include/sensors -DOSLOCK=\"linux-lock.h\" -DOSCONTEXT=\"linux-context.h\" -O2 -c papi.c -o papi.o
Installation EPREFIX: /ccs/home/khuck/install/papi-5.7.0
gcc -DPAPI_NO_MEMORY_MANAGEMENT -DSTATIC_PAPI_EVENTS_TABLE  -DUSE_PERFEVENT_RDPMC=1 -DPEINCLUDE=\"libpfm4/include/perfmon/perf_event.h\" -D_REENTRANT -D_GNU_SOURCE -DUSE_COMPILER_TLS -Ilibpfm4/include -fvisibility=hidden -I. -g -Wextra  -Wall -I/sw/summit/cuda/9.2.148/include -I/sw/summit/cuda/9.2.148/include -I/usr/include/sensors -DOSLOCK=\"linux-lock.h\" -DOSCONTEXT=\"linux-context.h\" -O2 -c papi_internal.c -o papi_internal.o
Installation INCDIR : /ccs/home/khuck/install/papi-5.7.0/include
gcc -DPAPI_NO_MEMORY_MANAGEMENT -DSTATIC_PAPI_EVENTS_TABLE  -DUSE_PERFEVENT_RDPMC=1 -DPEINCLUDE=\"libpfm4/include/perfmon/perf_event.h\" -D_REENTRANT -D_GNU_SOURCE -DUSE_COMPILER_TLS -Ilibpfm4/include -fvisibility=hidden -I. -g -Wextra  -Wall -I/sw/summit/cuda/9.2.148/include -I/sw/summit/cuda/9.2.148/include -I/usr/include/sensors -DOSLOCK=\"linux-lock.h\" -DOSCONTEXT=\"linux-context.h\" -O2 -c papi_hl.c -o papi_hl.o
Installation LIBDIR : /ccs/home/khuck/install/papi-5.7.0/lib
gcc -DPAPI_NO_MEMORY_MANAGEMENT -DSTATIC_PAPI_EVENTS_TABLE  -DUSE_PERFEVENT_RDPMC=1 -DPEINCLUDE=\"libpfm4/include/perfmon/perf_event.h\" -D_REENTRANT -D_GNU_SOURCE -DUSE_COMPILER_TLS -Ilibpfm4/include -fvisibility=hidden -I. -g -Wextra  -Wall -I/sw/summit/cuda/9.2.148/include -I/sw/summit/cuda/9.2.148/include -I/usr/include/sensors -DOSLOCK=\"linux-lock.h\" -DOSCONTEXT=\"linux-context.h\" -O2 -c extras.c -o extras.o
Installation BINDIR : /ccs/home/khuck/install/papi-5.7.0/bin
gcc -DPAPI_NO_MEMORY_MANAGEMENT -DSTATIC_PAPI_EVENTS_TABLE  -DUSE_PERFEVENT_RDPMC=1 -DPEINCLUDE=\"libpfm4/include/perfmon/perf_event.h\" -D_REENTRANT -D_GNU_SOURCE -DUSE_COMPILER_TLS -Ilibpfm4/include -fvisibility=hidden -I. -g -Wextra  -Wall -I/sw/summit/cuda/9.2.148/include -I/sw/summit/cuda/9.2.148/include -I/usr/include/sensors -DOSLOCK=\"linux-lock.h\" -DOSCONTEXT=\"linux-context.h\" -O2 -c sw_multiplex.c -o sw_multiplex.o
Installation MANDIR : /ccs/home/khuck/install/papi-5.7.0/share/man
gcc -DPAPI_NO_MEMORY_MANAGEMENT -DSTATIC_PAPI_EVENTS_TABLE  -DUSE_PERFEVENT_RDPMC=1 -DPEINCLUDE=\"libpfm4/include/perfmon/perf_event.h\" -D_REENTRANT -D_GNU_SOURCE -DUSE_COMPILER_TLS -Ilibpfm4/include -fvisibility=hidden -I. -g -Wextra  -Wall -I/sw/summit/cuda/9.2.148/include -I/sw/summit/cuda/9.2.148/include -I/usr/include/sensors -DOSLOCK=\"linux-lock.h\" -DOSCONTEXT=\"linux-context.h\" -O2 -c papi_fwrappers.c -o papi_fwrappers.o
Installation DOCDIR : /ccs/home/khuck/install/papi-5.7.0/share/doc/papi
gcc -DPAPI_NO_MEMORY_MANAGEMENT -DSTATIC_PAPI_EVENTS_TABLE  -DUSE_PERFEVENT_RDPMC=1 -DPEINCLUDE=\"libpfm4/include/perfmon/perf_event.h\" -D_REENTRANT -D_GNU_SOURCE -DUSE_COMPILER_TLS -Ilibpfm4/include -fvisibility=hidden -I. -g -Wextra  -Wall -I/sw/summit/cuda/9.2.148/include -I/sw/summit/cuda/9.2.148/include -I/usr/include/sensors -DOSLOCK=\"linux-lock.h\" -DOSCONTEXT=\"linux-context.h\" -O2 -c threads.c -o threads.o
Installation DATADIR: /ccs/home/khuck/install/papi-5.7.0/share/papi
gcc -DPAPI_NO_MEMORY_MANAGEMENT -DSTATIC_PAPI_EVENTS_TABLE  -DUSE_PERFEVENT_RDPMC=1 -DPEINCLUDE=\"libpfm4/include/perfmon/perf_event.h\" -D_REENTRANT -D_GNU_SOURCE -DUSE_COMPILER_TLS -Ilibpfm4/include -fvisibility=hidden -I. -g -Wextra  -Wall -I/sw/summit/cuda/9.2.148/include -I/sw/summit/cuda/9.2.148/include -I/usr/include/sensors -DOSLOCK=\"linux-lock.h\" -DOSCONTEXT=\"linux-context.h\" -O2 -c cpus.c -o cpus.o

gcc -DPAPI_NO_MEMORY_MANAGEMENT -DSTATIC_PAPI_EVENTS_TABLE  -DUSE_PERFEVENT_RDPMC=1 -DPEINCLUDE=\"libpfm4/include/perfmon/perf_event.h\" -D_REENTRANT -D_GNU_SOURCE -DUSE_COMPILER_TLS -Ilibpfm4/include -fvisibility=hidden -I. -g -Wextra  -Wall -I/sw/summit/cuda/9.2.148/include -I/sw/summit/cuda/9.2.148/include -I/usr/include/sensors -DOSLOCK=\"linux-lock.h\" -DOSCONTEXT=\"linux-context.h\" -O2 -c linux-memory.c -o linux-memory.o
gcc -DPAPI_NO_MEMORY_MANAGEMENT -DSTATIC_PAPI_EVENTS_TABLE  -DUSE_PERFEVENT_RDPMC=1 -DPEINCLUDE=\"libpfm4/include/perfmon/perf_event.h\" -D_REENTRANT -D_GNU_SOURCE -DUSE_COMPILER_TLS -Ilibpfm4/include -fvisibility=hidden -I. -g -Wextra  -Wall -I/sw/summit/cuda/9.2.148/include -I/sw/summit/cuda/9.2.148/include -I/usr/include/sensors -DOSLOCK=\"linux-lock.h\" -DOSCONTEXT=\"linux-context.h\" -O2 -c linux-timer.c -o linux-timer.o
gcc -DPAPI_NO_MEMORY_MANAGEMENT -DSTATIC_PAPI_EVENTS_TABLE  -DUSE_PERFEVENT_RDPMC=1 -DPEINCLUDE=\"libpfm4/include/perfmon/perf_event.h\" -D_REENTRANT -D_GNU_SOURCE -DUSE_COMPILER_TLS -Ilibpfm4/include -fvisibility=hidden -I. -g -Wextra  -Wall -I/sw/summit/cuda/9.2.148/include -I/sw/summit/cuda/9.2.148/include -I/usr/include/sensors -DOSLOCK=\"linux-lock.h\" -DOSCONTEXT=\"linux-context.h\" -O2 -c linux-common.c -o linux-common.o
gcc -DPAPI_NO_MEMORY_MANAGEMENT -DSTATIC_PAPI_EVENTS_TABLE  -DUSE_PERFEVENT_RDPMC=1 -DPEINCLUDE=\"libpfm4/include/perfmon/perf_event.h\" -D_REENTRANT -D_GNU_SOURCE -DUSE_COMPILER_TLS -Ilibpfm4/include -fvisibility=hidden -I. -g -Wextra  -Wall -I/sw/summit/cuda/9.2.148/include -I/sw/summit/cuda/9.2.148/include -I/usr/include/sensors -DOSLOCK=\"linux-lock.h\" -DOSCONTEXT=\"linux-context.h\" -O2 -c papi_preset.c -o papi_preset.o
gcc -DPAPI_NO_MEMORY_MANAGEMENT -DSTATIC_PAPI_EVENTS_TABLE  -DUSE_PERFEVENT_RDPMC=1 -DPEINCLUDE=\"libpfm4/include/perfmon/perf_event.h\" -D_REENTRANT -D_GNU_SOURCE -DUSE_COMPILER_TLS -Ilibpfm4/include -fvisibility=hidden -I. -g -Wextra  -Wall -I/sw/summit/cuda/9.2.148/include -I/sw/summit/cuda/9.2.148/include -I/usr/include/sensors -DOSLOCK=\"linux-lock.h\" -DOSCONTEXT=\"linux-context.h\" -O2 -c papi_vector.c -o papi_vector.o
gcc -DPAPI_NO_MEMORY_MANAGEMENT -DSTATIC_PAPI_EVENTS_TABLE  -DUSE_PERFEVENT_RDPMC=1 -DPEINCLUDE=\"libpfm4/include/perfmon/perf_event.h\" -D_REENTRANT -D_GNU_SOURCE -DUSE_COMPILER_TLS -Ilibpfm4/include -fvisibility=hidden -I. -g -Wextra  -Wall -I/sw/summit/cuda/9.2.148/include -I/sw/summit/cuda/9.2.148/include -I/usr/include/sensors -DOSLOCK=\"linux-lock.h\" -DOSCONTEXT=\"linux-context.h\" -O2 -c papi_memory.c -o papi_memory.o
gcc -DPAPI_NO_MEMORY_MANAGEMENT -DSTATIC_PAPI_EVENTS_TABLE  -DUSE_PERFEVENT_RDPMC=1 -DPEINCLUDE=\"libpfm4/include/perfmon/perf_event.h\" -D_REENTRANT -D_GNU_SOURCE -DUSE_COMPILER_TLS -Ilibpfm4/include -fvisibility=hidden -I. -g -Wextra  -Wall -I/sw/summit/cuda/9.2.148/include -I/sw/summit/cuda/9.2.148/include -I/usr/include/sensors -DOSLOCK=\"linux-lock.h\" -DOSCONTEXT=\"linux-context.h\" -O2 -c components/nvml/linux-nvml.c -o linux-nvml.o
papi_vector.c: In function '_papi_hwi_innoculate_vector':
papi_vector.c:149:4: warning: cast between incompatible function types from 'void (*)()' to 'int (*)(void *)' [-Wcast-function-type]
    ( int ( * )( hwd_control_state_t * ptr ) ) vec_void_dummy;
    ^
gcc -DPAPI_NO_MEMORY_MANAGEMENT -DSTATIC_PAPI_EVENTS_TABLE  -DUSE_PERFEVENT_RDPMC=1 -DPEINCLUDE=\"libpfm4/include/perfmon/perf_event.h\" -D_REENTRANT -D_GNU_SOURCE -DUSE_COMPILER_TLS -Ilibpfm4/include -fvisibility=hidden -I. -g -Wextra  -Wall -I/sw/summit/cuda/9.2.148/include -I/sw/summit/cuda/9.2.148/include -I/usr/include/sensors -DOSLOCK=\"linux-lock.h\" -DOSCONTEXT=\"linux-context.h\" -O2 -c components/lmsensors/linux-lmsensors.c -o linux-lmsensors.o 
make -C testlib
rm -f libpapi.so.5.7.0.0 libpapi.so libpapi.so.5; 
make[1]: Entering directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/testlib'
make[1]: Nothing to be done for `all'.
make[1]: Leaving directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/testlib'
gcc -DPAPI_NO_MEMORY_MANAGEMENT -DSTATIC_PAPI_EVENTS_TABLE  -DUSE_PERFEVENT_RDPMC=1 -DPEINCLUDE=\"libpfm4/include/perfmon/perf_event.h\" -D_REENTRANT -D_GNU_SOURCE -DUSE_COMPILER_TLS -Ilibpfm4/include -fvisibility=hidden -I. -g -Wextra  -Wall -I/sw/summit/cuda/9.2.148/include -I/sw/summit/cuda/9.2.148/include -I/usr/include/sensors -DOSLOCK=\"linux-lock.h\" -DOSCONTEXT=\"linux-context.h\" -O2 -c papi_fwrappers_.c -o papi_fwrappers_.o 
gcc -fPIC -DPIC -shared -Wl,-soname -Wl,libpapi.so.5 -Xlinker "-rpath" -Xlinker "/ccs/home/khuck/install/papi-5.7.0/lib" -DPAPI_NO_MEMORY_MANAGEMENT -DSTATIC_PAPI_EVENTS_TABLE  -DUSE_PERFEVENT_RDPMC=1 -DPEINCLUDE=\"libpfm4/include/perfmon/perf_event.h\" -D_REENTRANT -D_GNU_SOURCE -DUSE_COMPILER_TLS -Ilibpfm4/include -fvisibility=hidden -I. -g -Wextra  -Wall -I/sw/summit/cuda/9.2.148/include -I/sw/summit/cuda/9.2.148/include -I/usr/include/sensors -DOSLOCK=\"linux-lock.h\" -DOSCONTEXT=\"linux-context.h\" -O2  papi_libpfm4_events.c papi.c papi_internal.c papi_hl.c extras.c sw_multiplex.c papi_fwrappers.c papi_fwrappers_.c papi_fwrappers__.c upper_PAPI_FWRAPPERS.c threads.c cpus.c linux-memory.c linux-timer.c linux-common.c  papi_preset.c papi_vector.c papi_memory.c components/perf_event/perf_event.c components/perf_event/pe_libpfm4_events.c components/perf_event_uncore/perf_event_uncore.c components/nvml/linux-nvml.c components/lmsensors/linux-lmsensors.c   -o libpapi.so.5.7.0.0 -Bdynamic -Llibpfm4/lib -lpfm  -ldl -L -lsensors
gcc -DPAPI_NO_MEMORY_MANAGEMENT -DSTATIC_PAPI_EVENTS_TABLE  -DUSE_PERFEVENT_RDPMC=1 -DPEINCLUDE=\"libpfm4/include/perfmon/perf_event.h\" -D_REENTRANT -D_GNU_SOURCE -DUSE_COMPILER_TLS -Ilibpfm4/include -fvisibility=hidden -I. -g -Wextra  -Wall -I/sw/summit/cuda/9.2.148/include -I/sw/summit/cuda/9.2.148/include -I/usr/include/sensors -DOSLOCK=\"linux-lock.h\" -DOSCONTEXT=\"linux-context.h\" -O2 -c papi_fwrappers__.c -o papi_fwrappers__.o
gcc -DPAPI_NO_MEMORY_MANAGEMENT -DSTATIC_PAPI_EVENTS_TABLE  -DUSE_PERFEVENT_RDPMC=1 -DPEINCLUDE=\"libpfm4/include/perfmon/perf_event.h\" -D_REENTRANT -D_GNU_SOURCE -DUSE_COMPILER_TLS -Ilibpfm4/include -fvisibility=hidden -I. -g -Wextra  -Wall -I/sw/summit/cuda/9.2.148/include -I/sw/summit/cuda/9.2.148/include -I/usr/include/sensors -DOSLOCK=\"linux-lock.h\" -DOSCONTEXT=\"linux-context.h\" -O2 -c upper_PAPI_FWRAPPERS.c -o upper_PAPI_FWRAPPERS.o
components/nvml/linux-nvml.c: In function '_papi_nvml_init_component':
components/nvml/linux-nvml.c:791:37: warning: ':graphics_clock' directive writing 15 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:graphics_clock", sanitized_name);
                                     ^~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:791:13: note: 'sprintf' output between 16 and 143 bytes into a destination of size 128
             sprintf(entry->name, "%s:graphics_clock", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:797:37: warning: ':sm_clock' directive writing 9 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:sm_clock", sanitized_name);
                                     ^~~~~~~~~
components/nvml/linux-nvml.c:797:13: note: 'sprintf' output between 10 and 137 bytes into a destination of size 128
             sprintf(entry->name, "%s:sm_clock", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:803:37: warning: ':memory_clock' directive writing 13 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:memory_clock", sanitized_name);
                                     ^~~~~~~~~~~~~
components/nvml/linux-nvml.c:803:13: note: 'sprintf' output between 14 and 141 bytes into a destination of size 128
             sprintf(entry->name, "%s:memory_clock", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:811:37: warning: ':l1_single_ecc_errors' directive writing 21 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:l1_single_ecc_errors", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:811:13: note: 'sprintf' output between 22 and 149 bytes into a destination of size 128
             sprintf(entry->name, "%s:l1_single_ecc_errors", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:820:37: warning: ':l2_single_ecc_errors' directive writing 21 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:l2_single_ecc_errors", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:820:13: note: 'sprintf' output between 22 and 149 bytes into a destination of size 128
             sprintf(entry->name, "%s:l2_single_ecc_errors", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:829:37: warning: ':memory_single_ecc_errors' directive writing 25 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:memory_single_ecc_errors", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:829:13: note: 'sprintf' output between 26 and 153 bytes into a destination of size 128
             sprintf(entry->name, "%s:memory_single_ecc_errors", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:838:37: warning: ':regfile_single_ecc_errors' directive writing 26 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:regfile_single_ecc_errors", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:838:13: note: 'sprintf' output between 27 and 154 bytes into a destination of size 128
             sprintf(entry->name, "%s:regfile_single_ecc_errors", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:847:37: warning: ':1l_double_ecc_errors' directive writing 21 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:1l_double_ecc_errors", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:847:13: note: 'sprintf' output between 22 and 149 bytes into a destination of size 128
             sprintf(entry->name, "%s:1l_double_ecc_errors", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:856:37: warning: ':l2_double_ecc_errors' directive writing 21 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:l2_double_ecc_errors", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:856:13: note: 'sprintf' output between 22 and 149 bytes into a destination of size 128
             sprintf(entry->name, "%s:l2_double_ecc_errors", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:865:37: warning: ':memory_double_ecc_errors' directive writing 25 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:memory_double_ecc_errors", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:865:13: note: 'sprintf' output between 26 and 153 bytes into a destination of size 128
             sprintf(entry->name, "%s:memory_double_ecc_errors", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:874:37: warning: ':regfile_double_ecc_errors' directive writing 26 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:regfile_double_ecc_errors", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:874:13: note: 'sprintf' output between 27 and 154 bytes into a destination of size 128
             sprintf(entry->name, "%s:regfile_double_ecc_errors", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:885:37: warning: ':fan_speed' directive writing 10 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:fan_speed", sanitized_name);
                                     ^~~~~~~~~~
components/nvml/linux-nvml.c:885:13: note: 'sprintf' output between 11 and 138 bytes into a destination of size 128
             sprintf(entry->name, "%s:fan_speed", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:892:37: warning: ':graphics_max_clock' directive writing 19 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:graphics_max_clock", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:892:13: note: 'sprintf' output between 20 and 147 bytes into a destination of size 128
             sprintf(entry->name, "%s:graphics_max_clock", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:898:37: warning: ':sm_max_clock' directive writing 13 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:sm_max_clock", sanitized_name);
                                     ^~~~~~~~~~~~~
components/nvml/linux-nvml.c:898:13: note: 'sprintf' output between 14 and 141 bytes into a destination of size 128
             sprintf(entry->name, "%s:sm_max_clock", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:904:37: warning: ':memory_max_clock' directive writing 17 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:memory_max_clock", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:904:13: note: 'sprintf' output between 18 and 145 bytes into a destination of size 128
             sprintf(entry->name, "%s:memory_max_clock", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:912:37: warning: ':total_memory' directive writing 13 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:total_memory", sanitized_name);
                                     ^~~~~~~~~~~~~
components/nvml/linux-nvml.c:912:13: note: 'sprintf' output between 14 and 141 bytes into a destination of size 128
             sprintf(entry->name, "%s:total_memory", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:918:37: warning: ':unallocated_memory' directive writing 19 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:unallocated_memory", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:918:13: note: 'sprintf' output between 20 and 147 bytes into a destination of size 128
             sprintf(entry->name, "%s:unallocated_memory", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:924:37: warning: ':allocated_memory' directive writing 17 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:allocated_memory", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:924:13: note: 'sprintf' output between 18 and 145 bytes into a destination of size 128
             sprintf(entry->name, "%s:allocated_memory", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:932:37: warning: ':pstate' directive writing 7 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:pstate", sanitized_name);
                                     ^~~~~~~
components/nvml/linux-nvml.c:932:13: note: 'sprintf' output between 8 and 135 bytes into a destination of size 128
             sprintf(entry->name, "%s:pstate", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:939:37: warning: ':power' directive writing 6 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:power", sanitized_name);
                                     ^~~~~~
components/nvml/linux-nvml.c:939:13: note: 'sprintf' output between 7 and 134 bytes into a destination of size 128
             sprintf(entry->name, "%s:power", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:948:37: warning: ':temperature' directive writing 12 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:temperature", sanitized_name);
                                     ^~~~~~~~~~~~
components/nvml/linux-nvml.c:948:13: note: 'sprintf' output between 13 and 140 bytes into a destination of size 128
             sprintf(entry->name, "%s:temperature", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:955:37: warning: ':total_ecc_errors' directive writing 17 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:total_ecc_errors", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:955:13: note: 'sprintf' output between 18 and 145 bytes into a destination of size 128
             sprintf(entry->name, "%s:total_ecc_errors", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:963:37: warning: ':total_ecc_errors' directive writing 17 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:total_ecc_errors", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:963:13: note: 'sprintf' output between 18 and 145 bytes into a destination of size 128
             sprintf(entry->name, "%s:total_ecc_errors", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:973:37: warning: ':gpu_utilization' directive writing 16 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:gpu_utilization", sanitized_name);
                                     ^~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:973:13: note: 'sprintf' output between 17 and 144 bytes into a destination of size 128
             sprintf(entry->name, "%s:gpu_utilization", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:979:37: warning: ':memory_utilization' directive writing 19 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:memory_utilization", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:979:13: note: 'sprintf' output between 20 and 147 bytes into a destination of size 128
             sprintf(entry->name, "%s:memory_utilization", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:987:37: warning: ':power_management_limit' directive writing 23 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:power_management_limit", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:987:13: note: 'sprintf' output between 24 and 151 bytes into a destination of size 128
             sprintf(entry->name, "%s:power_management_limit", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:995:37: warning: ':power_management_limit_cons...' directive writing 38 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:power_management_limit_constraint_min", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:995:13: note: 'sprintf' output between 39 and 166 bytes into a destination of size 128
             sprintf(entry->name, "%s:power_management_limit_constraint_min", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:1003:37: warning: ':power_management_limit_cons...' directive writing 38 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:power_management_limit_constraint_max", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:1003:13: note: 'sprintf' output between 39 and 166 bytes into a destination of size 128
             sprintf(entry->name, "%s:power_management_limit_constraint_max", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
rm -f libpapi.a
ar  rv libpapi.a pfmlib_common.o pfmlib_perf_event_pmu.o pfmlib_perf_event.o pfmlib_perf_event_raw.o pfmlib_powerpc_perf_event.o pfmlib_powerpc.o pfmlib_power4.o pfmlib_ppc970.o pfmlib_power5.o pfmlib_power6.o pfmlib_power7.o pfmlib_torrent.o pfmlib_power8.o pfmlib_power9.o pfmlib_powerpc_nest.o papi_libpfm4_events.o papi.o papi_internal.o papi_hl.o extras.o sw_multiplex.o papi_fwrappers.o papi_fwrappers_.o papi_fwrappers__.o upper_PAPI_FWRAPPERS.o threads.o cpus.o linux-memory.o linux-timer.o linux-common.o  papi_preset.o papi_vector.o papi_memory.o perf_event.o pe_libpfm4_events.o perf_event_uncore.o linux-nvml.o linux-lmsensors.o
ar: creating libpapi.a
a - pfmlib_common.o
a - pfmlib_perf_event_pmu.o
a - pfmlib_perf_event.o
a - pfmlib_perf_event_raw.o
a - pfmlib_powerpc_perf_event.o
a - pfmlib_powerpc.o
a - pfmlib_power4.o
a - pfmlib_ppc970.o
a - pfmlib_power5.o
a - pfmlib_power6.o
a - pfmlib_power7.o
a - pfmlib_torrent.o
a - pfmlib_power8.o
a - pfmlib_power9.o
a - pfmlib_powerpc_nest.o
a - papi_libpfm4_events.o
a - papi.o
a - papi_internal.o
a - papi_hl.o
a - extras.o
a - sw_multiplex.o
a - papi_fwrappers.o
a - papi_fwrappers_.o
a - papi_fwrappers__.o
a - upper_PAPI_FWRAPPERS.o
a - threads.o
a - cpus.o
a - linux-memory.o
a - linux-timer.o
a - linux-common.o
a - papi_preset.o
a - papi_vector.o
a - papi_memory.o
a - perf_event.o
a - pe_libpfm4_events.o
a - perf_event_uncore.o
a - linux-nvml.o
a - linux-lmsensors.o
papi_vector.c: In function '_papi_hwi_innoculate_vector':
papi_vector.c:149:4: warning: cast between incompatible function types from 'void (*)()' to 'int (*)(void *)' [-Wcast-function-type]
    ( int ( * )( hwd_control_state_t * ptr ) ) vec_void_dummy;
    ^
components/nvml/linux-nvml.c: In function '_papi_nvml_init_component':
components/nvml/linux-nvml.c:791:37: warning: ':graphics_clock' directive writing 15 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:graphics_clock", sanitized_name);
                                     ^~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:791:13: note: 'sprintf' output between 16 and 143 bytes into a destination of size 128
             sprintf(entry->name, "%s:graphics_clock", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:797:37: warning: ':sm_clock' directive writing 9 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:sm_clock", sanitized_name);
                                     ^~~~~~~~~
components/nvml/linux-nvml.c:797:13: note: 'sprintf' output between 10 and 137 bytes into a destination of size 128
             sprintf(entry->name, "%s:sm_clock", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:803:37: warning: ':memory_clock' directive writing 13 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:memory_clock", sanitized_name);
                                     ^~~~~~~~~~~~~
components/nvml/linux-nvml.c:803:13: note: 'sprintf' output between 14 and 141 bytes into a destination of size 128
             sprintf(entry->name, "%s:memory_clock", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:811:37: warning: ':l1_single_ecc_errors' directive writing 21 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:l1_single_ecc_errors", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:811:13: note: 'sprintf' output between 22 and 149 bytes into a destination of size 128
             sprintf(entry->name, "%s:l1_single_ecc_errors", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:820:37: warning: ':l2_single_ecc_errors' directive writing 21 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:l2_single_ecc_errors", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:820:13: note: 'sprintf' output between 22 and 149 bytes into a destination of size 128
             sprintf(entry->name, "%s:l2_single_ecc_errors", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:829:37: warning: ':memory_single_ecc_errors' directive writing 25 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:memory_single_ecc_errors", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:829:13: note: 'sprintf' output between 26 and 153 bytes into a destination of size 128
             sprintf(entry->name, "%s:memory_single_ecc_errors", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:838:37: warning: ':regfile_single_ecc_errors' directive writing 26 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:regfile_single_ecc_errors", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:838:13: note: 'sprintf' output between 27 and 154 bytes into a destination of size 128
             sprintf(entry->name, "%s:regfile_single_ecc_errors", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:847:37: warning: ':1l_double_ecc_errors' directive writing 21 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:1l_double_ecc_errors", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:847:13: note: 'sprintf' output between 22 and 149 bytes into a destination of size 128
             sprintf(entry->name, "%s:1l_double_ecc_errors", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:856:37: warning: ':l2_double_ecc_errors' directive writing 21 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:l2_double_ecc_errors", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:856:13: note: 'sprintf' output between 22 and 149 bytes into a destination of size 128
             sprintf(entry->name, "%s:l2_double_ecc_errors", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:865:37: warning: ':memory_double_ecc_errors' directive writing 25 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:memory_double_ecc_errors", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:865:13: note: 'sprintf' output between 26 and 153 bytes into a destination of size 128
             sprintf(entry->name, "%s:memory_double_ecc_errors", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:874:37: warning: ':regfile_double_ecc_errors' directive writing 26 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:regfile_double_ecc_errors", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:874:13: note: 'sprintf' output between 27 and 154 bytes into a destination of size 128
             sprintf(entry->name, "%s:regfile_double_ecc_errors", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:885:37: warning: ':fan_speed' directive writing 10 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:fan_speed", sanitized_name);
                                     ^~~~~~~~~~
components/nvml/linux-nvml.c:885:13: note: 'sprintf' output between 11 and 138 bytes into a destination of size 128
             sprintf(entry->name, "%s:fan_speed", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:892:37: warning: ':graphics_max_clock' directive writing 19 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:graphics_max_clock", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:892:13: note: 'sprintf' output between 20 and 147 bytes into a destination of size 128
             sprintf(entry->name, "%s:graphics_max_clock", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:898:37: warning: ':sm_max_clock' directive writing 13 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:sm_max_clock", sanitized_name);
                                     ^~~~~~~~~~~~~
components/nvml/linux-nvml.c:898:13: note: 'sprintf' output between 14 and 141 bytes into a destination of size 128
             sprintf(entry->name, "%s:sm_max_clock", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:904:37: warning: ':memory_max_clock' directive writing 17 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:memory_max_clock", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:904:13: note: 'sprintf' output between 18 and 145 bytes into a destination of size 128
             sprintf(entry->name, "%s:memory_max_clock", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:912:37: warning: ':total_memory' directive writing 13 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:total_memory", sanitized_name);
                                     ^~~~~~~~~~~~~
components/nvml/linux-nvml.c:912:13: note: 'sprintf' output between 14 and 141 bytes into a destination of size 128
             sprintf(entry->name, "%s:total_memory", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:918:37: warning: ':unallocated_memory' directive writing 19 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:unallocated_memory", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:918:13: note: 'sprintf' output between 20 and 147 bytes into a destination of size 128
             sprintf(entry->name, "%s:unallocated_memory", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:924:37: warning: ':allocated_memory' directive writing 17 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:allocated_memory", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:924:13: note: 'sprintf' output between 18 and 145 bytes into a destination of size 128
             sprintf(entry->name, "%s:allocated_memory", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:932:37: warning: ':pstate' directive writing 7 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:pstate", sanitized_name);
                                     ^~~~~~~
components/nvml/linux-nvml.c:932:13: note: 'sprintf' output between 8 and 135 bytes into a destination of size 128
             sprintf(entry->name, "%s:pstate", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:939:37: warning: ':power' directive writing 6 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:power", sanitized_name);
                                     ^~~~~~
components/nvml/linux-nvml.c:939:13: note: 'sprintf' output between 7 and 134 bytes into a destination of size 128
             sprintf(entry->name, "%s:power", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:948:37: warning: ':temperature' directive writing 12 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:temperature", sanitized_name);
                                     ^~~~~~~~~~~~
components/nvml/linux-nvml.c:948:13: note: 'sprintf' output between 13 and 140 bytes into a destination of size 128
             sprintf(entry->name, "%s:temperature", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:955:37: warning: ':total_ecc_errors' directive writing 17 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:total_ecc_errors", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:955:13: note: 'sprintf' output between 18 and 145 bytes into a destination of size 128
             sprintf(entry->name, "%s:total_ecc_errors", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:963:37: warning: ':total_ecc_errors' directive writing 17 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:total_ecc_errors", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:963:13: note: 'sprintf' output between 18 and 145 bytes into a destination of size 128
             sprintf(entry->name, "%s:total_ecc_errors", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:973:37: warning: ':gpu_utilization' directive writing 16 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:gpu_utilization", sanitized_name);
                                     ^~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:973:13: note: 'sprintf' output between 17 and 144 bytes into a destination of size 128
             sprintf(entry->name, "%s:gpu_utilization", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:979:37: warning: ':memory_utilization' directive writing 19 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:memory_utilization", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:979:13: note: 'sprintf' output between 20 and 147 bytes into a destination of size 128
             sprintf(entry->name, "%s:memory_utilization", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:987:37: warning: ':power_management_limit' directive writing 23 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:power_management_limit", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:987:13: note: 'sprintf' output between 24 and 151 bytes into a destination of size 128
             sprintf(entry->name, "%s:power_management_limit", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:995:37: warning: ':power_management_limit_cons...' directive writing 38 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:power_management_limit_constraint_min", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:995:13: note: 'sprintf' output between 39 and 166 bytes into a destination of size 128
             sprintf(entry->name, "%s:power_management_limit_constraint_min", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:1003:37: warning: ':power_management_limit_cons...' directive writing 38 bytes into a region of size between 1 and 128 [-Wformat-overflow=]
             sprintf(entry->name, "%s:power_management_limit_constraint_max", sanitized_name);
                                     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
components/nvml/linux-nvml.c:1003:13: note: 'sprintf' output between 39 and 166 bytes into a destination of size 128
             sprintf(entry->name, "%s:power_management_limit_constraint_max", sanitized_name);
             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
+ test '' '!=' ''
ln -sf libpapi.so.5.7.0.0 libpapi.so
ln -sf libpapi.so.5.7.0.0 libpapi.so.5
make -C utils
make -C validation_tests
make -C ftests
+ for comp in perf_event perf_event_uncore nvml
+ make -C components/perf_event/tests
make[1]: Entering directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/utils'
gcc -ldl  -o papi_avail papi_avail.o print_header.o ../libpapi.a
gcc -ldl  -o papi_mem_info papi_mem_info.o ../libpapi.a
gcc -ldl  -o papi_cost papi_cost.o cost_utils.o ../libpapi.a -lm
make[1]: Entering directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/ftests'
gfortran -I../testlib -I. -I.. -g -Wextra  -Wall -ffixed-line-length-132 -O1 strtest.F ../testlib/libtestlib.a ../libpapi.a -ldl -o strtest
make[1]: Entering directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/validation_tests'
gcc -o cycles_validation cycles_validation.o ../testlib/libtestlib.a display_error.o instructions_testcode.o ../libpapi.a -ldl  -lrt
gcc -o flops_validation flops_validation.o ../testlib/libtestlib.a display_error.o branches_testcode.o flops_testcode.o ../libpapi.a -ldl  -lrt
gcc -ldl  -o papi_clockres papi_clockres.o ../libpapi.a ../testlib/clockcore.o -lm
gfortran -I../testlib -I. -I.. -g -Wextra  -Wall -ffixed-line-length-132 -O1 zero.F ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -o zero -ldl
gcc -o papi_br_cn papi_br_cn.o ../testlib/libtestlib.a display_error.o branches_testcode.o ../libpapi.a -ldl  -ldl  -lrt
gcc -ldl  -o papi_native_avail papi_native_avail.o ../libpapi.a print_header.o
gfortran -I../testlib -I. -I.. -g -Wextra  -Wall -ffixed-line-length-132 -O1 zeronamed.F ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -o zeronamed -ldl
gcc -o papi_br_ins papi_br_ins.o ../testlib/libtestlib.a display_error.o branches_testcode.o ../libpapi.a -ldl  -lrt
gcc -ldl  -o papi_command_line papi_command_line.o ../libpapi.a ../testlib/do_loops.o
gcc -ldl  -o papi_event_chooser papi_event_chooser.o print_header.o ../libpapi.a
gfortran -I../testlib -I. -I.. -g -Wextra  -Wall -ffixed-line-length-132 -O1 first.F ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -o first -ldl
make[1]: Entering directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/components/perf_event/tests'
gcc -I. -I/ccs/home/khuck/install/papi-5.7.0/include -I../../.. -I../../../testlib -I../../../validation_tests -o broken_events broken_events.o event_name_lib.o ../../../testlib/libtestlib.a ../../../libpapi.a -ldl
gcc -I. -I/ccs/home/khuck/install/papi-5.7.0/include -I../../.. -I../../../testlib -I../../../validation_tests -o nmi_watchdog nmi_watchdog.o ../../../testlib/libtestlib.a ../../../libpapi.a -ldl
gcc -I. -I/ccs/home/khuck/install/papi-5.7.0/include -I../../.. -I../../../testlib -I../../../validation_tests -o perf_event_offcore_response perf_event_offcore_response.o event_name_lib.o ../../../testlib/libtestlib.a ../../../testlib/do_loops.o ../../../libpapi.a -ldl
gcc -I. -I/ccs/home/khuck/install/papi-5.7.0/include -I../../.. -I../../../testlib -I../../../validation_tests -o perf_event_system_wide perf_event_system_wide.o ../../../testlib/libtestlib.a ../../../testlib/do_loops.o ../../../libpapi.a -ldl
gcc -I. -I/ccs/home/khuck/install/papi-5.7.0/include -I../../.. -I../../../testlib -I../../../validation_tests -o perf_event_user_kernel perf_event_user_kernel.o event_name_lib.o ../../../testlib/libtestlib.a ../../../testlib/do_loops.o ../../../libpapi.a -ldl
gcc -o papi_br_msp papi_br_msp.o ../testlib/libtestlib.a display_error.o branches_testcode.o ../libpapi.a -ldl  -lrt
gcc -ldl  -o papi_decode papi_decode.o ../libpapi.a
gcc -o papi_br_ntk papi_br_ntk.o ../testlib/libtestlib.a display_error.o branches_testcode.o ../libpapi.a -ldl  -lrt
gfortran -I../testlib -I. -I.. -g -Wextra  -Wall -ffixed-line-length-132 -O1 second.F ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -o second -ldl
gfortran -I../testlib -I. -I.. -g -Wextra  -Wall -ffixed-line-length-132 -O1 tenth.F ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -o tenth -ldl
gfortran -I../testlib -I. -I.. -g -Wextra  -Wall -ffixed-line-length-132 -O1 description.F ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl -o description
gfortran -I../testlib -I. -I.. -g -Wextra  -Wall -ffixed-line-length-132 -O1 fdmemtest.F ../testlib/libtestlib.a ../libpapi.a -ldl -o fdmemtest
gfortran -I../testlib -I. -I.. -g -Wextra  -Wall -ffixed-line-length-132 -O1 accum.F ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -o accum -ldl
gcc -ldl  -o papi_xml_event_info papi_xml_event_info.o ../libpapi.a
gcc -ldl  -o papi_version papi_version.o ../libpapi.a
gcc -o papi_br_prc papi_br_prc.o ../testlib/libtestlib.a display_error.o branches_testcode.o ../libpapi.a -ldl  -lrt
gcc -o papi_br_tkn papi_br_tkn.o ../testlib/libtestlib.a display_error.o branches_testcode.o ../libpapi.a -ldl  -lrt
gcc -o papi_br_ucn papi_br_ucn.o ../testlib/libtestlib.a display_error.o branches_testcode.o ../libpapi.a -ldl  -lrt
gcc -o papi_dp_ops papi_dp_ops.o ../testlib/libtestlib.a display_error.o branches_testcode.o flops_testcode.o ../libpapi.a -ldl  -lrt
gcc -o papi_fp_ops papi_fp_ops.o ../testlib/libtestlib.a display_error.o branches_testcode.o flops_testcode.o ../libpapi.a -ldl  -lrt
gfortran -I../testlib -I. -I.. -g -Wextra  -Wall -ffixed-line-length-132 -O1 highlevel.F ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -o highlevel -ldl
gfortran -I../testlib -I. -I.. -g -Wextra  -Wall -ffixed-line-length-132 -O1 cost.F ../testlib/libtestlib.a ../libpapi.a -o cost -ldl
make[1]: Leaving directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/components/perf_event/tests'
+ for comp in perf_event perf_event_uncore nvml
+ make -C components/perf_event_uncore/tests
gfortran -I../testlib -I. -I.. -g -Wextra  -Wall -ffixed-line-length-132 -O1 case1.F ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl -o case1
make[1]: Entering directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/components/perf_event_uncore/tests'
gcc -g -Wextra  -Wall -o perf_event_uncore perf_event_uncore.o perf_event_uncore_lib.o ../../../testlib/libtestlib.a ../../../testlib/do_loops.o ../../../libpapi.a -ldl
gfortran -I../testlib -I. -I.. -g -Wextra  -Wall -ffixed-line-length-132 -O1 case2.F ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl -o case2
gcc -ldl  -o papi_multiplex_cost papi_multiplex_cost.o cost_utils.o ../libpapi.a -lm
gcc -ldl  -o papi_component_avail papi_component_avail.o ../libpapi.a print_header.o
gcc -ldl  -o papi_error_codes papi_error_codes.o ../libpapi.a
gcc -o papi_sp_ops papi_sp_ops.o ../testlib/libtestlib.a display_error.o branches_testcode.o flops_testcode.o ../libpapi.a -ldl  -lrt
gcc -o papi_hw_int papi_hw_int.o ../testlib/libtestlib.a ../libpapi.a -ldl  -lrt
gcc -g -Wextra  -Wall -o perf_event_uncore_attach perf_event_uncore_attach.o perf_event_uncore_lib.o ../../../testlib/libtestlib.a ../../../testlib/do_loops.o ../../../libpapi.a -ldl
gfortran -I../testlib -I. -I.. -g -Wextra  -Wall -ffixed-line-length-132 -O1 clockres.F ../testlib/libtestlib.a ../libpapi.a -ldl -o clockres
gcc -o papi_l1_dca papi_l1_dca.o ../testlib/libtestlib.a cache_testcode.o display_error.o matrix_multiply.o ../libpapi.a -ldl  -lrt
gcc -g -Wextra  -Wall -I. -I/ccs/home/khuck/install/papi-5.7.0/include -I../../.. -I../../../testlib -I../../../validation_tests -o perf_event_uncore_multiple perf_event_uncore_multiple.o perf_event_uncore_lib.o ../../../testlib/libtestlib.a ../../../testlib/do_loops.o ../../../libpapi.a -ldl 
gcc -g -Wextra  -Wall -o perf_event_amd_northbridge perf_event_amd_northbridge.o ../../../testlib/libtestlib.a ../../../testlib/do_loops.o ../../../libpapi.a -ldl
gcc -g -Wextra  -Wall -I. -I/ccs/home/khuck/install/papi-5.7.0/include -I../../.. -I../../../testlib -I../../../validation_tests -o perf_event_uncore_cbox perf_event_uncore_cbox.o perf_event_uncore_lib.o ../../../testlib/libtestlib.a ../../../testlib/do_loops.o ../../../libpapi.a -ldl
gcc -o papi_l1_dcm papi_l1_dcm.o ../testlib/libtestlib.a cache_helper.o cache_testcode.o display_error.o matrix_multiply.o ../libpapi.a -ldl  -lrt
gfortran -I../testlib -I. -I.. -g -Wextra  -Wall -ffixed-line-length-132 -O1 eventname.F ../testlib/libtestlib.a ../libpapi.a -ldl -o eventname
gcc -o papi_l2_dca papi_l2_dca.o ../testlib/libtestlib.a cache_helper.o cache_testcode.o display_error.o matrix_multiply.o ../libpapi.a -ldl  -lrt
gcc -o papi_l2_dcm papi_l2_dcm.o ../testlib/libtestlib.a cache_helper.o cache_testcode.o display_error.o matrix_multiply.o ../libpapi.a -ldl  -lrt
gcc -o papi_l2_dcr papi_l2_dcr.o ../testlib/libtestlib.a cache_helper.o cache_testcode.o display_error.o matrix_multiply.o ../libpapi.a -ldl  -lrt
gcc -o papi_l2_dcw papi_l2_dcw.o ../testlib/libtestlib.a cache_helper.o cache_testcode.o display_error.o matrix_multiply.o ../libpapi.a -ldl  -lrt
make[1]: Leaving directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/utils'
gcc -o papi_ld_ins papi_ld_ins.o ../testlib/libtestlib.a display_error.o matrix_multiply.o ../libpapi.a -ldl  -lrt
gcc -o papi_sr_ins papi_sr_ins.o ../testlib/libtestlib.a display_error.o matrix_multiply.o ../libpapi.a -ldl  -lrt
gfortran -I../testlib -I. -I.. -g -Wextra  -Wall -ffixed-line-length-132 -O1 fmatrixlowpapi.F ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl -o fmatrixlowpapi
gcc -o papi_ref_cyc papi_ref_cyc.o ../testlib/libtestlib.a display_error.o flops_testcode.o ../libpapi.a -ldl  -lrt
gfortran -I../testlib -I. -I.. -g -Wextra  -Wall -ffixed-line-length-132 -O1 fmatrixpapi.F ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl -o fmatrixpapi
gfortran -I../testlib -I. -I.. -g -Wextra  -Wall -ffixed-line-length-132 -O1 fmatrixpapi2.F ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl -o fmatrixpapi2
gfortran -I../testlib -I. -I.. -g -Wextra  -Wall -ffixed-line-length-132 -O1 flops.F ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl -o flops
gfortran -I../testlib -I. -I.. -g -Wextra  -Wall -ffixed-line-length-132 -O1 fmultiplex1.F ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -o fmultiplex1 -ldl
gcc -o papi_tot_cyc papi_tot_cyc.o ../testlib/libtestlib.a display_error.o matrix_multiply.o ../libpapi.a -ldl  -lrt
make[1]: Leaving directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/components/perf_event_uncore/tests'
+ for comp in perf_event perf_event_uncore nvml
+ make -C components/nvml/tests
make[1]: Entering directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/components/nvml/tests'
make[1]: Nothing to be done for `tests'.
make[1]: Leaving directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/components/nvml/tests'
gfortran -I../testlib -I. -I.. -g -Wextra  -Wall -ffixed-line-length-132 -O1 johnmay2.F ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -o johnmay2 -ldl
gfortran -I../testlib -I. -I.. -g -Wextra  -Wall -ffixed-line-length-132 -O1 fmultiplex2.F ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -o fmultiplex2 -ldl
gfortran -I../testlib -I. -I.. -g -Wextra  -Wall -ffixed-line-length-132 -O1 avail.F  ../testlib/libtestlib.a ../libpapi.a -ldl -o avail
gfortran -I../testlib -I. -I.. -g -Wextra  -Wall -ffixed-line-length-132 -O1 openmp.F ../testlib/libtestlib.a ../libpapi.a -o openmp -ldl -fopenmp
gcc -o papi_tot_ins papi_tot_ins.o ../testlib/libtestlib.a display_error.o instructions_testcode.o ../libpapi.a -ldl  -lrt
make[1]: Leaving directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/validation_tests'
make -C ctests
make[1]: Entering directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/ctests'
gcc -pthread -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  pthrtough.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o pthrtough -lpthread
gcc -pthread -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  pthrtough2.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o pthrtough2 -lpthread
gcc -pthread -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  thrspecific.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o thrspecific -lpthread
gcc -pthread -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  profile_pthreads.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o profile_pthreads -lpthread
gcc -pthread -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  overflow_pthreads.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o overflow_pthreads -lpthread
gcc -pthread -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  zero_pthreads.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o zero_pthreads -lpthread
gcc -pthread -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  clockres_pthreads.c ../testlib/libtestlib.a ../testlib/clockcore.o ../libpapi.a -ldl  -o clockres_pthreads -lpthread -lm
gcc -pthread -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  overflow3_pthreads.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o overflow3_pthreads -lpthread
gcc -pthread -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  locks_pthreads.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o locks_pthreads -lpthread -lm
gcc -pthread -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  krentel_pthreads.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o krentel_pthreads -lpthread
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  all_events.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o all_events
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  all_native_events.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o all_native_events
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  branches.c ../testlib/libtestlib.a ../libpapi.a ../validation_tests/flops_testcode.o -ldl  -lm -o branches
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  calibrate.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o calibrate
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  case1.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o case1
make[1]: Leaving directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/ftests'
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  case2.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o case2
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  cmpinfo.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o cmpinfo 
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  code2name.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o code2name
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  derived.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o derived
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  describe.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o describe
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  destroy.c ../testlib/libtestlib.a ../validation_tests/instructions_testcode.o ../libpapi.a -ldl  -o destroy
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  disable_component.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o disable_component
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  dmem_info.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o dmem_info
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  eventname.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o eventname
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  exeinfo.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o exeinfo 
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  failed_events.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o failed_events
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  first.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o first
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  flops.c ../testlib/libtestlib.a ../validation_tests/flops_testcode.o ../validation_tests/display_error.o ../libpapi.a -ldl  -o flops
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  get_event_component.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o get_event_component
derived.c: In function 'main':
derived.c:93:33: warning: ' : 	' directive writing 4 bytes into a region of size between 1 and 116 [-Wformat-overflow=]
   sprintf( add_event_str, "%-12s : \t", event_name );
                                 ^~~~~
derived.c:93:3: note: 'sprintf' output between 17 and 132 bytes into a destination of size 128
   sprintf( add_event_str, "%-12s : \t", event_name );
   ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  inherit.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o inherit
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  high-level.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o high-level
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  high-level2.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o high-level2
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  hl_rates.c ../testlib/libtestlib.a ../validation_tests/flops_testcode.o ../libpapi.a -ldl  -o hl_rates
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  hwinfo.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o hwinfo
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  ipc.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o ipc
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  johnmay2.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o johnmay2
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  low-level.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o low-level
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1   matrix-hl.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o matrix-hl
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  memory.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o memory
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  realtime.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o realtime
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  remove_events.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o remove_events
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  reset.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o reset 
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  second.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o second
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  tenth.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o tenth
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  version.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o version
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  virttime.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o virttime
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  zero.c ../testlib/libtestlib.a ../validation_tests/instructions_testcode.o ../libpapi.a -ldl  -o zero
reset.c: In function 'main':
reset.c:94:42: warning: '%s' directive writing up to 127 bytes into a region of size 113 [-Wformat-overflow=]
  sprintf( add_event_str, "PAPI_add_event[%s]", event_name );
                                          ^~    ~~~~~~~~~~
reset.c:94:2: note: 'sprintf' output between 17 and 144 bytes into a destination of size 128
  sprintf( add_event_str, "PAPI_add_event[%s]", event_name );
  ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
reset.c:230:31: warning: 'sprintf' may write a terminating nul past the end of the destination [-Wformat-overflow=]
   sprintf( add_event_str, "%s:", event_name );
                               ^
reset.c:230:3: note: 'sprintf' output between 2 and 129 bytes into a destination of size 128
   sprintf( add_event_str, "%s:", event_name );
   ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  zero_flip.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o zero_flip
zero_flip.c: In function 'main':
zero_flip.c:53:42: warning: '%s' directive writing up to 127 bytes into a region of size 113 [-Wformat-overflow=]
  sprintf( add_event_str, "PAPI_add_event[%s]", event_name );
                                          ^~    ~~~~~~~~~~
zero_flip.c:53:2: note: 'sprintf' output between 17 and 144 bytes into a destination of size 128
  sprintf( add_event_str, "PAPI_add_event[%s]", event_name );
  ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
zero_flip.c:151:33: warning: ' : 	' directive writing 4 bytes into a region of size between 1 and 116 [-Wformat-overflow=]
   sprintf( add_event_str, "%-12s : \t", event_name );
                                 ^~~~~
zero_flip.c:151:3: note: 'sprintf' output between 17 and 132 bytes into a destination of size 128
   sprintf( add_event_str, "%-12s : \t", event_name );
   ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  zero_named.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o zero_named
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  fork.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o fork 
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  fork2.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o fork2 
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  exec.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o exec 
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  exec2.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o exec2 
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  forkexec.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o forkexec 
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  forkexec2.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o forkexec2 
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  forkexec3.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o forkexec3 
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  forkexec4.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o forkexec4 
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  fork_overflow.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o fork_overflow
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  -DPEXEC exec_overflow.c ../testlib/libtestlib.a ../libpapi.a ../validation_tests/busy_work.o -ldl  -o exec_overflow
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  -DPCHILD child_overflow.c ../testlib/libtestlib.a ../libpapi.a ../validation_tests/busy_work.o -ldl  -o child_overflow
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  -DSYSTEM system_child_overflow.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o system_child_overflow
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  -DSYSTEM2 system_overflow.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o system_overflow
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  burn.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o burn
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  zero_fork.c ../testlib/do_loops.o ../testlib/libtestlib.a ../libpapi.a -ldl  -o zero_fork
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  overflow.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o overflow
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  overflow_force_software.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o overflow_force_software
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  overflow_single_event.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o overflow_single_event
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  overflow_twoevents.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o overflow_twoevents
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  timer_overflow.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o timer_overflow 
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  overflow2.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o overflow2
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  overflow_index.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o overflow_index
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  overflow_one_and_read.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o overflow_one_and_read
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  overflow_allcounters.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o overflow_allcounters
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  profile.c prof_utils.o ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o profile
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  -DSWPROFILE profile.c prof_utils.o ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o profile_force_software
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  sprofile.c prof_utils.o ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o sprofile
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  profile_twoevents.c prof_utils.o ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o profile_twoevents
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  byte_profile.c prof_utils.o ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o byte_profile
mpicc -I../testlib -I../validation_tests -I.. -I.  -g -Wextra  -Wall -O1  first.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o mpifirst
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  max_multiplex.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o max_multiplex 
profile_twoevents.c: In function 'main':
profile_twoevents.c:110:30: warning: '%s' directive writing up to 127 bytes into a region of size 71 [-Wformat-overflow=]
  sprintf( title, "   \t\t    %s\tPAPI_TOT_CYC\naddress\t\t\tcounts\tcounts\n",
                              ^~
     event_name );
     ~~~~~~~~~~                
profile_twoevents.c:110:2: note: 'sprintf' output between 48 and 175 bytes into a destination of size 80
  sprintf( title, "   \t\t    %s\tPAPI_TOT_CYC\naddress\t\t\tcounts\tcounts\n",
  ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
     event_name );
     ~~~~~~~~~~~~
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  multiplex1.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o multiplex1 
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  multiplex2.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o multiplex2 
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  -DMULTIPLEX mendes-alt.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o mendes-alt 
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1 -DMPX  sdsc-mpx.c ../testlib/libtestlib.a ../validation_tests/flops_testcode.o ../libpapi.a -ldl  -o sdsc-mpx
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1 -DMPX  sdsc2.c ../testlib/libtestlib.a ../validation_tests/flops_testcode.o ../libpapi.a -ldl  -lm -o sdsc2-mpx
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1 -DMPX -DSTARTSTOP  sdsc2.c ../testlib/libtestlib.a ../validation_tests/flops_testcode.o ../libpapi.a -lm -ldl  -o sdsc2-mpx-noreset
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1 -DMPX  sdsc4-mpx.c ../testlib/libtestlib.a ../validation_tests/flops_testcode.o ../libpapi.a -ldl  -lm -o sdsc4-mpx
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  reset_multiplex.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o reset_multiplex
gcc -pthread -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  multiplex1_pthreads.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o multiplex1_pthreads -lpthread
gcc -pthread -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  multiplex3_pthreads.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o multiplex3_pthreads -lpthread
gcc -pthread -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  kufrin.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o kufrin -lpthread
gcc -pthread -I../testlib -I../validation_tests -I.. -I. -fopenmp -g -Wextra  -Wall -O1  zero_omp.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o zero_omp 
gcc -pthread -I../testlib -I../validation_tests -I.. -I. -fopenmp -g -Wextra  -Wall -O1  omptough.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o omptough 
gcc -pthread -I../testlib -I../validation_tests -I.. -I.  -g -Wextra  -Wall -O1  zero_smp.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o zero_smp 
reset_multiplex.c: In function 'main':
reset_multiplex.c:61:42: warning: '%s' directive writing up to 127 bytes into a region of size 113 [-Wformat-overflow=]
  sprintf( add_event_str, "PAPI_add_event[%s]", event_name );
                                          ^~    ~~~~~~~~~~
reset_multiplex.c:61:2: note: 'sprintf' output between 17 and 144 bytes into a destination of size 128
  sprintf( add_event_str, "PAPI_add_event[%s]", event_name );
  ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
reset_multiplex.c:197:31: warning: 'sprintf' may write a terminating nul past the end of the destination [-Wformat-overflow=]
   sprintf( add_event_str, "%s:", event_name );
                               ^
reset_multiplex.c:197:3: note: 'sprintf' output between 2 and 129 bytes into a destination of size 128
   sprintf( add_event_str, "%s:", event_name );
   ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
zero_omp.c: In function 'main':
zero_omp.c:163:29: warning: cast between incompatible function types from 'int (*)(void)' to 'long unsigned int (*)(void)' [-Wcast-function-type]
  retval = PAPI_thread_init( ( unsigned long ( * )( void ) )
                             ^
gcc -pthread -I../testlib -I../validation_tests -I.. -I.  -g -Wextra  -Wall -O1  zero_shmem.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o zero_shmem 
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  shlib.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o shlib 
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  earprofile.c ../testlib/libtestlib.a ../testlib/do_loops.o prof_utils.o ../libpapi.a -ldl  -o earprofile
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  data_range.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o data_range
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  p4_lst_ins.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o p4_lst_ins
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  multiattach.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o multiattach
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  multiattach2.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o multiattach2
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  zero_attach.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o zero_attach
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  attach3.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o attach3 
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  attach2.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o attach2 
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  attach_cpu.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o attach_cpu 
zero_attach.c: In function 'main':
zero_attach.c:112:42: warning: '%s' directive writing up to 127 bytes into a region of size 113 [-Wformat-overflow=]
  sprintf( add_event_str, "PAPI_add_event[%s]", event_name );
                                          ^~    ~~~~~~~~~~
zero_attach.c:112:2: note: 'sprintf' output between 17 and 144 bytes into a destination of size 128
  sprintf( add_event_str, "PAPI_add_event[%s]", event_name );
  ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
zero_attach.c:210:33: warning: ' : 	' directive writing 4 bytes into a region of size between 1 and 116 [-Wformat-overflow=]
   sprintf( add_event_str, "%-12s : \t", event_name );
                                 ^~~~~
zero_attach.c:210:3: note: 'sprintf' output between 17 and 132 bytes into a destination of size 128
   sprintf( add_event_str, "%-12s : \t", event_name );
   ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
multiattach2.c: In function 'main':
multiattach2.c:121:42: warning: '%s' directive writing up to 127 bytes into a region of size 113 [-Wformat-overflow=]
  sprintf( add_event_str, "PAPI_add_event[%s]", event_name );
                                          ^~    ~~~~~~~~~~
multiattach2.c:121:2: note: 'sprintf' output between 17 and 144 bytes into a destination of size 128
  sprintf( add_event_str, "PAPI_add_event[%s]", event_name );
  ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
multiattach2.c:234:39: warning: '%-12s' directive writing between 12 and 127 bytes into a region of size 117 -Wformat-overflow=]
   sprintf( add_event_str, "(PID self) %-12s : \t",
                                       ^~~~~
     event_name );
     ~~~~~~~~~~                         
multiattach2.c:234:3: note: 'sprintf' output between 28 and 143 bytes into a destination of size 128
   sprintf( add_event_str, "(PID self) %-12s : \t",
   ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
     event_name );
     ~~~~~~~~~~~~
multiattach2.c:239:38: warning: '%-12s' directive writing between 12 and 127 bytes into a region of size between 110 and 120 [-Wformat-overflow=]
   sprintf( add_event_str, "(PID %jd) %-12s : \t", ( intmax_t ) pid,
                                      ^~~~~
     event_name );
     ~~~~~~~~~~                        
multiattach2.c:239:3: note: 'sprintf' output between 25 and 150 bytes into a destination of size 128
   sprintf( add_event_str, "(PID %jd) %-12s : \t", ( intmax_t ) pid,
   ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
     event_name );
     ~~~~~~~~~~~~
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  attach_validate.c ../testlib/libtestlib.a ../validation_tests/instructions_testcode.o ../libpapi.a -ldl  -o attach_validate
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  attach_cpu_validate.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o attach_cpu_validate
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  attach_cpu_sys_validate.c ../testlib/libtestlib.a ../testlib/do_loops.o ../libpapi.a -ldl  -o attach_cpu_sys_validate
gcc -I../testlib -I../validation_tests -I.. -I. -g -Wextra  -Wall -O1  api.c ../testlib/libtestlib.a ../libpapi.a -ldl  -o api
multiattach.c: In function 'main':
multiattach.c:147:42: warning: '%s' directive writing up to 127 bytes into a region of size 113 [-Wformat-overflow=]
  sprintf( add_event_str, "PAPI_add_event[%s]", event_name );
                                          ^~    ~~~~~~~~~~
multiattach.c:147:2: note: 'sprintf' output between 17 and 144 bytes into a destination of size 128
  sprintf( add_event_str, "PAPI_add_event[%s]", event_name );
  ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
multiattach.c:315:38: warning: '%-12s' directive writing between 12 and 127 bytes into a region of size between 110 and 120 [-Wformat-overflow=]
   sprintf( add_event_str, "(PID %jd) %-12s : \t", ( intmax_t ) pid,
                                      ^~~~~
      event_name );
      ~~~~~~~~~~                       
multiattach.c:315:3: note: 'sprintf' output between 25 and 150 bytes into a destination of size 128
   sprintf( add_event_str, "(PID %jd) %-12s : \t", ( intmax_t ) pid,
   ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
      event_name );
      ~~~~~~~~~~~~
multiattach.c:321:38: warning: '%-12s' directive writing between 12 and 127 bytes into a region of size between 110 and 120 [-Wformat-overflow=]
   sprintf( add_event_str, "(PID %jd) %-12s : \t", ( intmax_t ) pid2,
                                      ^~~~~
     event_name );
     ~~~~~~~~~~                        
multiattach.c:321:3: note: 'sprintf' output between 25 and 150 bytes into a destination of size 128
   sprintf( add_event_str, "(PID %jd) %-12s : \t", ( intmax_t ) pid2,
   ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
     event_name );
     ~~~~~~~~~~~~
make[1]: Leaving directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/ctests'
[khuck@login2.summit src]$ make install
make -C libpfm4 ARCH="ppc64le" DESTDIR= PREFIX=/ccs/home/khuck/install/papi-5.7.0 install_prefix=/ccs/home/khuck/install/papi-5.7.0 LIBDIR=/ccs/home/khuck/install/papi-5.7.0/lib INCDIR=/ccs/home/khuck/install/papi-5.7.0/include MANDIR=/ccs/home/khuck/install/papi-5.7.0/share/man install
make[1]: Entering directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/libpfm4'
installing in /ccs/home/khuck/install/papi-5.7.0
make[2]: Entering directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/libpfm4/lib'
building: libpfm.a libpfm.so.4.10.1
mkdir -p /ccs/home/khuck/install/papi-5.7.0/lib
install -m 644 libpfm.a /ccs/home/khuck/install/papi-5.7.0/lib
install libpfm.so.4.10.1 /ccs/home/khuck/install/papi-5.7.0/lib
cd /ccs/home/khuck/install/papi-5.7.0/lib; ln -sf libpfm.so.4.10.1 libpfm.so.4
cd /ccs/home/khuck/install/papi-5.7.0/lib; ln -sf libpfm.so.4.10.1 libpfm.so
ldconfig
ldconfig: Can't create temporary cache file /etc/ld.so.cache~: Permission denied
make[2]: [install] Error 1 (ignored)
make[2]: Leaving directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/libpfm4/lib'
make[2]: Entering directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/libpfm4/tests'
make[2]: Nothing to be done for `install'.
make[2]: Leaving directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/libpfm4/tests'
make[2]: Entering directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/libpfm4/examples'
make[2]: Nothing to be done for `install'.
make[2]: Leaving directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/libpfm4/examples'
make[2]: Entering directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/libpfm4/perf_examples'
make[2]: Nothing to be done for `install'.
make[2]: Leaving directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/libpfm4/perf_examples'
make[2]: Entering directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/libpfm4/include'
mkdir -p /ccs/home/khuck/install/papi-5.7.0/include/perfmon
install -m 644 perfmon/pfmlib.h perfmon/perf_event.h perfmon/pfmlib_perf_event.h /ccs/home/khuck/install/papi-5.7.0/include/perfmon
make[2]: Leaving directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/libpfm4/include'
make[2]: Entering directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/libpfm4/docs'
mkdir -p /ccs/home/khuck/install/papi-5.7.0/share/man/man3
( cd man3; install -m 644 libpfm.3 pfm_find_event.3 pfm_get_event_attr_info.3 pfm_get_event_info.3 pfm_get_event_encoding.3 pfm_get_event_next.3 pfm_get_pmu_info.3 pfm_get_os_event_encoding.3 pfm_get_version.3 pfm_initialize.3 pfm_terminate.3 pfm_strerror.3  pfm_get_perf_event_encoding.3 libpfm_perf_event_raw.3 /ccs/home/khuck/install/papi-5.7.0/share/man/man3 )
make[2]: Leaving directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/libpfm4/docs'
make[1]: Leaving directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/libpfm4'
install -d /ccs/home/khuck/install/papi-5.7.0/lib
install -d /ccs/home/khuck/install/papi-5.7.0/share/papi
cp -f ./papi_events.csv /ccs/home/khuck/install/papi-5.7.0/share/papi
Headers (INCDIR) being installed in: "/ccs/home/khuck/install/papi-5.7.0/include"
mkdir -p /ccs/home/khuck/install/papi-5.7.0/include
chmod go+rx /ccs/home/khuck/install/papi-5.7.0/include
cp fpapi.h f77papi.h f90papi.h papi.h papiStdEventDefs.h /ccs/home/khuck/install/papi-5.7.0/include
cd /ccs/home/khuck/install/papi-5.7.0/include && chmod go+r fpapi.h f77papi.h f90papi.h papi.h papiStdEventDefs.h
Libraries (LIBDIR) being installed in: "/ccs/home/khuck/install/papi-5.7.0/lib"
mkdir -p /ccs/home/khuck/install/papi-5.7.0/lib
chmod go+rx /ccs/home/khuck/install/papi-5.7.0/lib
+ test -r libpapi.a
+ cp libpapi.a /ccs/home/khuck/install/papi-5.7.0/lib
+ chmod go+r /ccs/home/khuck/install/papi-5.7.0/lib/libpapi.a
+ test -r libpapi.so.5.7.0.0
+ cp -p libpapi.so.5.7.0.0 /ccs/home/khuck/install/papi-5.7.0/lib/libpapi.so.5.7.0.0
+ chmod go+r /ccs/home/khuck/install/papi-5.7.0/lib/libpapi.so.5.7.0.0
+ cd /ccs/home/khuck/install/papi-5.7.0/lib
+ ln -sf libpapi.so.5.7.0.0 libpapi.so.5.7.0
+ ln -sf libpapi.so.5.7.0.0 libpapi.so.5
+ ln -sf libpapi.so.5.7.0.0 libpapi.so
make -C ../man DOCDIR=/ccs/home/khuck/install/papi-5.7.0/share/doc/papi MANDIR=/ccs/home/khuck/install/papi-5.7.0/share/man install
make[1]: Entering directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/man'
Man pages (MANDIR) being installed in: "/ccs/home/khuck/install/papi-5.7.0/share/man"
mkdir -p /ccs/home/khuck/install/papi-5.7.0/share/man/man3
chmod go+rx /ccs/home/khuck/install/papi-5.7.0/share/man/man3
cp man3/PAPI*.3 /ccs/home/khuck/install/papi-5.7.0/share/man/man3
chmod go+r /ccs/home/khuck/install/papi-5.7.0/share/man/man3/PAPI*.3
mkdir -p /ccs/home/khuck/install/papi-5.7.0/share/man/man1
chmod go+rx /ccs/home/khuck/install/papi-5.7.0/share/man/man1
cp man1/*.1 /ccs/home/khuck/install/papi-5.7.0/share/man/man1
chmod go+r /ccs/home/khuck/install/papi-5.7.0/share/man/man1/*.1
make[1]: Leaving directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/man'
make -C utils BINDIR="/ccs/home/khuck/install/papi-5.7.0/bin" CC="gcc" CC_R="gcc -pthread" CFLAGS="-I.. -g -Wextra  -Wall -I/sw/summit/cuda/9.2.148/include -I/sw/summit/cuda/9.2.148/include -I/usr/include/sensors" TOPTFLAGS="-O1" SMPCFLGS="" OMPCFLGS="-fopenmp" NOOPT="" LDFLAGS=" -ldl -L -lsensors " LIBRARY="../libpapi.a" install
make[1]: Entering directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/utils'
Utilities (BINDIR) being installed in: "/ccs/home/khuck/install/papi-5.7.0/bin"
mkdir -p /ccs/home/khuck/install/papi-5.7.0/bin
chmod go+rx /ccs/home/khuck/install/papi-5.7.0/bin
find . -perm -100 -type f -exec cp {} /ccs/home/khuck/install/papi-5.7.0/bin \;
make[1]: Leaving directory `/autofs/nccs-svm1_home1/khuck/chimbuko-adios-performance-test/papi-5.7.0/src/utils'
pkcongfig being installed in: "/ccs/home/khuck/install/papi-5.7.0/lib/pkgconfig"
mkdir -p /ccs/home/khuck/install/papi-5.7.0/lib/pkgconfig
chmod go+rx /ccs/home/khuck/install/papi-5.7.0/lib/pkgconfig
cp papi.pc /ccs/home/khuck/install/papi-5.7.0/lib/pkgconfig/papi-5.7.0.0.pc
cd /ccs/home/khuck/install/papi-5.7.0/lib/pkgconfig; ln -sf papi-5.7.0.0.pc papi-5.7.0.pc;
cd /ccs/home/khuck/install/papi-5.7.0/lib/pkgconfig; ln -sf papi-5.7.0.0.pc papi-5.pc;
cd /ccs/home/khuck/install/papi-5.7.0/lib/pkgconfig; ln -sf papi-5.7.0.0.pc papi.pc;
[khuck@login2.summit src]$ cd 
[khuck@login2.summit ~]$ cd install/papi-5.7.0/
[khuck@login2.summit papi-5.7.0]$ ls
bin  include  lib  share
[khuck@login2.summit papi-5.7.0]$ cd bin
[khuck@login2.summit bin]$ ls
papi_avail         papi_component_avail  papi_error_codes    papi_multiplex_cost  papi_xml_event_info
papi_clockres      papi_cost             papi_event_chooser  papi_native_avail
papi_command_line  papi_decode           papi_mem_info       papi_version
[khuck@login2.summit bin]$ ./papi_native_avail | less -S
[khuck@login2.summit bin]$ logout
Connection to summit.olcf.ornl.gov closed.
khuck@eduroam062-144:~$ cd
khuck@eduroam062-144:~$ cd src/tau2
khuck@eduroam062-144:~/src/tau2$ git pull
Welcome to the NIC/PRL!

Warning: No xauth data; using fake authentication data for X11 forwarding.
remote: Counting objects: 131, done.
remote: Compressing objects: 100% (102/102), done.
remote: Total 102 (delta 67), reused 0 (delta 0)
Receiving objects: 100% (102/102), 3.46 MiB | 2.58 MiB/s, done.
Resolving deltas: 100% (67/67), completed with 25 local objects.
From git.nic.uoregon.edu:/gitroot/tau2
   d71d831aa..62d334f64  master     -> origin/master
Updating d71d831aa..62d334f64
Fast-forward
 Changes                                                      |   1 +
 configure                                                    | 158 +++++++++++++++++++++++++++--------------
 examples/mm_sos/README                                       |  14 ++--
 examples/mm_sos/pycoolr                                      |   2 +-
 include/Makefile.skel                                        |   4 ++
 include/Profile/TauGpu.h                                     |   3 -
 src/Profile/PthreadLayer.cpp                                 |   3 +
 src/Profile/TauCAPI.cpp                                      |  45 +++---------
 src/Profile/TauGpu.cpp                                       |  14 ++--
 src/Profile/UserEvent.cpp                                    |  18 +----
 tools/src/contrib/jogl/arm64_linux/gluegen-rt.jar            | Bin 0 -> 345755 bytes
 tools/src/contrib/jogl/arm64_linux/jogl-all.jar              | Bin 0 -> 3400911 bytes
 tools/src/contrib/jogl/arm64_linux/libgluegen-rt.so.gz       | Bin 0 -> 2338 bytes
 tools/src/contrib/jogl/arm64_linux/libjogl_desktop.so.gz     | Bin 0 -> 94735 bytes
 tools/src/contrib/jogl/arm64_linux/libnativewindow_awt.so.gz | Bin 0 -> 1593 bytes
 tools/src/contrib/jogl/arm64_linux/libnativewindow_x11.so.gz | Bin 0 -> 8472 bytes
 tools/src/paraprof/bin/paraprof.skel                         |  10 ++-
 utils/FixMakefile                                            |   4 ++
 utils/tau_cupti_avail/Makefile                               |   2 +-
 19 files changed, 150 insertions(+), 128 deletions(-)
 create mode 100644 tools/src/contrib/jogl/arm64_linux/gluegen-rt.jar
 create mode 100644 tools/src/contrib/jogl/arm64_linux/jogl-all.jar
 create mode 100755 tools/src/contrib/jogl/arm64_linux/libgluegen-rt.so.gz
 create mode 100644 tools/src/contrib/jogl/arm64_linux/libjogl_desktop.so.gz
 create mode 100644 tools/src/contrib/jogl/arm64_linux/libnativewindow_awt.so.gz
 create mode 100644 tools/src/contrib/jogl/arm64_linux/libnativewindow_x11.so.gz
khuck@eduroam062-144:~/src/tau2$ vi plugins/examples/Tau_plugin_
Tau_plugin_adios2.cpp
Tau_plugin_adios2_trace.cpp
Tau_plugin_example_analyze_node_profile_snapshots.cpp
Tau_plugin_example_analyze_node_profile_snapshots_async.cpp
Tau_plugin_example_analyze_profile_snapshots.cpp
Tau_plugin_example_atomic_trigger.cpp
Tau_plugin_example_disable_instrumentation_runtime.cpp
Tau_plugin_example_emulate_profile_snapshots_analysis_async.cpp
Tau_plugin_example_load_balance.cpp
Tau_plugin_example_load_balance_async.cpp
Tau_plugin_example_memory_usage_async.cpp
Tau_plugin_example_mpit_exchange_pvar_data.cpp
Tau_plugin_example_mpit_mvapich_free_unused_vbufs.cpp
Tau_plugin_example_mpit_recommend_sharp_usage.cpp
Tau_plugin_example_null.cpp
Tau_plugin_example_profile_snapshot_trigger.cpp
Tau_plugin_example_selective_tracing.cpp
Tau_plugin_papi_components.cpp
Tau_plugin_sos.cpp
Tau_plugin_thread_summary.cpp
khuck@eduroam062-144:~/src/tau2$ vi plugins/examples/Tau_plugin_papi_components.cpp 
khuck@eduroam062-144:~/src/tau2$ cd examples/plugin/
khuck@eduroam062-144:~/src/tau2/examples/plugin$ cd ../papi_component_plugin/
khuck@eduroam062-144:~/src/tau2/examples/papi_component_plugin$ ls
Makefile              go.sh*                matmult.o             matmult_initialize.o  tau.conf
README                matmult*              matmult_initialize.c  profile.0.0.0         tau_components.json
components.json       matmult.c             matmult_initialize.h  profile.0.0.1
khuck@eduroam062-144:~/src/tau2/examples/papi_component_plugin$ vi tau_components.json 
khuck@eduroam062-144:~/src/tau2/examples/papi_component_plugin$ cat !$
cat tau_components.json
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
    "comment": "This will include only the utilization metrics.",
    "include": [".*utilization.*"]
  }
}khuck@eduroam062-144:~/src/tau2/examples/papi_component_plugin$ cd ../../src/
khuck@eduroam062-144:~/src/tau2/src$ ls
Profile/    TraceInput/ wrappers/
khuck@eduroam062-144:~/src/tau2/src$ cd wrappers/
khuck@eduroam062-144:~/src/tau2/src/wrappers$ ls
Makefile       cuda/          gpi/           mpcthread/     pthread/       taupreload/
Makefile.skel  dmapp/         memory/        opencl/        shmem/         upc/
armci/         gomp/          mpc_mpi/       posixio/       sys/
khuck@eduroam062-144:~/src/tau2/src/wrappers$ cd opencl
khuck@eduroam062-144:~/src/tau2/src/wrappers/opencl$ ls
Makefile     cl_wrap.cpp
khuck@eduroam062-144:~/src/tau2/src/wrappers/opencl$ vi cl_wrap.cpp 
khuck@eduroam062-144:~/src/tau2/src/wrappers/opencl$ git remote -v
origin	git.nic.uoregon.edu:/gitroot/tau2 (fetch)
origin	git.nic.uoregon.edu:/gitroot/tau2 (push)
khuck@eduroam062-144:~/src/tau2/src/wrappers/opencl$ cd ../../..
khuck@eduroam062-144:~/src/tau2$ cd src/Profile/
khuck@eduroam062-144:~/src/tau2/src/Profile$ grep demangle *
Comp_gnu.cpp:#    include <demangle.h>
Comp_gnu.cpp:#define TAU_INTERNAL_DEMANGLE_NAME(name, dem_name)  dem_name = cplus_demangle(name, DMGL_PARAMS | DMGL_ANSI | DMGL_VERBOSE | DMGL_TYPES); \
Binary file Comp_gnu.o matches
CudaSass.cpp:    printf("~~~ funcMap ~~~\n  id %u, ctx %u, moduleId %u\n  functionIndex %u, name %s, demangled %s\n~~~~~~\n",
CudaSass.cpp:	   fTemp.demangled);
CuptiActivity.cpp:		const char *kname = demangleName(kernel->name);
CuptiActivity.cpp:      name = demangleName(name);
CuptiActivity.cpp:	    // char str_demangled[100];
CuptiActivity.cpp:	    // strcpy (str_demangled, demangleName(fResult->name));
CuptiActivity.cpp:// 		     fResult->name, demangleName(fResult->name));
CuptiActivity.cpp:// 		      fResult->name, demangleName(fResult->name));
CuptiActivity.cpp:	  // char str_demangled[100];
CuptiActivity.cpp:	  // strcpy (str_demangled, demangleName(fResult->name));
CuptiActivity.cpp:	  // 				kname, str_demangled);
CuptiActivity.cpp:        Tau_cupti_register_gpu_atomic_event(demangleName(kernel->name), kernel->deviceId,
CuptiActivity.cpp:        Tau_cupti_register_gpu_atomic_event(demangleName(kernel->name), kernel->deviceId,
CuptiActivity.cpp:// 	    fResult->name, demangleName(fResult->name));
CuptiActivity.cpp:  file_and_line << demangleName(kernel->name);
CuptiActivity.cpp:const char *demangleName(const char* name)
CuptiActivity.cpp:	dem_name = cplus_demangle(name, DMGL_PARAMS | DMGL_ANSI | DMGL_VERBOSE |
CuptiActivity.cpp:    fprintf(fp_func[task_id], "timestamp;contextId;functionIndex;id;kind;moduleId;name;demangled\n");
CuptiActivity.cpp://       fprintf(fp_func[i], "timestamp;contextId;functionIndex;id;kind;moduleId;name;demangled\n");
RtsLayer.cpp:  return abi::__cxa_demangle(mangled.c_str(), ptr, &len, &stat);
Binary file RtsLayer.o matches
TauBfd.cpp:#include <demangle.h>
TauBfd.cpp:  char const * demangled = NULL;
TauBfd.cpp:      demangled = bfd_demangle(bfdImage, tmp, DEMANGLE_FLAGS);
TauBfd.cpp:      demangled = bfd_demangle(bfdImage, funcname, DEMANGLE_FLAGS);
TauBfd.cpp:  if (demangled) return demangled;
TauBfd.cpp:    // Names will be resolved and demangled later
TauBfd.cpp:        const char * demangled_name_str = Tau_bfd_internal_tryDemangle(bfdImage, linkage_name_str);
TauBfd.cpp:        if(demangled_name_str != NULL) {
TauBfd.cpp:            sym_map[std::string(demangled_name_str)] = line_number_u;
Binary file TauBfd.o matches
TauCallSite.cpp:    char *demangled_funcname = abi::__cxa_demangle(resolvedInfo.funcname, 0, 0, &status);
TauCallSite.cpp:    char *demangled_funcname = (char *) resolvedInfo.funcname;
TauCallSite.cpp:          demangled_funcname, resolvedInfo.filename, resolvedInfo.lineno);
Binary file TauCallSite.o matches
TauGpuAdapterCUDA.cpp:#    include <demangle.h>
TauGpuAdapterCUDA.cpp:	dem_name = cplus_demangle(name, DMGL_PARAMS | DMGL_ANSI | DMGL_VERBOSE |
TauGpuAdapterCUDA.cpp:  //revert to original string if demangle fails.
TauGpuAdapterCupti.cpp://                                               const char *demangled) {
TauGpuAdapterCupti.cpp:// 			      moduleId, kname, demangled);
TauHooks.cpp:char * tau_demangle_name(char **funcname) ;
TauHooks.cpp:    char *dem = tau_demangle_name(&mirror);
TauHooks.cpp:char * tau_demangle_name(char **funcname) {
TauHooks.cpp:  char *name = abi::__cxa_demangle(*funcname, out_buf, &len, &stat);
TauHooks.cpp:      trace_register_func(tau_demangle_name(func), id);
TauHooks.cpp:      sprintf(funcname, "%s [{%s}{%d}]", tau_demangle_name(func), *file, *lineno);
Binary file TauHooks.o matches
TauKokkos.cpp:#    include <demangle.h>
TauKokkos.cpp:#define TAU_INTERNAL_DEMANGLE_NAME(name, dem_name)  dem_name = cplus_demangle(name, DMGL_PARAMS | DMGL_ANSI | DMGL_VERBOSE | DMGL_TYPES); \
TauKokkos.cpp:extern "C" char *tau_demangle_name(char **mangled_name); 
Binary file TauKokkos.o matches
TauRocTracer.cpp:#    include <demangle.h>
TauRocTracer.cpp:#define TAU_INTERNAL_DEMANGLE_NAME(name, dem_name)  dem_name = cplus_demangle(name, DMGL_PARAMS | DMGL_ANSI | DMGL_VERBOSE | DMGL_TYPES); \
TauRocTracer.cpp:    const char *demangled_name;
TauRocTracer.cpp:    TAU_INTERNAL_DEMANGLE_NAME(kernel_name, demangled_name);
TauRocTracer.cpp:    name = strdup((event_name + string(" ") + demangled_name).c_str());
TauRocTracer.cpp:  const char *demangled_name;
TauRocTracer.cpp:  TAU_INTERNAL_DEMANGLE_NAME(name, demangled_name);
TauRocTracer.cpp:    joined_name = (char *) string(string(roctracer_op_string(record->domain, record->op, record->kind)) +" "+ demangled_name).c_str(); 
TauRocTracer.cpp:  TAU_VERBOSE("Started event %s on task %d timestamp = %lu \n", demangled_name, task_id, record->begin_ns);
TauRocTracer.cpp:  TAU_VERBOSE("Stopped event %s on task %d timestamp = %lu \n", demangled_name, task_id, record->end_ns);
Binary file libTAUsh-pthread.dylib matches
Binary file libtau-pthread.a matches
khuck@eduroam062-144:~/src/tau2/src/Profile$ ssh delphi
Welcome to Delphi!

Warning: No xauth data; using fake authentication data for X11 forwarding.
Last login: Mon Sep 16 22:15:09 2019 from ktau.nic.uoregon.edu

m[khuck@delphi ~]$ module load cuda/9.2 
[khuck@delphi ~]$ cd src/tau2
[khuck@delphi tau2]$ cat .all_configs 
 -mpi
 -mpi -papi=/home/users/khuck/install/papi
 -pdt=/home/users/khuck/build/pdtoolkit-cvs -iowrapper -bfd=download -mpi -fortran=gfortran
 -pdt=/home/users/khuck/build/pdtoolkit-cvs -iowrapper -fortran=gfortran
 -pdt=/home/users/khuck/build/pdtoolkit-cvs -iowrapper -fortran=gfortran -prefix=/home/users/khuck/build/tau2-master
 -pdt=/home/users/khuck/build/pdtoolkit-cvs -iowrapper
 -pdt=/home/users/khuck/build/pdtoolkit-cvs -iowrapper -fortran=gfortran -prefix=/home/users/khuck/build/tau2-master
 -pdt=/home/users/khuck/build/pdtoolkit-cvs -iowrapper -fortran=gfortran -prefix=/home/users/khuck/build/tau2-master -mpi
 -pdt=/home/users/khuck/build/pdtoolkit-cvs -iowrapper -fortran=gfortran -prefix=/home/users/khuck/build/tau2-master
 -h
 -pdt=/home/users/khuck/build/pdtoolkit-cvs -iowrapper -fortran=gfortran -prefix=/home/users/khuck/build/tau2-master -useropt
 -pdt=/home/users/khuck/build/pdtoolkit-cvs -iowrapper -fortran=gfortran -prefix=/home/users/khuck/build/tau2-master -useropt=-g
 -pdt=/home/users/khuck/build/pdtoolkit-cvs -iowrapper -fortran=gfortran -prefix=/home/users/khuck/build/tau2-master -useropt=-g -nocomm
 -openmp
 -prefix=/home/users/khuck/build/tau2-master -pdt=/home/users/khuck/build/pdtoolkit-cvs -openmp
 -prefix=/home/users/khuck/build/tau2-master -pdt=/home/users/khuck/build/pdtoolkit-cvs -pthread
 -pdt=/home/users/khuck/build/pdtoolkit-cvs -iowrapper -fortran=gfortran -prefix=/home/users/khuck/build/tau2-master -useropt=-g
 -prefix=/home/users/khuck/build/tau2-master -pdt=/home/users/khuck/build/pdtoolkit-cvs -mpi
 -prefix=/home/users/khuck/build/tau2-master -pdt=/home/users/khuck/build/pdtoolkit-cvs -mpi -iowrapper
 -prefix=/home/users/khuck/build/tau2-master -pdt=/home/users/khuck/build/pdtoolkit-cvs -mpi -cc=icc -c++=icpc -fortran=intel
 -prefix=/home/users/khuck/build/tau2-master -pdt=/home/users/khuck/build/pdtoolkit-cvs -mpi -cc=icc -c++=icpc -fortran=intel -pdt_c++=g++
 -prefix=/home/users/khuck/build/tau2-master -pdt=/home/users/khuck/build/pdtoolkit-cvs -mpi -iowrapper
 -cc=icc -c++=icpc
 -cc=opencc -c++=openCC -fortran=openf90
 -cc=orcc -c++=orCC -fortran=open64

 -prefix=/home/users/khuck/install/tau2-master
 -prefix=/home/users/khuck/install/tau2-master -scorep=/home/users/smillst/scorep_dev
 -prefix=/home/users/khuck/install/tau2-master -scorep=/home/users/smillst/scorep_dev -bfd=download
 -prefix=/home/users/khuck/install/tau2-master -scorep=/home/users/smillst/scorep_dev
 -prefix=/home/users/khuck/install/tau2-master -scorep=/home/users/smillst/scorep_dev -bfd=download
 -prefix=/home/users/khuck/install/tau2-master -scorep=/home/users/smillst/scorep_dev -tag=bfddefault
 -prefix=/home/users/khuck/install/tau2-master
 -prefix=/home/users/khuck/install/tau2-master -scorep=/home/users/khuck/install/scorep_dev
 -pthread
 -pthread -prefix=/home/users/khuck/build/tau2-master

 -iowrapper -pthread -prefix=/home/users/khuck/build/tau2-master
 -mpi -cc=icc -c++=icpc -fortran=intel
 -pdt=/usr/local/packages/pdtoolkit-3.18 -papi=/home/users/khuck/install/papi-5.0.0 -mpi -cc=icc -c++=icpc -fortran=intel
 -pdt=/usr/local/packages/pdtoolkit-3.18 -papi=/home/users/khuck/install/papi-5.0.0 -mpi -cc=icc -c++=icpc -fortran=intel -iowrapper
 -mpi -cc=pgcc -c++=pgCC -fortran=pgi -pdt=/home/users/khuck/install/pdtoolkit-3.18 -pdt_c++=g++
 -mpi -cc=pgcc -c++=pgCC -fortran=pgi -pdt=/home/users/khuck/install/pdtoolkit-3.18 -pdt_c++=g++ -iowrapper -useropt=-g
 -mpi -cc=pgcc -c++=pgCC -fortran=pgi -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -iowrapper -useropt=-g
 -prefix=/home/users/khuck/build/tau2-master -mpi -cc=pgcc -c++=pgCC -fortran=pgi -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -iowrapper -useropt=-g
 -prefix=/home/users/khuck/build/tau2-master -cc=pgcc -c++=pgCC -fortran=pgi -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -iowrapper -useropt=-g
 -prefix=/home/users/khuck/build/tau2-master -cc=pgcc -c++=pgCC -fortran=pgi -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -iowrapper -useropt=-g -mpi
 -prefix=/home/users/khuck/build/tau2-master -mpi -pdt=/home/users/khuck/build/pdtoolkit-cvs
 -prefix=/home/users/khuck/build/tau2-master -mpi -pdt=/home/users/khuck/build/pdtoolkit-cvs -PROFILECOMMUNICATORS
 -prefix=/home/users/khuck/build/tau2-master -mpi -pdt=/home/users/khuck/build/pdtoolkit-cvs -PROFILECOMMUNICATORS -useropt=-g -DEBUGPROF
 -prefix=/home/users/khuck/build/tau2-master -mpi -pdt=/home/users/khuck/build/pdtoolkit-cvs -PROFILECOMMUNICATORS -useropt=-g
 -prefix=/home/users/khuck/build/tau2-master -mpi -pdt=/home/users/khuck/build/pdtoolkit-cvs -PROFILECOMMUNICATORS -useropt=-g\ -DTAU_DISABLE_PROFILEPARAM_IN_MPI

 -prefix=/home/users/khuck/build/tau2-master -mpi -pdt=/home/users/khuck/build/pdtoolkit-cvs -PROFILECOMMUNICATORS -useropt=-g
 -prefix=/home/users/khuck/build/tau2-master -mpi -pdt=/home/users/khuck/build/pdtoolkit-cvs -PROFILECOMMUNICATORS -useropt=-g\ -DTAU_DISABLE_PROFILEPARAM_IN_MPI
 -prefix=/home/users/khuck/build/tau2-master -mpi -pdt=/home/users/khuck/build/pdtoolkit-cvs -PROFILECOMMUNICATORS
 -prefix=/home/users/khuck/build/tau2-master -mpi -pdt=/home/users/khuck/build/pdtoolkit-cvs -PROFILECOMMUNICATORS -useropt=-g
 -prefix=/home/users/khuck/build/tau2-master -pdt=/home/users/khuck/build/pdtoolkit-cvs -openmp
 -prefix=/home/users/khuck/build/tau2-master -pdt=/home/users/khuck/build/pdtoolkit-cvs -openmp -bfd=download
 -prefix=/home/users/khuck/build/tau2-master -pdt=/home/users/khuck/build/pdtoolkit-cvs -openmp -bfd=download -useropt=-g\ -O2
 -bfd=download -useropt=-g -fortran=pgi
 -bfd=download -useropt=-g -cc=pgcc -cxx=pgCC -fortran=pgi
 -bfd=download -useropt=-g -cc=pgcc -CC=pgCC -fortran=pgi
 -bfd=download -useropt=-g -cc=pgcc -c++=pgCC -fortran=pgi
 -useropt=-g -cc=pgcc -c++=pgCC -fortran=pgi
 -pdt=/home/users/khuck/build/pdtoolkit-cvs -useropt=-g -cc=pgcc -c++=pgCC -fortran=pgi
 -pdt=/home/users/khuck/build/pdtoolkit-cvs -pdt_c++=g++ -useropt=-g -cc=pgcc -c++=pgCC -fortran=pgi
 -pdt=/home/users/khuck/build/pdtoolkit-cvs -pdt_c++=g++ -useropt=-O3\ -g -cc=pgcc -c++=pgCC -fortran=pgi
 -pdt=/home/users/khuck/build/pdtoolkit-cvs -pdt_c++=g++ -useropt=-O3\ -g -cc=pgcc -c++=pgCC -fortran=pgi -openmp
 -pdt=/home/users/khuck/build/pdtoolkit-cvs -pdt_c++=g++ -useropt=-O3\ -g -cc=pgcc -c++=pgCC -fortran=pgi -pthread
 -pdt=/home/users/khuck/build/pdtoolkit-cvs -pdt_c++=g++ -useropt=-O3\ -g -cc=pgcc -c++=pgCC -fortran=pgi -openmp
 -pdt=/home/users/khuck/build/pdtoolkit-cvs -pdt_c++=g++ -useropt=-O2\ -g -fortran=gnu -openmp
 -pdt=/home/users/khuck/build/pdtoolkit-cvs -pdt_c++=g++ -useropt=-O3\ -g -cc=pgcc -c++=pgCC -fortran=pgi -openmp
 -pdt=/home/users/khuck/build/pdtoolkit-cvs -pdt_c++=g++ -useropt=-O2\ -g -cc=pgcc -c++=pgCC -fortran=pgi -openmp
 clean
 -pdt=/home/users/khuck/build/pdtoolkit-cvs -pdt_c++=g++ -useropt=\"-O2\ -g\" -cc=pgcc -c++=pgCC -fortran=pgi -openmp
 -openmp
 -openmp -prefix=/home/users/khuck/build/tau2-master
 -openmp -prefix=/home/users/khuck/build/tau2-master -pdt=/home/users/khuck/build/pdtoolkit-cvs
 -openmp -prefix=/home/users/khuck/build/tau2-master -pdt=/home/users/khuck/build/pdtoolkit-cvs -useropt=-g\ -O2
 -openmp -opari -prefix=/home/users/khuck/build/tau2-master -pdt=/home/users/khuck/build/pdtoolkit-cvs -useropt=-g\ -O2
 -upc=upcc -cc=gcc -c++=g++
 --prefix /home/users/khuck/install/tau2-master-intel-upc -upc=upcc -cc=icc -c++=icpc -fortran=intel
 -prefix /home/users/khuck/install/tau2-master-intel-upc -upc=upcc -cc=icc -c++=icpc -fortran=intel
 -prefix=/home/users/khuck/install/tau2-master-intel-upc -upc=upcc -cc=icc -c++=icpc -fortran=intel
 -prefix=/home/users/khuck/install/tau2-master-gcc-upc -upc=upcc
 -prefix=/home/users/khuck/install/tau2-master-gcc-upc -upc=upcc -gasnet=/home/users/khuck/install/berkeley_upc-2.16.0/opt_inst
 -prefix=/home/users/khuck/install/tau2-master-gcc-upc -upc=upcc -gasnet=/home/users/khuck/install/berkeley_upc-2.16.0/opt_inst -pdt=/home/users/khuck/install/pdtoolkit-cvs
 -prefix=/home/users/khuck/install/tau2-master-gcc-upc -upc=upcc -pdt=/home/users/khuck/install/pdtoolkit-cvs
 -prefix=/home/users/khuck/install/tau2-master-gcc-upc -upc=upcc -pdt=/home/users/khuck/install/pdtoolkit-cvs -gasnet=/home/users/khuck/install/berkeley_upc-2.16.0/opt_inst
 -prefix=/home/users/khuck/install/tau2-master-gcc-upc -upc=upcc -pdt=/home/users/khuck/install/pdtoolkit-cvs -gasnet=/home/users/khuck/install/berkeley_upc-2.16.0/opt_inst -mpi
 -prefix=/home/users/khuck/install/tau2-master-gcc-upc -upc=upcc -pdt=/home/users/khuck/install/pdtoolkit-cvs -gasnet=/home/users/khuck/install/berkeley_upc-2.16.0/opt_inst -mpi -mpi -upcnetwork=mpi
 -prefix=/home/users/khuck/install/tau2-master-gcc-upc -upc=upcc -pdt=/home/users/khuck/install/pdtoolkit-cvs -mpi -upcnetwork=mpi
 -prefix=/home/users/khuck/install/tau2-master-gcc-upc -upc=upcc -pdt=/home/users/khuck/install/pdtoolkit-cvs -gasnet=/home/users/khuck/install/berkeley_upc-2.16.0 -mpi -upcnetwork=mpi
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -openmp
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -openmp -useropt=-g\ -O2
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -openmp -useropt=-g\ -O3
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -openmp -useropt=-g\ -O3 -prefix=/home/users/khuck/build/tau2-master
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -openmp -useropt=-g\ -O2 -prefix=/home/users/khuck/build/tau2-master
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -openmp -useropt=-g\ -O2 -prefix=/home/users/khuck/build/tau2-master -bfd=download
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -openmp -useropt=-O3 -prefix=/home/users/khuck/build/tau2-master -bfd=download
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -openmp -useropt=-O3\ -g -prefix=/home/users/khuck/build/tau2-master -bfd=download
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -openmp -useropt=-O3 -prefix=/home/users/khuck/build/tau2-master -bfd=download
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -openmp -useropt=-O3 -prefix=/home/users/khuck/build/tau2-master -bfd=download -mpi
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -openmp -useropt=-O3 -prefix=/home/users/khuck/build/tau2-master -bfd=download -mpi -opari
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -openmp -useropt=-O3 -prefix=/home/users/khuck/build/tau2-master -bfd=download -mpi -opari -iowrapper -papi=/home/users/khuck/install/papi-5.0.0
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -openmp -useropt=-g -prefix=/home/users/khuck/build/tau2-master -bfd=download -mpi -opari -iowrapper -papi=/home/users/khuck/install/papi-5.0.0
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -openmp -useropt=-g\ -O0 -prefix=/home/users/khuck/build/tau2-master -bfd=download -mpi -opari -iowrapper -papi=/home/users/khuck/install/papi-5.0.0
 -openmp -bfd=download -unwind=libunwind
 -openmp -bfd=download -unwinder=libunwind -unwind_inc=/home/users/khuck/install/libunwind-1.1-gnu/include -unwind_lib=/home/users/khuck/install/libunwind-1.1-gnu/lib
 -openmp -bfd=download -unwinder=libunwind -unwind_inc=/home/users/khuck/install/libunwind-1.1-gnu/include -unwind_lib=/home/users/khuck/install/libunwind-1.1-gnu/lib -pdt=/home/users/khuck/install/pdtoolkit-cvs
 -openmp -bfd=download -unwinder=libunwind -unwind_inc=/home/users/khuck/install/libunwind-1.1-gnu/include -unwind_lib=/home/users/khuck/install/libunwind-1.1-gnu/lib -mpi
 -openmp -bfd=download -unwinder=libunwind -unwind_inc=/home/users/khuck/install/libunwind-1.1-gnu/include -unwind_lib=/home/users/khuck/install/libunwind-1.1-gnu/lib

 -cc=pgcc -c++=pgCC -fortran=pgi -pdt=/usr/local/packages/pdtoolkit-3.17-tank -pdtcompdir=pgi -papi=/usr/local/packages/papi-4.1.3/ -iowrapper -pthread -useropt=-g\ -O0
 -cc=pgcc -c++=pgCC -fortran=pgi -pdt=/usr/local/packages/pdtoolkit-3.17-tank -pdtcompdir=pgi -papi=/usr/local/packages/papi-4.1.3/ -iowrapper -pthread
 -cc=pgcc -c++=pgCC -fortran=pgi -pdt=/usr/local/packages/pdtoolkit-3.17-tank -pdtcompdir=pgi -papi=/usr/local/packages/papi-4.1.3/ -iowrapper -pthread -useropt=-g\ -O0

 -evpath=/home/users/khuck/install/EVPath

 -openmp -pdt=/home/users/khuck/install/pdtoolkit-cvs
 -openmp -bfd=download -pdt=/usr/local/packages/pdtoolkit-3.18.1 -useropt=-g\ -O2
 -pthread -fortran=gnu -prefix=/home/users/khuck/install/tau-gnu-hpx
 -openmp -pdt=/home/users/khuck/install/pdtoolkit-cvs
 -useropt=-O2\ -g -openmp -pdt=/usr/local/packages/pdtoolkit-3.18.
 -useropt=-O2\ -g -openmp -pdt=/usr/local/packages/pdtoolkit-3.18.1
 -openmp -pdt=/usr/local/packages/pdtoolkit-3.18.1 -useropt=-DDEBUG_ASSERT\ -O2\ -g
 -openmp -pdt=/usr/local/packages/pdtoolkit-3.18.1 -useropt=-DDEBUG_ASSERT\ -O2\ -g\ -DDEBUG_LOCK_PROBLEMS
 -openmp -pdt=/usr/local/packages/pdtoolkit-3.18.1 -useropt=-DDEBUG_ASSERT#-O1#-g#-DDEBUG_LOCK_PROBLEMS
 -openmp -pdt=/usr/local/packages/pdtoolkit-3.18.1 -useropt=-DDEBUG_ASSERT#-O2#-g#-DDEBUG_LOCK_PROBLEMS
 -openmp -pdt=/usr/local/packages/pdtoolkit-3.18.1 -useropt=-DDEBUG_ASSERT#-O0#-g#-DDEBUG_LOCK_PROBLEMS
 -openmp -pdt=/usr/local/packages/pdtoolkit-3.18.1 -useropt=-O2#-g
 -openmp -pdt=/usr/local/packages/pdtoolkit-3.18.1 -useropt=-O2#-g -bfd=download -libunwind=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2
 -h
 --help
 -openmp -pdt=/usr/local/packages/pdtoolkit-3.18.1 -useropt=-O2#-g -bfd=download -unwind_inc=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2/include -unwind_lib=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2/lib -unwinder=libunwind
 -openmp -pdt=/usr/local/packages/pdtoolkit-3.18.1 -useropt=-O0#-g -bfd=download -unwind_inc=/home/users/khuck/
 -openmp -pdt=/usr/local/packages/pdtoolkit-3.18.1 -useropt=-O0#-g -bfd=download -unwind_inc=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2/include -unwind_lib=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2/lib -unwinder=libunwind
 -prefix=/home/users/khuck/build/tau2-master -pdt=/home/users/khuck/build/pdtoolkit-cvs -mpi -iowrapper
 -openmp -pdt=/usr/local/packages/pdtoolkit-3.18.1 -useropt=-O0#-g -bfd=download -unwind_inc=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2/include -unwind_lib=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2/lib -unwinder=libunwind -papi=/usr/local/packages/papi/5.0.1 -iowrapper
 -openmp -pdt=/usr/local/packages/pdtoolkit-3.18.1 -useropt=-O0#-g -bfd=download -unwind_inc=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2/include -unwind_lib=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2/lib -unwinder=libunwind
 -papi= -openmp -pdt=/usr/local/packages/pdtoolkit-3.18.1 -useropt=-O0#-g -bfd=download -unwind_inc=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2/include -unwind_lib=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2/lib -unwinder=libunwind
 -papi=/usr/local/packages/papi/5.0.1 -openmp -pdt=/usr/local/packages/pdtoolkit-3.18.1 -useropt=-O0#-g -bfd=download -unwind_inc=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2/include -unwind_lib=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2/lib -unwinder=libunwind
 -openmp -pdt=/usr/local/packages/pdtoolkit-3.18.1 -useropt=-O0#-g -bfd=download -unwind_inc=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2/include -unwind_lib=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2/lib -unwinder=libunwind
 -openmp -opari -pdt=/usr/local/packages/pdtoolkit-3.18.1 -useropt=-O0#-g -bfd=download
 -openmp -pdt=/usr/local/packages/pdtoolkit-3.18.1 -useropt=-O0#-g -bfd=download -unwind_inc=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2/include -unwind_lib=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2/lib -unwinder=libunwind

 -openmp -pdt=/usr/local/packages/pdtoolkit-3.18.1 -bfd=download -unwind_inc=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2/include -unwind_lib=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2/lib -unwinder=libunwind
 -openmp -pdt=/usr/local/packages/pdtoolkit-3.18.1 -bfd=download -unwind_inc=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2/include
 -openmp -pdt=/usr/local/packages/pdtoolkit-3.18.1 -bfd=download

 -openmp -pdt=/home/users/khuck/install/pdtoolkit-cvs -unwinder=libunwind -libunwinddir=/home/users/khuck/install/libunwind-1.1-gnu
 -openmp -pdt=/home/users/khuck/install/pdtoolkit-cvs -unwinder=libunwind -unwind_dir=/home/users/khuck/install/libunwind-1.1-gnu
 -openmp -pdt=/home/users/khuck/install/pdtoolkit-cvs -unwinder=libunwind -unwind_inc=/home/users/khuck/instal
 -openmp -pdt=/home/users/khuck/install/pdtoolkit-cvs -unwinder=libunwind -unwind_inc=/home/users/khuck/install/libunwind-1.1-gnu/include -unwind_lib=/home/users/khuck/install/libunwind-1.1-gnu/lib
 -openmp -pdt=/home/users/khuck/install/pdtoolkit-cvs -unwinder=libunwind -unwind_inc=/home/users/khuck/install/libunwind-1.1-gnu/include -unwind_lib=/home/users/khuck/install/libunwind-1.1-gnu/lib -bff=download
 -openmp -pdt=/home/users/khuck/install/pdtoolkit-cvs -unwinder=libunwind -unwind_inc=/home/users/khuck/install/libunwind-1.1-gnu/include -unwind_lib=/home/users/khuck/install/libunwind-1.1-gnu/lib -bfd=download
 -openmp -pdt=/home/users/khuck/install/pdtoolkit-cvs -bfd=download
 -openmp -pdt=/home/users/khuck/install/pdtoolkit-cvs -unwinder=libunwind -unwind_dir=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2
 -openmp -pdt=/home/users/khuck/install/pdtoolkit-cvs
 -openmp -pdt=/home/users/khuck/install/pdtoolkit-cvs -unwind=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2
 -openmp -pdt=/home/users/khuck/install/pdtoolkit-cvs -unwind=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2 -unwinder=libunwind
 -openmp -pdt=/home/users/khuck/install/pdtoolkit-cvs -unwind=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2
 -openmp -pdt=/home/users/khuck/install/pdtoolkit-cvs
 -prefix=/home/users/khuck/build/tau2-master -pdt=/home/users/khuck/build/pdtoolkit-cvs -mpi -iowrapper
 -openmp -pdt=/home/users/khuck/install/pdtoolkit-cvs
 -openmp -pdt=/home/users/khuck/install/pdtoolkit-cvs -unwind=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2 -bfd=download
 -openmp -pdt=/home/users/khuck/install/pdtoolkit-cvs -unwind=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2 -bfd=download -useropt=-g#-O0
 -mpi -pdt=/home/users/khuck/install/pdtoolkit-cvs
 -openmp -pdt=/home/users/khuck/install/pdtoolkit-cvs
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-cvs -papi= -iowrapper -bfd=download -openmp -useropt=-g#-O2
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-cvs -papi=/usr/local/packages/papi/5.0.1 -iowrapper -bfd=download -openmp -useropt=-g#-O2
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-cvs -papi= -iowrapper -bfd=download -openmp -useropt=-g#-O2
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-cvs -papi=/usr/local/packages/papi/5.0.1 -iowrapper -bfd=download -openmp -useropt=-g#-O2
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-cvs -iowrapper -bfd=download -openmp -useropt=-g#-O2
 -fortran=gfortran -pdt=/usr/local/packages/pdtoolkit-3.17-tank -papi=/usr/local/packages/papi-4.1.3/ -iowrapper -bfd=download -pthread -useropt=-g#-O2
 -apocost: Print the cost model of the parallelism in each parallelizable loops
 -cc=pgcc -c++=pgCC -fortran=pgi -pdt=/usr/local/packages/pdtoolkit-3.17-tank -pdtcompdir=pgi -papi=/usr/local/packages/papi-4.1.3/ -iowrapper -bfd=download -openmp -useropt=-g#-O2
 -cc=pgcc -c++=pgCC -fortran=pgi -pdt=/usr/local/packages/pdtoolkit-3.17-tank -pdtcompdir=pgi -papi=/usr/local/packages/papi-4.1.3/ -iowrapper -bfd=download -openmp -useropt=-g#-O0
 -openmp -pdt=/home/users/khuck/install/pdtoolkit-cvs
 -openmp -pdt=/home/users/khuck/install/pdtoolkit-cvs -useropt=-g#-O0
 -cc=pgcc -c++=pgCC -fortran=pgi -pdt=/usr/local/packages/pdtoolkit-3.17-tank -pdtcompdir=pgi -papi=/usr/local/packages/papi-4.1.3/ -iowrapper -bfd=download -openmp -useropt=-g#-O0
 -openmp -pdt=/home/users/khuck/install/pdtoolkit-cvs -useropt=-g#-O0
 -openmp -pdt=/home/users/khuck/install/pdtoolkit-cvs
 -cc=icc -c++=icpc -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -openmp
 -pthread
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -openmp
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -openmp -DISABLESHARED
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -openmp
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pthread
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -openmp
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -openmp -useropt=-g#-O0
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -openmp
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -openmp -DISABLESHARED
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -openmp -DISABLESHARED -useropt=-g#-O0
 -cc=icc -c++=icpc -fortran=intel -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp
 -cc=icc -c++=icpc -fortran=intel -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -bfd=download
 -cc=icc -c++=icpc -fortran=intel -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -bfd=/home/users/khuck/install/binutils-2.22-mic -unwind=/home/users/khuck/install/libunwind-1.1-mic
 -cc=icc -c++=icpc -fortran=intel -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -bfd=/home/users/khuck/install/binutils-2.22-mic -unwind=/home/users/khuck/install/libunwind-1.1-mic -useropt=-mmic
 -cc=icc -c++=icpc -fortran=intel -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -bfd=/home/users/khuck/install/binutils-2.22-mic -unwind=/home/users/khuck/install/libunwind-1.1-mic
 -cc=mcc -c++=mcxx -openmp -opari
 -cc=allmcc -c++=mcxx -openmp -opari
 -cc=mcxx -c++=mcxx -openmp -opari
 -cc=mcc -c++=mcxx -openmp -opari
 -cc=icc -c++=icpc -fortran=intel -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -score-p=/home/users/khuck/install/score-p-1.1.1-mic/
 -cc=icc -c++=icpc -fortran=intel -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -score-p=/home/users/khuck/install/score-p-1.1.1-mic
 -cc=icc -c++=icpc -fortran=intel -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -scorep=/home/users/khuck/install/score-p-1.1.1-mic
 -cc=icc -c++=icpc -fortran=intel -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -scorep=/home/users/khuck/install/score-p-1.1.1-mic -opari
 -cc=icc -c++=icpc -fortran=intel -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp
 -prefix=/home/users/khuck/install/tau2-intel-mic -cc=icc -c++=icpc -fortran=intel -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp
 -pdt=/home/users/khuck/build/pdtoolkit-cvs -openmp
 -pdt=/home/users/khuck/build/pdtoolkit-cvs -openmp -bfd=download -unwind=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2
 -pdt=/home/users/khuck/build/pdtoolkit-cvs -pdt_c++=g++ -openmp -bfd=download -cc=icc -c++=icpc -fortran=intel
 -useropt=-g#-O0 -pdt=/home/users/khuck/build/pdtoolkit-cvs -pdt_c++=g++ -openmp -bfd=download -cc=icc -c++=icpc -fortran=intel
 -pdt=/home/users/khuck/build/pdtoolkit-cvs -pdt_c++=g++ -openmp -bfd=download -cc=icc -c++=icpc -fortran=intel -useropt=-DTAU_USE_OMPT
 -pdt=/home/users/khuck/build/pdtoolkit-cvs -pdt_c++=g++ -openmp -bfd=download -cc=icc -c++=icpc -fortran=intel -useropt=-DTAU_USE_OMPT#-g#-O0
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -bfd=download -unwind=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2 -openmp -gomp -useropt=-O3
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -bfd=download -unwind=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2 -openmp -useropt=-O3
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -bfd=download -unwind=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2 -openmp -useropt=-O0#-g
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -bfd=download -unwind=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2 -openmp -useropt=-O0#-g -DISABLESHARED

 -pdt=/home/users/khuck/install/pdtoolkit-cvs -bfd=download -unwind=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2 -openmp -useropt=-O3 -DISABLESHARED
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -bfd=download -unwind=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2 -openmp -useropt=-O3 -DISABLESHARED -prefix=/home/users/khuck/install/tau2-openmp-gcc
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -bfd=download -unwind=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2 -openmp -useropt=-O3 -DISABLESHARED
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -openmp -useropt=-O3 -DISABLESHARED
 -fortran=gnu -pdt=/home/users/khuck/install/pdtoolkit-cvs -openmp -useropt=-O3 -DISABLESHARED
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -cc=opencc -c++=openCC -fortran=openf90 -useropt=-O3
 -papi=/usr/local/packages/papi/5.0.1 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -cc=opencc -c++=openCC -fortran=openf90 -useropt=-O3
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -cc=opencc -c++=openCC -fortran=openf90 -useropt=-O3 -opari
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -cc=opencc -c++=openCC -fortran=openf90 -useropt=-O3
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -cc=opencc -c++=openCC -fortran=openf90 -useropt=-O3 -bfd=download -unwind=/home/users/khuck/install/libunwind-1.1-gnu
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -cc=opencc -c++=openCC -fortran=openf90 -bfd=download -unwind=/home/users/khuck/install/libunwind-1.1-gnu
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -cc=opencc -c++=openCC -fortran=openf90 -bfd=/home/users/khuck/install/binutils-2.22-opencc -unwind=/home/users/khuck/install/libunwind-1.1-gnu
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -cc=opencc -c++=openCC -fortran=openf90 -bfd=download
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -cc=opencc -c++=openCC -fortran=openf90 -bfd=download -useropt=-O0#-g
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -cc=opencc -c++=openCC -fortran=openf90 -bf
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -cc=opencc -c++=openCC -fortran=openf90 -bfd=download -unwind=/home/users/khuck/install/libunwind-1.1-opencc
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -cc=opencc -c++=openCC -fortran=openf90 -bfd=download -unwind=/home/users/khuck/install/libunwind-1.1-opencc -papi=/usr/local/packages/papi/5.0.1
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -useropt=-g#-pg
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -useropt=-g#-pg -cc=icc -c++=icpc -fortran=intel
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -useropt=-g#-pg -cc=icc -c++=icpc -fortran=intel
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -useropt=-g#-pg-DTAU_USE_FAST_THREADID -cc=icc -c++=icpc -fortran=intelvi
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -useropt=-DTAU_USE_FAST_THREADID#-O3 -cc=icc -c++=icpc -fortran=intel
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -useropt=-DTAU_USE_FAST_THREADID#-O2 -cc=icc -c++=icpc -fortran=intel
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -useropt=-DTAU_USE_FAST_THREADID -cc=icc -c++=icpc -fortran=intel
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -useropt=-DTAU_USE_FAST_THREADID#-O3 -cc=icc -c++=icpc -fortran=intel
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -useropt=-DTAU_USE_FAST_THREADID#-O3 -cc=icc -c++=icpc -fortran=intel -prefix=/home/users/khuck/install/tau2-intel-mic
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -useropt=-DTAU_USE_FAST_THREADID -cc=ic
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -useropt=-DTAU_USE_FAST_THREADID#-O3 -cc=icc -c++=icpc -fortran=intel -prefix=/home/users/khuck/install/tau2-intel-mic
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -useropt=-DTAU_USE_FAST_THREADID -cc=icc -c++=icpc -fortran=intel -prefix=/home/users/khuck/install/tau2-intel-mic
 -prefix=/home/users/khuck/install/tau2-intel-mic -cc=icc -c++=icpc -fortran=intel -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -useropt=-DTAU_USE_FAST_THREADID
 -prefix=/home/users/khuck/install/tau2-intel-mic -cc=icc -c++=icpc -fortran=intel -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp
 -prefix=/home/users/khuck/install/tau2-intel-mic -cc=icc -c++=icpc -fortran=intel -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -useropt=-DTAU_USE_FAST_THREADID#-O3
 -prefix=/home/users/khuck/install/tau2-intel-mic -cc=icc -c++=icpc -fortran=intel -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp
 -prefix=/home/users/khuck/install/tau2-intel-mic -cc=icc -c++=icpc -fortran=intel -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -useropt=-O3
 -prefix=/home/users/khuck/install/tau2-intel-mic -cc=icc -c++=icpc -fortran=intel -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -useropt=-DTAU_USE_FAST_THREADID#-O3
 -mpi -c++=mpicxx -cc=mpicc -fortran=gfortran -bfd=download
 -mpi -c++=mpicxx -cc=mpicc -fortran=gfortran -bfd=download -unwind=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2
 -omptlib=/home/users/khuck/src/intel-openmp-rtl/branches/ompt-support/itt/libomp_oss/tmp/lin_32e-rtl_5_nor_dyn.12.rel.40.c0.t0-frankenstein -omptlibrary=-liomp5 -unwind=/usr/local/packages/libunwind -openmp -pdt=/usr/local/packages//pdtoolkit-3.19p1 -c++=icpc -cc=icc -fortran=intel -bfd=download
 -omptlib=/home/users/khuck/src/intel-openmp-rtl/branches/ompt-support/itt/libomp_oss/tmp/lin_32e-rtl_5_nor_dyn.12.rel.40.c0.t0-frankenstein -omptlibrary=-liomp5 -unwind=/usr/local/packages/libunwind -openmp -pdt=/usr/local/packages/pdtoolkit-3.19p1 -pdt_c++=g++ -c++=icpc -cc=icc -fortran=intel -bfd=download
 -omptlib=/home/users/khuck/src/intel-openmp-rtl/branches/ompt-support/itt/libomp_oss/tmp/lin_32e-rtl_5_nor_dyn.12.rel.40.c0.t0-frankenstein -omptlibrary=-liomp5 -unwind=/usr/local/packages/libunwind -openmp -pdt=/home/users/khuck/install/pdtoolkit-3.19p1 -pdt_c++=g++ -c++=icpc -cc=icc -fortran=intel -bfd=download

 -prefix=/home/users/khuck/install/tau2-intel-mic -cc=icc -c++=icpc -fortran=intel -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp
 -prefix=/home/users/khuck/install/tau2-intel-mic -cc=icc -c++=icpc -fortran=intel -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -ompt=download
 -bfd=download -unwind=download -mpi -papi=/usr/local/packages/papi/5.0.1
 -bfd=download -unwind=download -mpi -papi=/usr/local/packages/papi/5.0.1 -pdt=/home/users/khuck/install/pdtoolkit-3.19p1
 -cc=icc -cxx=icpc -fortran=intel -bfd=download -unwind=download -mpi -papi=/usr/local/packages/papi/5.0.1 -pdt=/home/users/khuck/install/pdtoolkit-3.19p1
 -cc=icc -c++=icpc -fortran=intel -bfd=download -unwind=download -mpi -papi=/usr/local/packages/papi/5.0.1 -pdt=/home/users/khuck/install/pdtoolkit-3.19p1
 -bfd=download -unwind=download -papi=/usr/local/packages/papi/5.0.1 -pdt=/home/users/khuck/install/pdtoolkit-3.19p1
 -mpi -pdt=/home/users/khuck/install/pdtoolkit-3.19p1
 -mpi -pdt=/home/users/khuck/install/pdtoolkit-3.19p1 -mpilib=/usr/local/packages/mvapich2/1.9_gcc-4.4
 -mpi -pdt=/home/users/khuck/install/pdtoolkit-3.19p1 -cc=mpicc -c++=mpicxx -fortran=mpif90
 -useropt=-DTAU_MPICH3 -mpi -pdt=/home/users/khuck/install/pdtoolkit-3.19p1 -cc=mpicc -c++=mpicxx -fortran=mpif90
 -useropt=-DTAU_MPICH3 -mpi -pdt=/home/users/khuck/install/pdtoolkit-3.19p1 -cc=mpicc -c++=mpicxx -fortran=mpif90 -DISABLESHARED
 -papi=/usr/local/packages/papi/5.0.1 -pdt=/home/users/khuck/install/pdtoolkit-3.19p1
 -useropt=-DTAU_MPICH3 -mpi -pdt=/home/users/khuck/install/pdtoolkit-3.19p1 -cc=pgcc -c++=pgCC -fortran=pgi -mpilib=/home/users/khuck/install/mvapich2-1.9/pgi-13.9
 -useropt=-DTAU_MPICH3 -mpi -pdt=/home/users/khuck/install/pdtoolkit-3.19p1 -pdt_c++=g++ -cc=pgcc -c++=pgCC -fortran=pgi -mpilib=/home/users/khuck/install/mvapich2-1.9/pgi-13.9
 -useropt=-DTAU_MPICH3 -mpi -pdt=/home/users/khuck/install/pdtoolkit-3.19p1 -cc=pgcc -c++=pgCC -fortran=pgi -mpilib=/home/users/khuck/install/mvapich2-1.9/pgi-13.9/lib -mpiinc=/home/users/khuck/install/mvapich2-1.9/pgi-13.9/include
 -useropt=-DTAU_MPICH3 -mpi -pdt=/home/users/khuck/install/pdtoolkit-3.19p1 -pdt_c++=g++ -cc=pgcc -c++=pgCC -fortran=pgi -mpilib=/home/users/khuck/install/mvapich2-1.9/pgi-13.9/lib -mpiinc=/home/users/khuck/install/mvapich2-1.9/pgi-13.9/include
 -useropt=-DTAU_MPICH3#-O2 -mpi -pdt=/home/users/khuck/install/pdtoolkit-3.19p1 -pdt_c++=g++ -cc=pgcc -c++=pgCC -fortran=pgi -mpilib=/home/users/khuck/install/mvapich2-1.9/pgi-13.9/lib -mpiinc=/home/users/khuck/install/mvapich2-1.9/pgi-13.9/include
 -ompt -pdt=/home/users/khuck/install/pdtoolkit-3.19p1
 -ompt -openmp -pdt=/home/users/khuck/install/pdtoolkit-3.19p1
 -omptlib=/home/users/khuck/install/gcc-4.8.2/lib64 -omptlibrary=-lgomp -openmp -pdt=/home/users/khuck/install/pdtoolkit-3.19p1
 -ompt -openmp
 -ompt -openmp -pdt=/home/users/khuck/install/pdtoolkit-3.19p1
 -ompt -openmp -pdt=/home/users/khuck/install/pdtoolkit-3.19p1 -useropt=-O0#-g
 -ompt -openmp -pdt=/home/users/khuck/install/pdtoolkit-3.19p1 -useropt=-O0#-g -bfd=download -unwind=download
 -ompt -openmp -pdt=/home/users/khuck/install/pdtoolkit-3.19p1 -bfd=download -unwind=download -papi=/usr/local/packages/papi/4.2.1
 -ompt -openmp -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=download -unwind=download -papi=/usr/local/packages/papi/4.2.1
 -ompt -openmp -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=/usr -unwind=download -papi=
 -ompt -openmp -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=/usr -unwind=download -papi=/usr/local/packages/papi/4.2.1
 -ompt -openmp -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=/home/users/khuck/install/binutils-2.20.1a -unwind=download -papi=/usr/local/packages/papi/4.2.1
 -ompt -openmp -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=download -unwind=download -papi=/usr/local/packages/papi/4.2.1
 -cc=orcc -c++=orCC -fortran=open64 -openmp -binutils=download -papi=/usr/local/packages/papi/5.0.1
 -cc=orcc -c++=orCC -fortran=open64 -openmp -bfd=download -papi=/usr/local/packages/papi/5.0.1
 -useropt=-g#-O0 -cc=orcc -c++=orCC -fortran=open64 -openmp -bfd=download -papi=/usr/local/packages/papi/5.0.1
 -useropt=-g#-O0 -cc=orcc -c++=orCC -fortran=open64 -openmp -bfd=download -papi=/usr/local/packages/papi/5.0.1 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -unwind=download
 -cc=icc -c++=icpc -fortran=intel -bfd=download -unwind=download -pthread
 -bfd=/home/users/khuck/install/binutils-2.20.1a -unwind=download -pthread -cc=icc -c++=icpc -fortran=intel
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -cc=opencc -c++=openCC -fortran=openf90 -bfd=download -unwind=/home/users/khuck/install/libunwind-1.1-opencc -papi=/usr/local/packages/papi/5.0.1
 -cc=icc -c++=icpc -fortran=intel -openmp -ompt=download -bfd=download -unwind=download
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -cc=opencc -c++=openCC -fortran=openf90 -bfd=download -unwind=/home/users/khuck/install/libunwind-1.1-opencc -papi=/usr/local/packages/papi/5.0.1
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -cc=opencc -c++=openCC -fortran=openf90 -bfd=download -unwind=/home/users/khuck/install/libunwind-1.1-opencc -papi=/usr/local/packages/papi/5.0.1 -useropt=-g#-O0
 cat .last_config
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -cc=opencc -c++=openCC -fortran=openf90 -bfd=/home/users/khuck/install/binutils-2.22-opencc -unwind=/home/users/khuck/install/libunwind-1.1-opencc -papi=/usr/local/packages/papi/5.0.1
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -cc=opencc -c++=openCC -fortran=openf90 -bfd=download -unwind=/home/users/khuck/install/libunwind-1.1-opencc -papi=/usr/local/packages/papi/5.0.1
 -openmp -bfd=/usr -unwind=download -papi=/usr/local/packages/papi/5.0.1
 -jdk=/usr/local/packages/java/java64-1.7
 -jdk=/usr/local/packages/java/java64-1.6-jdk
 -jdk=/usr/local/packages/java/java64-1.5
 -bfd=/usr -unwind=download -pthread -cc=icc -c++=icpc -fortran=intel
 -bfd=/home/users/khuck/install/binutils-2.20.1a -unwind=download -pthread -cc=icc -c++=icpc -fortran=intel
 -bfd=/home/users/khuck/install/binutils-2.20.1a -unwind=download -pthread -cc=icc -c++=icpc -fortran=intel -useropt=-g#-O0
 -bfd=/home/users/khuck/install/binutils-2.20.1a -unwind=download -pthread -useropt=-g#-O0#-DDEBUG_PROF -cc=icc -cxx=icpc -fortran=intel
 -bfd=/home/users/khuck/install/binutils-2.20.1a -unwind=download -pthread -useropt=-g#-O0#-DDEBUG_PROF -cc=icc -cxx=icpc -fortran=intel -cc=icc -c++=icpc -fortran=intel
 -bfd=/home/users/khuck/install/binutils-2.20.1a -unwind=download -pthread -useropt=-O2#-DTAU_TBB_SUPPORT -cc=icc -c++=icpc -fortran=intel -papi=/usr/local/packages/papi/5.0.1
 -bfd=download -unwind=download -pthread -useropt=-O2#-DTAU_TBB_SUPPORT -cc=
 -bfd=download -unwind=download -pthread -useropt=-O2#-DTAU_TBB_SUPPORT -cc=icc -c++=icpc -fortran=intel -papi=/usr/local/packages/papi/5.0.1
 -tbb -bfd=download -unwind=download -cc=icc -c++=icpc -fortran=intel
 -pthread -tbb -bfd=download -unwind=download -cc=icc -c++=icpc -fortran=intel
 -bfd=download
 -tbb -bfd=download -unwind=download -cc=icc -c++=icpc -fortran=intel
 -openmp -bfd=download -unwind=download
 -openmp -bfd=download -unwind=download -pdt=/home/users/khuck/install/pdtoolkit-3.20
 -pthread -papi=/usr/local/packages/papi-5.3.0 -prefix=/home/users/khuck/src/hpx-build/tau-hpx

 -mpi -pdt=/home/users/khuck/install/pdtoolkit-3.20
 -cc=orcc -c++=orCC -fortran=open64 -openmp -bfd=download -papi=/usr/local/packages/papi/5.0.1 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -unwind=download
 -arch=mic_linux -cc=icc -c++=icpc -fortran=intel -bfd=download -libunwind=download -ompt=download -pdt=/home/users/khuck/install/pdtoolkit-3.20 -iowrapper -useropt=-O2#-g#-fPIC -openmp
 -arch=mic_linux -cc=icc -c++=icpc -fortran=intel -bfd=download -unwind=download -ompt=download -pdt=/home/users/khuck/install/pdtoolkit-3.20 -iowrapper -useropt=-O2#-g#-fPIC -openmp
 -cc=orcc -c++=orCC -fortran=open64 -openmp -bfd=download -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -unwind=download
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=/usr -unwind=download -openmp
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=/usr -unwind=download -openmp -useropt=-g#-O0
 -cc=orcc -c++=orCC -fortran=open64 -openmp -bfd=/usr -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -unwind=download
 -cc=orcc -c++=orCC -fortran=open64 -openmp -bfd=/usr -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -unwind=download -useropt=-g#-O2
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=/usr -unwind=download -openmp
 -cc=orcc -c++=orCC -fortran=open64 -openmp -bfd=/usr -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -unwind=download
 -cc=orcc -c++=orCC -fortran=open64 -openmp -bfd=/usr -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -unwind=download -useropt=-O0
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=/usr -unwind=download -ompt=download -cc=icc -c++=icpc -fortran=intel -openmp
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=/usr -unwind=download -ompt=download -cc=icc -c++=icpc -fortran=intel -openmp -useropt=-g#-O0
 -bfd=download -unwind=download
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=download -unwind=download -ompt=download -cc=icc -c++=icpc -fortran=intel -openmp -useropt=-g#-O0
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -cc=icc -c++=icpc -fortran=intel -useropt=-g#-O0
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -cc=icc -c++=icpc -fortran=intel -useropt=-g#-O0 -openmp
 -pdt_c++=g++ -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=download -unwind=download -ompt=download -cc=icc -c++=icpc -fortran=intel -openmp -useropt=-g#-O0
 -bfd=download -unwind=download
 -bfd=download -unwind=download -openmp
 -bfd=download -unwind=download -openmp -useropt=-g#-O0
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -cc=opencc -c++=openCC -fortran=openf90 -bfd=download -unwind=download
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -cc=opencc -c++=openCC -fortran=openf90 -bfd=download -unwind=download
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -cc=opencc -c++=openCC -fortran=openf90 -bfd=download -unwind=download -useropt=-g#-O0
 -bfd=download -unwind=download -openmp -useropt=-g#-O0
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -cc=opencc -c++=openCC -fortran=openf90 -bfd=download -unwind=download
 -bfd=download -unwind=download -openmp
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -cc=opencc -c++=openCC -fortran=openf90 -bfd=download -unwind=download
 -bfd=download -unwind=download -openmp
 -bfd=download -unwind=download -openmp -cc=opencc -c++=openCC -fortran=openf90
 -bfd=download -unwind=download -openmp -cc=opencc -c++=openCC -fortran=openf90 -useropt=-DDEBUG_PROF
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -bfd=download -unwind=download -openmp -cc=opencc -c++=openCC -fortran=openf90
 -pdt_c++=g++ -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=download -unwind=download -ompt=download -cc=icc -c++=icpc -fortran=intel -openmp
 -bfd=download -unwind=download -openmp
 -bfd=download -unwind=download -openmp -useropt=-g#-O0
 -arch=mic_linux -cc=icc -c++=icpc -fortran=intel -bfd=download -unwind=download -ompt=download -pdt=/home/users/khuck/install/pdtoolkit-3.20 -iowrapper -useropt=-O2#-g#-fPIC -openmp
 -mpi -bfd=download -unwind=download -openmp -useropt=-g#-O0
 -mpi -bfd=download -unwind=download -openmp -useropt=-g#-O0 -mpiinc=/usr/local/packages/openmpi/1.5_gcc-4.5-tm/include -mpilib=/usr/local/packages/openmpi/1.5_gcc-4.5-tm/lib
 -bfd=download -unwind=download -openmp
 -bfd=download -unwind=download -openmp
 -bfd=download -unwind=download -openmp -papi=/usr/local/packages/papi/5.0.1
 -pdt=/home/users/norris/soft/pdtoolkit-3.20 -pdt_c++=g++ -fortran=gnu -cuda=/usr/local/packages/cuda/5.5 -bfd=download
 -pdt=/home/users/norris/soft/pdtoolkit-3.20 -pdt_c++=g++ -fortran=gnu -cuda=/usr/local/packages/cuda/5.5 -bfd=download -arch=x86_64
 -bfd=download -unwind=download
 -bfd=download -unwind=download -pdt=/home/users/khuck/install/pdtoolkit-3.20
 --help
 -iowrapper -bfd=download -unwind=download -pdt=/home/users/khuck/install/pdtoolkit-3.20
 -pdt=/home/users/norris/soft/pdtoolkit-3.20 -pdt_c++=g++ -fortran=gnu -cuda=/usr/local/packages/cuda/5.5 -bfd=download
 -pdt=/home/users/norris/soft/pdtoolkit-3.20 -pdt_c++=g++ -fortran=gnu -cuda=/usr/local/packages/cuda/5.5 -bfd=download -arch=x86_64
 -pdt=/home/users/norris/soft/pdtoolkit-3.20 -pdt_c++=g++ -fortran=gnu -cuda=/usr/local/packages/cuda/5.5 -arch=x86_64
 -bfd=download -unwind=download -openmp
 -bfd=download -unwind=download -openmp -useropt=-g#-O0
 -arch=mic_linux -cc=icc -c++=icpc -fortran=intel -arch=mic_linux -bfd=download -unwind=download -pdt=/work/02295/jlinford/pdtoolkit-3.20 -iowrapper -useropt=-O2\ -g\ -fPIC -openmp -ompt=download -papi=/opt/apps/papi-mic/5.3.0
 -arch=mic_linux -cc=icc -c++=icpc -fortran=intel -arch=mic_linux -bfd=download -unwind=download -pdt=/home/users/khuck/install/pdtoolkit-3.20 -iowrapper -useropt=-O2#-g#-fPIC -openmp -ompt=download -papi=
 -arch=mic_linux -cc=icc -c++=icpc -fortran=intel -arch=mic_linux -bfd=download -unwind=download -pdt=/home/users/khuck/install/pdtoolkit-3.20 -iowrapper -useropt=-O2#-g#-fPIC -openmp -ompt=download -papi=/usr/local/packages/papi/5.0.1
 -arch=mic_linux -cc=icc -c++=icpc -fortran=intel -arch=mic_linux -bfd=download -unwind=download -pdt=/home/users/khuck/install/pdtoolkit-3.20 -iowrapper -useropt=-O2#-g#-fPIC -openmp -ompt=download
 -cc=icc -c++=icpc -fortran=intel -bfd=download -unwind=download -pdt=/home/users/khuck/install/pdtoolkit-3.20 -iowrapper -useropt=-O2#-g#-fPIC -openmp -ompt=download
 -arch=mic_linux -cc=icc -c++=icpc -fortran=intel -arch=mic_linux -bfd=download -unwind=download -pdt=/home/users/khuck/install/pdtoolkit-3.20 -iowrapper -useropt=-O2#-g#-fPIC -openmp -ompt=download
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -openmp -bfd=download -unwind=download
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -openmp -bfd=download -unwind=download -papi=/usr/local/packages/papi/5.0.1
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=download -unwind=download -papi=/usr/local/packages/papi/5.0.1
 -arch=mic_linux -cc=icc -c++=icpc -fortran=intel -arch=mic_linux -bfd=download -unwind=download -pdt=/home/users/khuck/install/pdtoolkit-3.20 -iowrapper -useropt=-O2#-g#-fPIC -openmp -ompt=download
 -arch=mic_linux -cc=icc -c++=icpc -fortran=intel -arch=mic_linux -bfd=download -unwind=download -pdt=/home/users/khuck/install/pdtoolkit-3.20 -iowrapper -useropt=-O0#-g#-fPIC -openmp -ompt=download
 -pdt=/home/users/norris/soft/pdtoolkit-3.20 -pdt_c++=g++ -fortran=gnu -cuda=/usr/local/packages/cuda/5.5 -arch=x86_64
 -pdt=/home/users/norris/soft/pdtoolkit-3.20 -pdt_c++=g++ -fortran=gnu -cuda=/usr/local/packages/cuda/5.5 -arch=x86_64 -useropt=-g#-O0
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -openmp -bfd=download -unwind=download
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -openmp -bfd=download -unwind=download -papi=/usr/local/packages/papi/5.0.1
 -prefix=/home/users/khuck/install/tau-gnu-hpx -pthread -bfd=download
 -prefix=/home/users/khuck/install/tau-gnu-hpx -pthread -bfd=download -unwind=download -iowrapper
 -useropt=-g#-O0 -prefix=/home/users/khuck/install/tau-gnu-hpx -pthread -bfd=download -unwind=download -iowrapper
 -cc=icc -c++=icpc -fortran=intel -bfd=download -unwind=download -pdt=/home/users/khuck/install/pdtoolkit-3.20 -iowrapper -openmp -ompt=download
 -bfd=download -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/usr/local/packages/papi/5.0.1
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -mpi
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -mpi -mpiinc=/usr/local/packages/openmpi/1.7_gcc-4.8-tm/include -mpilib=/usr/local/packages/openmpi/1.7_gcc-4.8-tm/lib -openmp
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -mpi -mpiinc=/usr/local/packages/openmpi/1.7_gcc-4.8-tm/include -mpilib=/usr/local/packages/openmpi/1.7_gcc-4.8-tm/lib -openmp -useropt=-DTAU_MPICH3_CONST=const
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -mpi -mpiinc=/usr/local/packages/openmpi/1.7_gcc-4.8-tm/include -mpilib=/usr/local/packages/openmpi/1.7_gcc-4.8-tm/lib -openmp
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -mpi
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -mpi -cc=mpicc -cxx=mpicxx
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -mpi -cc=mpicc -c++=mpicxx
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -mpi -cc=mpicc -c++=mpicxx -fortran=gfortran
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -mpi -cc=mpicc -c++=mpicxx -fortran=mpif90
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -mpi -cc=mpicc -c++=mpicxx -fortran=mpif90 -openmp
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -mpi -cc=mpicc -c++=mpicxx -fortran=mpif90
 -pdt=/home/users/khuck/install/pdtoolkit-3.20
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=/usr
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=/usr -bfd=/usr
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=download
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=download -pdt_c++=g++ -c++=icpc -cc=icc -fortran=intel
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=download -useropt=-DDEBUG_PROF
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=download -useropt=-DDEBUG_PROF
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=download -pdt_c++=g++ -c++=icpc -cc=icc -fortran=intel
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=download -pdt_c++=g++ -c++=icpc -cc=icc -fortran=intel
 -c++=icpc -cc=icc
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=download -pdt_c++=g++ -c++=icpc -cc=icc -fortran=intel
 -c++=icpc -cc=icc
 -openmp -pdt=/home/users/khuck/install/pdtoolkit-3.20 -binutils=download
 -openmp -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=download
 -openmp -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=download -unwind=download
 -openmp -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=download -unwind=download -useropt=-DDEBUG_PROF#-O0#-g
 -bfd=download -unwind=download
 -bfd=download -unwind=download -pdt=/home/users/khuck/install/pdtoolkit-3.20
 -useropt=-Wall -bfd=download -unwind=download -pdt=/home/users/khuck/install/pdtoolkit-3.20
 -useropt=-Wall#-Werror -bfd=download -unwind=download
 -useropt=-Wall#-Werror -bfd=download -unwind=download -cc=pgcc -c++=pgCC -fortran=pgi
 -useropt=-Wall#-Werror -bfd=download -unwind=download -papi=/usr/local/packages/papi/4.1.3
 -useropt=-Wall#-Werror -bfd=download -unwind=download -papi=/usr/local/packages/papi/4.1.3 -cc=pgcc -c++=pgCC -fortran=pgi -mpi -mpiinc=/usr/local/packages/openmpi/1.7_pgi-13-tm/include -mpilib=/usr/local/packages/openmpi/1.7_pgi-13-tm/lib
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/usr/local/packages/papi/5.0.1 -unwind=download -iowrapper -bfd=download -openmp -useropt=-g#-O2-Wall#-Werror
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/usr/local/packages/papi/5.0.1 -unwind=download -iowrapper -bfd=download -openmp -useropt=-g#-O2
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/usr/local/packages/papi/5.0.1 -unwind=download -iowrapper -bfd=download -openmp -useropt=-g#-O0#-DDEBUG_LOCK_PROBLEMS
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/usr/local/packages/papi/5.0.1 -unwind=download -bfd=download -openmp -useropt=-g#-O0#-DDEBUG_LOCK_PROBLEMS
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/usr/local/packages/papi/5.0.1 -unwind=download -bfd=download -openmp -useropt=-g#-O0#-DDEBUG_LOCK_PROBLEMS -setnode0
 -openmp -unwind=download -bfd=download -useropt=-g#-O0#-DDEBUG_LOCK_PROBLEMS
 -useropt=-g#-O0#-DDEBUG_LOCK_PROBLEMS -pdt=/home/users/khuck/install/pdtoolkit-3.20
 -useropt=-g#-O0#-DDEBUG_LOCK_PROBLEMS -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pthread
 -useropt=-g#-O0#-DDEBUG_LOCK_PROBLEMS#-Wall#-Werror -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pthread
 -useropt=-g#-O0#-DDEBUG_LOCK_PROBLEMS#-Wall#-Werror -pdt=/home/users/khuck/install/pdtoolkit-3.20 -openmp
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/usr/local/packages/papi/5.0.1 -unwind=download -iowrapper -bfd=download -openmp -useropt=-g#-O2-Wall#-Werror#-DDEBUG_LOCK_PROBLEMS
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/usr/local/packages/papi/5.0.1 -unwind=download -iowrapper -bfd=download -openmp -useropt=-g#-O2#-Wall#-Werror#-DDEBUG_LOCK_PROBLEMS
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/usr/local/packages/papi/5.0.1 -unwind=download -iowrapper -bfd=download -openmp -useropt=-g#-O2#-Wall#-Werror
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-3.20 -unwind=download -iowrapper -bfd=download -openmp -useropt=-g#-O2#-Wall#-Werror
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-3.20 -unwind=download -iowrapper -bfd=download -openmp -useropt=-g#-O2#-Wall#-Werror#-DDEBUG_LOCK_PROBLEMS
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-3.20 -unwind=download -iowrapper -bfd=download -openmp -useropt=-g#-O0#-Wall#-Werror#-DDEBUG_LOCK_PROBLEMS
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-3.20 -unwind=download -iowrapper -bfd=download -openmp -useropt=-g#-O0#-Wall#-Werror
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-3.20 -unwind=download -iowrapper -bfd=download -openmp -useropt=-g#-O0
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-3.20 -unwind=download -iowrapper -bfd=download -openmp -useropt=-g#-O0#-Wall#-Werror
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-3.20 -unwind=download -iowrapper -bfd=download -openmp
 -cc=pgcc -c++=pgCC -fortran=pgi -iowrapper

 -useropt=-g#-O0
 -bfd=download -unwind=download
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -bfd=download -c++=icpc -cc=icc -fortran=intel -mpi
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -bfd=download -c++=icpc -cc=icc -fortran=intel -mpi -mpiinc=/usr/local/packages/openmpi/1.7_intel-13-tm/include -mpilib=/usr/local/packages/openmpi/1.7_intel-13-tm/lib
 -bfd=download -unwind=download
 -cc=icc -c++=icpc -fortran=intel -bfd=download -unwind=download
 -cc=mpicc -c++=mpicxx -fortran=intel -mpi
 -cc=mpicc -c++=mpicxx -fortran=intel -mpi -pthread
 -cc=mpicc -c++=mpicxx -fortran=intel -mpi -pthread -papi=/usr/local/packages/papi/5.0.1
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -cc=mpicc -c++=mpicxx -fortran=intel -mpi -pthread
 -cc=mpicc -c++=mpicxx -fortran=intel -mpi
 -cc=icc -c++=icpc -fortran=intel -openmp -ompt=download -bfd=download -libunwind=download
 -cc=icc -c++=icpc -fortran=intel -openmp -ompt=download -bfd=download -unwind=download
 -cc=icc -c++=icpc -fortran=intel -openmp -ompt=download -bfd=download -unwind=download -DISABLESHARED
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -cc=mpicc -c++=mpicxx -fortran=intel -mpi -openmp
 -mpi -cc=/home/users/khuck/install/openmpi-1.8.1/bin/mpicc -c++=/home/users/khuck/install/openmpi-1.8.1/bin/mpicxx -fortran=gfortran
 -mpi -mpiinc=/home/users/khuck/install/openmpi-1.8.1/include -mpilib=/home/users/khuck/install/openmpi-1.8.1/lib
 -bfd=download -unwind=download -openmp
 -bfd=download -unwind=download -openmp -iowrapper
 -bfd=/usr -unwind=download -openmp
 -bfd=download -unwind=download -openmp
 -bfd=download -unwind=download -openmp -useropt=-O0#-g
 -bfd=download -unwind=download -openmp
 -bfd=/usr -unwind=download -openmp -useropt=-g#-O0
 -bfd=/usr -openmp -useropt=-g#-O0
 -bfd=download -unwind=download -openmp
 -bfd=download -openmp
 -bfd=download -openmp -useropt=-g#-O0
 -bfd=download -openmp
 -bfd=/usr -openmp -unwind=download
 -cc=orcc -c++=orCC -fortran=open64 -openmp -bfd=/usr -unwind=download -useropt=-O0#-g
 -cc=icc -c++=icpc -fortran=intel -openmp -ompt=download -bfd=download -unwind=download
 -bfd=download
 -cc=orcc -c++=orCC -fortran=open64 -openmp -bfd=download -unwind=download -useropt=-O0#-g
 -bfd=download -openmp
 -bfd=download -openmp -useropt=-g#-O0
 -bfd=download -openmp -useropt=-g#-O0 -pdt=/home/users/khuck/install/pdtoolkit-3.20
 -bfd=download -openmp -useropt=-g#-O0
 -useropt=-g#-O0 -cc=icc -c++=icpc -fortran=intel -openmp -ompt=download -bfd=download -unwind=download
 -bfd=download -openmp -useropt=-g#-O0
 -cc=orcc -c++=orCC -fortran=open64 -openmp -bfd=download -unwind=download -useropt=-O0#-g
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -cc=orcc -c++=orCC -fortran=open64 -openmp -bfd=download -unwind=download -useropt=-O0#-g
 -bfd=download -openmp -useropt=-g#-O0 -pdt=/home/users/khuck/install/pdtoolkit-3.20
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -cc=orcc -c++=orCC -fortran=open64 -openmp -bfd=download -unwind=download -useropt=-O0#-g
 -useropt=-g#-O0 -cc=icc -c++=icpc -fortran=intel -openmp -ompt=download -bfd=download -unwind=download
 -useropt=-g#-O0 -cc=icc -c++=icpc -fortran=intel -openmp -ompt=download -bfd=download
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -cc=orcc -c++=orCC -fortran=open64 -openmp -bfd=download -unwind=download -useropt=-O0#-g
 -bfd=download -openmp -useropt=-g#-O0 -pdt=/home/users/khuck/install/pdtoolkit-3.20
 -useropt=-g#-O0 -cc=icc -c++=icpc -fortran=intel -openmp -ompt=download -bfd=download
 -bfd=download -openmp
 -bfd=download -openmp -useropt=-g#-O0
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -cc=orcc -c++=orCC -fortran=open64 -openmp -bfd=download -unwind=download
 -bfd=download -unwind=download
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -cc=orcc -c++=orCC -fortran=open64 -openmp -bfd=download -unwind=download
 -cc=icc -c++=icpc -fortran=intel -openmp -ompt=download -bfd=download
 -bfd=download -openmp
 -unwind=download -bfd=download -openmp
 -bfd=download -openmp
 -bfd=download -openmp -unwind=download
 -bfd=download -openmp -unwind=download -useropt=-g#-O0
 -bfd=/usr -openmp
 -bfd=/usr -openmp -pthread
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=/usr -openmp -pthread
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=/usr -openmp
 -bfd=/usr -openmp -unwind=download
 -bfd=download -unwind=download -openmp
 -bfd=/usr -unwind=download -openmp
 -bfd=download -unwind=download -openmp
 -useropt=-g#-O0 -bfd=download -unwind=download -openmp
 -bfd=download -unwind=download -openmp
 -bfd=download -unwind=download -pthread
 -c++=icpc -cc=icc -fortran=intel -openmp
 -c++=icpc -cc=icc -fortran=intel -openmp -bfd=no
 -c++=icpc -cc=icc -fortran=intel -openmp -arch=mic_linux -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++
 -c++=icpc -cc=icc -fortran=intel -openmp -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -bfd=none
 -c++=icpc -cc=icc -fortran=intel -openmp -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -bfd=none -ompt
 -c++=icpc -cc=icc -fortran=intel -openmp -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -bfd=none -ompt=download
 -openmp -bfd=none -pdt=/home/users/khuck/install/pdtoolkit-3.20
 -openmp -bfd=download
 -openmp -bfd=download -unwind=download
 -openmp -bfd=download -unwind=download -useropt=-g#-O0
 -iowrapper -bfd=download -unwind=download
 -iowrapper -bfd=download -unwind=download -pdt=/opt/tools/pdtoolkit-3.20 -papi=/opt/tools/papi-5.3.0 -openmp
 -iowrapper -bfd=download -unwind=download -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/usr/local/packages/papi/5.3.0 -openmp
 -iowrapper -bfd=download -unwind=download -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/home/users/khuck/install/papi-5.3.0/ -openmp
 -iowrapper -bfd=download -unwind=download -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/home/users/khuck/install/papi-5.3.0/ -openmp -useropt=-g#-O0
 -iowrapper -bfd=download -unwind=download -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/home/users/khuck/install/papi-5.3.0/ -openmp -useropt=-g#-O2
 -iowrapper -bfd=download -unwind=download -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/home/users/khuck/install/papi-5.3.0/ -openmp -useropt=-g#-O0
 -bfd=download -unwind=download -openmp
 -cc=pgcc -c++=pgCC -fortran=pgi -openmp -useropt=-g\ -O2
 -cc=pgcc -c++=pgCC -fortran=pgi -openmp -useropt=-g\ -O2 -opari
 -cc=pgcc -c++=pgCC -fortran=pgi -openmp -useropt=-g#-O2 -opari
 -mpi
 -bfd=download -unwind=download -openmp
 -useropt=-g#-O0 -bfd=download -unwind=download -openmp
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -useropt=-g#-O0 -bfd=download -unwind=download -openmp
 -mpi -mpiinc=/usr/local/packages/openmpi/1.5_gcc-4.5-tm/include -mpilib=/usr/local/packages/openmpi/1.5_gcc-4.5-tm/lib -pthread
 -mpi -mpiinc=/usr/local/packages/openmpi/1.5_gcc-4.5-tm/include -mpilib=/usr/local/packages/openmpi/1.5_gcc-4.5-tm/lib
 -openmp
 -pthread
 -mpi -mpiinc=/usr/local/packages/openmpi/1.5_gcc-4.5-tm/include -mpilib=/usr/local/packages/openmpi/1.5_gcc-4.5-tm/lib -pthread
 -mpi -mpiinc=/usr/local/packages/openmpi/1.5_gcc-4.5-tm/include -mpilib=/usr/local/packages/openmpi/1.5_gcc-4.5-tm/lib -pthread -useropt=-O0#-g
 -mpi -mpiinc=/usr/local/packages/openmpi/1.5_gcc-4.5-tm/include -mpilib=/usr/local/packages/openmpi/1.5_gcc-4.5-tm/lib -useropt=-O0#-g
 -bfd=download -unwind=download -openmp
 -bfd=download -unwind=download -pthread
 -bfd=download -unwind=download -pthread -useropt=-O0#-g
 -mpi -mpiinc=/usr/local/packages/openmpi/1.5_gcc-4.5-tm/include -mpilib=/usr/local/packages/openmpi/1.5_gcc-4.5-tm/lib -papi=/usr/local/packages/papi/5.0.1
 -mpi -mpiinc=/usr/local/packages/openmpi/1.7_gcc-4.8-tm/include -mpilib=/usr/local/packages/openmpi/1.7_gcc-4.8-tm/lib -papi=/usr/local/packages/papi/5.0.1
 -mpi -mpiinc=/usr/local/packages/openmpi/1.7_gcc-4.8-tm/include -mpilib=/usr/local/packages/openmpi/1.7_gcc-4.8-tm/lib -papi=/usr/local/packages/papi/5.0.1 -useropt=-O0#-g
 -useropt=-O0#-g
 -fortran=gfortran -pdt=/home/users/wspear/bin/pdtoolkit-3.19-manticore -papi=/usr/local/packages/papi/5.0.1 -unwind=/home/users/wspear/bin/libunwind-1.1/ -iowrapper -bfd=download -openmp -opari -useropt=-g\ -O2
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/usr/local/packages/papi/5.0.1 -unwind=download -iowrapper -bfd=download -openmp -opari -useropt=-g-O2
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/usr/local/packages/papi/5.0.1 -unwind=download -iowrapper -bfd=download -openmp -opari -useropt=-g#-O2
 -mpi -mpiinc=/usr/local/packages/openmpi/1.7_gcc-4.8-tm/include -mpilib=/usr/local/packages/openmpi/1.7_gcc-4.8-tm/lib -papi=/home/users/khuck/install/papi-5.3.0
 -cc=icc -c++=icpc -fortran=intel -mpi -mpiinc=/usr/local/packages/openmpi/1.7_intel-14-tm/include -mpilib=/usr/local/packages/openmpi/1.7_intel-14-tm/lib -papi=/home/users/khuck/install/papi-5.3.0
 -cc=icc -c++=icpc -fortran=intel -mpi -mpiinc=/usr/local/packages/openmpi/1.7_intel-14-tm/include -mpilib=/usr/local/packages/openmpi/1.7_intel-14-tm/lib -papi=/home/users/khuck/install/papi-5.3.0 -pdt=/home/users/khuck/install/pdtoolkit-3.20
 -cc=icc -c++=icpc -fortran=intel -mpi -mpiinc=/usr/local/packages/openmpi/1.7_intel-13-tm/include -mpilib=/usr/local/packages/openmpi/1.7_intel-13-tm/lib -papi=/home/users/khuck/install/papi-5.3.0 -pdt=/home/users/khuck/install/pdtoolkit-3.20
 -mpi -mpiinc=/usr/local/packages/openmpi/1.7_gcc-4.8-tm/include -mpilib=/usr/local/packages/openmpi/1.7_gcc-4.8-tm/lib -papi=/home/users/khuck/install/papi-5.3.0
 -openmp
 -mpi -mpiinc=/usr/local/packages/openmpi/1.7_gcc-4.8-tm/include -mpilib=/usr/local/packages/openmpi/1.7_gcc-4.8-tm/lib
 -mpi -mpiinc=/usr/local/packages/openmpi/1.7_gcc-4.8-tm/include -mpilib=/usr/local/packages/openmpi/1.7_gcc-4.8-tm/lib -pdt=/home/users/khuck/install/pdtoolkit-3.20
 -mpi -mpiinc=/usr/local/packages/openmpi/1.7_gcc-4.8-tm/include -mpilib=/usr/local/packages/openmpi/1.7_gcc-4.8-tm/lib -pdt=/home/users/khuck/install/pdtoolkit-3.20 -useropt=-g#-O2
 -mpi -mpiinc=/usr/local/packages/openmpi/1.6_gcc-4.7-tm/include -mpilib=/usr/local/packages/openmpi/1.6_gcc-4.7-tm/lib -pdt=/home/users/khuck/install/pdtoolkit-3.20 -useropt=-g#-O2
 -mpi -mpiinc=/usr/local/packages/openmpi/1.6_gcc-4.7-tm/include -mpilib=/usr/local/packages/openmpi/1.6_gcc-4.7-tm/lib -pdt=/home/users/khuck/install/pdtoolkit-3.20 -useropt=-g#-O2 -bfd=download
 -mpi -mpiinc=/usr/local/packages/openmpi/1.6_gcc-4.7-tm/include -mpilib=/usr/local/packages/openmpi/1.6_gcc-4.7-tm/lib -pdt=/home/users/khuck/install/pdtoolkit-3.20 -useropt=-g#-O2 -bfd=download -unwind=download
 -mpi -mpiinc=/usr/local/packages/openmpi/1.6_gcc-4.7-tm/include -mpilib=/usr/local/packages/openmpi/1.6_gcc-4.7-tm/lib
 -mpi -mpiinc=/usr/local/packages/openmpi/1.6_gcc-4.7-tm/include -mpilib=/usr/local/packages/openmpi/1.6_gcc-4.7-tm/lib -useropt=-g#-O0 -fortran=gfortran
 -mpi -mpiinc=/usr/local/packages/openmpi/1.6_gcc-4.7-tm/include -mpilib=/usr/local/packages/openmpi/1.6_gcc-4.7-tm/lib -useropt=-g#-O0 -fortran=gfortran -pdt=/home/users/khuck/pdtoolkit-3.20
 -mpi -mpiinc=/usr/local/packages/openmpi/1.6_gcc-4.7-tm/include -mpilib=/usr/local/packages/openmpi/1.6_gcc-4.7-tm/lib -useropt=-g#-O0 -fortran=gfortran -pdt=/usr/local/packages/pdtoolkit-3.20
 -cc=icc -c++=icpc -bfd=download -ompt=download -openmp
 -openmp -bfd=download
 -cc=icc -c++=icpc -bfd=download -ompt=download -openmp
 -mpi -mpiinc=/usr/local/packages/openmpi/1.6_gcc-4.7-tm/include -mpilib=/usr/local/packages/openmpi/1.6_gcc-4.7-tm/lib -useropt=-g#-O0 -fortran=gfortran -pdt=/usr/local/packages/pdtoolkit-3.20

 -cc=icc -c++=icpc -bfd=download -ompt=download -openmp -ompt
 -cc=icc -c++=icpc -bfd=download -ompt=download -openmp -ompt -pdt=/home/users/khuck/install/pdtoolkit-3.20
 -cc=icc -c++=icpc -bfd=download -ompt=download -openmp -ompt -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt=/home/users/khuck/install/pdtoolkit-3.20
 -cc=icc -c++=icpc -ompt=download -openmp -ompt -pdt=/home/users/khuck/install/pdtoolkit-3.20
 -openmp
 -cc=icc -c++=icpc -ompt=download -openmp -ompt -pdt=/home/users/khuck/install/pdtoolkit-3.20
 -cc=icc -c++=icpc -bfd=download -ompt=download -openmp -ompt -pdt=/home/users/khuck/install/pdtoolkit-3.20
 -cc=icc -c++=icpc -fortran=intel -bfd=download -ompt=download -openmp -ompt -pdt=/home/users/khuck/install/pdtoolkit-3.20
 -unwind=download -cc=icc -c++=icpc -fortran=intel -bfd=download -ompt=download -openmp -ompt -pdt=/home/users/khuck/install/pdtoolkit-3.20
 -cc=mpicc -c++=mpiCC -fortran=intel -unwind=download -bfd=download -ompt=download -openmp -ompt -pdt=/home/users/khuck/install/pdtoolkit-3.20 -mpi
 -cc=mpicc -c++=mpicxx -fortran=intel -unwind=download -bfd=download -ompt=download -openmp -ompt -pdt=/home/users/khuck/install/pdtoolkit-3.20 -mpi
 -c++=icpc -cc=icc -fortran=intel -openmp -arch=mic_linux -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++
 -c++=icpc -cc=icc -fortran=intel -openmp -arch=mic_linux -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -ompt=download -bfd=download -unwind=download -iowrapper

 -openmp
 -cc=icc -c++=icpc -fortran=intel -bfd=download -openmp
 -bfd=download
 -cc=icc -c++=icpc -fortran=intel -bfd=download -openmp
 -cc=icc -c++=icpc -fortran=intel -bfd=download -openmp -ompt
 -cc=icc -c++=icpc -fortran=intel -bfd=download -openmp -ompt=download
 -cc=icc -c++=icpc -fortran=intel -bfd=download -openmp -ompt=download -useropt=-g#-O0
 -ompt=download -c++=icpc -cc=icc -fortran=intel -mpi
 -ompt=download -c++=icpc -cc=icc -fortran=intel -mpi -mpiinc=/usr/local/packages/openmpi/1.7_intel-14-tm/include -mpilib=/usr/local/packages/openmpi/1.7_intel-14-tm/lib -pdt=/usr/local/packages/pdtoolkit-3.20 -papi=/usr/local/packages/papi/5.0.1 -bfd=download -iowrapper -unwind=download
 -bfd=download -unwind=download -cupti=/usr/local/packages/cuda/6.5
 -bfd=download -unwind=download -cuda=/usr/local/packages/cuda/6.5
 -bfd=download -unwind=download -cuda=/usr/local/packages/cuda/5.0
 -c++=icpc -cc=icc -fortran=intel -openmp -arch=mic_linux -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -ompt=download -bfd=download -unwind=download -iowrapper
 ./configure -fortran=gfortran -bfd=download -mpi -pthread -useropt=-g#-O0
 -fortran=gfortran -bfd=download -mpi -pthread -useropt=-g#-O0
 -c++=icpc -cc=icc -fortran=intel -openmp -arch=mic_linux -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -ompt=download -bfd=download -unwind=download -iowrapper

 --help
 -python
 -pthread -bfd=download -unwind=download
 -cc=icc -c++=icpc -fortran=intel -bfd=download -openmp -ompt=download
 -pdt=/usr/local/packages/pdtoolkit-3.20 -pdt_c++=g++ -cc=orcc -c++=orCC -fortran=open64 -openmp -bfd=download -unwind=download
 -openmp-bfd=download
 -bfd=download -openmp -ompt=download
 -bfd=download -openmp -unwind=download

 -cc=icc -c++=icpc -fortran=intel -bfd=download -openmp -ompt=download
 -pdt=/usr/local/packages/pdtoolkit-3.20 -pdt_c++=g++ -cc=orcc -c++=orCC -fortran=open64 -openmp -bfd=download -unwind=download
 -cc=mpiicc -c++=mpiicpc -iowrapper -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=gcc -mpi -openmp -opari -mpiinc=/usr/local/packages/openmpi/1.7_intel-14-tm/include -mpilib=/usr/local/packages/openmpi/1.7_intel-14-tm/lib
 -cc=mpicc -c++=mpicxx -fortran=intel -iowrapper -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=gcc -mpi -openmp -opari -mpiinc=/usr/local/packages/openmpi/1.7_intel-14-tm/include -mpilib=/usr/local/packages/openmpi/1.7_intel-14-tm/lib
 -cc=mpicc -c++=mpicxx -fortran=intel -iowrapper -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=gcc -mpi -mpiinc=/usr/local/packages/openmpi/1.7_intel-14-tm/include -mpilib=/usr/local/packages/openmpi/1.7_intel-14-tm/lib
 -cc=mpicc -c++=mpicxx -fortran=intel -iowrapper -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -mpi -mpiinc=/usr/local/packages/openmpi/1.7_intel-14-tm/include -mpilib=/usr/local/packages/openmpi/1.7_intel-14-tm/lib
 -cc=mpiicc -c++=mpiicpc -fortran=intel -iowrapper -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -mpi
 -cc=mpicc -c++=mpicxx -fortran=intel -iowrapper -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -mpi
 -cc=mpicc -c++=mpicxx -fortran=intel -iowrapper -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -mpi -openmp -opari
 -cc=mpiicc -c++=mpiicpc -fortran=intel -iowrapper -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -mpi -openmp -opari
 -cc=icc -c++=icpc -fortran=intel -iowrapper -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -mpi -openmp -opari -mpiinc=-I/packages/intel/impi/4.1.3.045/intel64/include -mpilib=-L/packages/intel/impi/4.1.3.045/intel64/lib -mpilibrary=\ -Xlinker\ --enable-new-dtags\ -Xlinker\ -rpath\ -Xlinker\ /packages/intel/impi/4.1.3.045/intel64/lib\ -Xlinker\ -rpath\ -Xlinker\ /opt/intel/mpi-rt/4.1\ -lmpigf\ -lmpi\ -lmpigi\ -ldl\ -lrt\ -lpthread
 -cc=icc -c++=icpc -fortran=intel -iowrapper -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -mpi -openmp -opari -mpiinc=/packages/intel/impi/4.1.3.045/intel64/include -mpilib=/packages/intel/impi/4.1.3.045/intel64/lib -mpilibrary=\ -Xlinker\ --enable-new-dtags\ -Xlinker\ -rpath\ -Xlinker\ /packages/intel/impi/4.1.3.045/intel64/lib\ -Xlinker\ -rpath\ -Xlinker\ /opt/intel/mpi-rt/4.1\ -lmpigf\ -lmpi\ -lmpigi\ -ldl\ -lrt\ -lpthread
 -h
 -cc=icc -c++=icpc -fortran=intel -iowrapper -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -mpi -openmp -opari -mpiinc=/packages/intel/impi/4.1.3.045/intel64/include -mpilib=/packages/intel/impi/4.1.3.045/intel64/lib -mpilibrary=\ -Xlinker\ --enable-new-dtags\ -Xlinker\ -rpath\ -Xlinker\ /packages/intel/impi/4.1.3.045/intel64/lib\ -Xlinker\ -rpath\ -Xlinker\ /opt/intel/mpi-rt/4.1\ -lmpigf\ -lmpi\ -lmpigi\ -ldl\ -lrt\ -lpthread -useropt=-DTAU_PID_AS_NODE
 -cc=icc -c++=icpc -fortran=intel -bfd=download -openmp -ompt=download
 -cc=pgcc -c++=pgCC -fortran=pgi -mpi -mpiinc=/usr/local/packages/openmpi/1.7.5-pgi-13.10-tm/include -mpilib=/usr/local/packages/openmpi/1.7.5-pgi-13.10-tm/lib
 -cc=mpicc -c++=mpiCC -fortran=pgi -mpi
 -cc=pgcc -c++=pgCC -fortran=pgi -mpi -mpiinc=/usr/local/packages/openmpi/1.7.5-pgi-13.10-tm/include -mpilib=/usr/local/packages/openmpi/1.7.5-pgi-13.10-tm/lib
 -cc=pgcc -c++=pgCC -fortran=pgi -mpi -mpiinc=/usr/local/packages/openmpi/1.7.5-pgi-13.10-tm/include -mpilib=/usr/local/packages/openmpi/1.7.5-pgi-13.10-tm/lib -pthread -pdt=/home/users/khuck/install/pdtoolkit-3.20
 -cc=pgcc -c++=pgCC -fortran=pgi -mpi -mpiinc=/usr/local/packages/openmpi/1.7.5-pgi-13.10-tm/include -mpilib=/usr/local/packages/openmpi/1.7.5-pgi-13.10-tm/lib -pthread -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++
 -cc=pgcc -c++=pgCC -fortran=pgi -mpi -mpiinc=/usr/local/packages/openmpi/1.7.5-pgi-13.10-tm/include -mpilib=/usr/local/packages/openmpi/1.7.5-pgi-13.10-tm/lib -pthread -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -iowrapper
 -cc=mpicc -c++=mpicxx -fortran=pgi -mpi -pthread -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -iowrapper
 -cc=mpicc -c++=mpicxx -fortran=mpif90 -mpi -pthread -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -iowrapper
 -cc=mpicc -c++=mpicxx -mpi -pthread -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -iowrapper
 -cc=mpicc -c++=mpicxx -fortran=pgi -mpi -pthread -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -iowrapper
 -pdt_c++=g++ -mpi -c++=mpiicpc -cc=mpiicc -fortran=mpiifort -pdt=/usr/local/packages/pdtoolkit-3.20 -bfd=download -iowrapper -unwind=download -ompt=download
 -pdt_c++=g++ -mpi -c++=mpiicpc -cc=mpiicc -fortran=mpiifort -pdt=/usr/local/packages/pdtoolkit-3.20 -bfd=download -iowrapper -unwind=download -ompt=download -arch=mic
 -cc=icc -c++=icpc -fortran=intel -openmp -ompt=download
 -cc=icc -c++=icpc -fortran=intel -openmp -ompt=download -bfd=download
 -cc=icc -c++=icpc -fortran=intel -openmp -ompt=download -bfd=download -arch=mic_linux
 -cc=icc -c++=icpc -fortran=intel -openmp -ompt=download -bfd=download
 -cc=icc -c++=icpc -fortran=intel -openmp -ompt=download -bfd=download -arch=mic_linux
 --help
 -bfd=download -unwind=download -cuda=/usr/local/packages/cuda/6.5
 -bfd=download -unwind=download -cuda=/usr/local/packages/cuda/7.0
 -pthread -bfd
 -pthread -bfd=download
 -pdt=/usr/local/packages/pdtoolkit-3.20 -bfd=download -mpi
 -pdt=/usr/local/packages//pdtoolkit-3.20 -c++=mpicxx -cc=mpicc -fortran=mpif90 -bfd=download -mpi -iowrapper -unwind=download
 -pdt=/usr/local/packages//pdtoolkit-3.20 -c++=mpicxx -cc=mpicc -fortran=mpif90 -bfd=download -mpi -iowrapper -unwind=download -useropt=-g#-O0
 -pdt=/usr/local/packages//pdtoolkit-3.20 -c++=mpicxx -cc=mpicc -fortran=mpif90 -mpi -iowrapper -unwind=download -useropt=-g#-O0
 -pdt=/usr/local/packages//pdtoolkit-3.20 -c++=mpicxx -cc=mpicc -fortran=mpif90 -mpi -iowrapper -unwind=download -useropt=-g#-O0 -bfd=download
 -pdt=/usr/local/packages//pdtoolkit-3.20 -c++=mpicxx -cc=mpicc -fortran=mpif90 -mpi -iowrapper -unwind=download -useropt=-g#-O0 -bfd=download -pthread
 -pdt=/usr/local/packages//pdtoolkit-3.20 -c++=mpicxx -cc=mpicc -fortran=mpif90 -mpi -iowrapper -unwind=download -useropt=-g#-O0 -pthread
 -pdt=/usr/local/packages//pdtoolkit-3.20 -c++=mpicxx -cc=mpicc -fortran=mpif90 -mpi -iowrapper -unwind=download -useropt=-g#-O0 -bfd=download -pthread
 -pdt=/usr/local/packages//pdtoolkit-3.20 -c++=icpc -cc=icc -fortran=intel -iowrapper -unwind=download -useropt=-g#-O0 -bfd=download
 -mpi -pdt=/usr/local/packages//pdtoolkit-3.20 -c++=icpc -cc=icc -fortran=intel -iowrapper -unwind=download -useropt=-g#-O0 -bfd=download
 -pdt=/usr/local/packages//pdtoolkit-3.20 -c++=icpc -cc=icc -fortran=intel -iowrapper -unwind=download -useropt=-g#-O0 -bfd=download
 -pthread -bfd=download -unwind=download
 -pthread -bfd=download -unwind=download -useropt=-O2#-DTAU_MAX_THREADS=65536
 -pthread -bfd=download -unwind=download -useropt=-O2#-DTAU_MAX_THREADS=1024
 -pthread -bfd=download -unwind=download -useropt=-g#-O0#-DTAU_MAX_THREADS=1024
 -pthread -bfd=download -unwind=download -useropt=-O2#-DTAU_MAX_THREADS=65536
 -pthread -bfd=download -unwind=download -useropt=-g#-O2#-DTAU_MAX_THREADS=65536
 -apex
 -apex=forc
 -apex=force
 -pthread -bfd=download -unwind=download
 -pthread -bfd=download -unwind=download -mpi
 -openmp -ompt=/home/users/khuck/src/LLVM-openmp/runtime/build
 -ompt=download
 -ompt=download -cc=icc -c++=icpc -fortran=intel
 -ompt=download
 -openmp -ompt=download
 -openmp -ompt=/home/users/khuck/src/LLVM-openmp/runtime/build
 -openmp -ompt
 -openmp -ompt=download
 -openmp -ompt=/home/users/khuck/src/LLVM-openmp/runtime/build
 -openmp -ompt=download
 -openmp -ompt=/home/users/khuck/src/LLVM-openmp/runtime/build
 -ompt=download
 -openmp -ompt=/home/users/khuck/src/LLVM-openmp-latest/runtime/build
 -ompt=download
 -ompt=download -cc=icc -c++=icpc -fortran=intel
 -ompt=download
 -ompt=download -c=clang -c++=Clang
 -ompt=download -c=clang -c++=clang++
 -ompt=download -cc=clang -c++=clang++

 -apex
 -apex -boost=/home/users/khuck/install/boost-1.58
 -apex -boost=/home/users/khuck/install/boost-1.58 -bfd
 -apex -boost=/home/users/khuck/install/boost-1.58
 -apex -boost=/home/users/khuck/install/boost-1.58-intel -cc=icc =c++=icpc
 -apex -boost=/home/users/khuck/install/boost-1.58-intel -cc=icc -c++=icpc
 -apex -boost=/home/users/khuck/install/boost-1.58
 -apex -boost=/home/users/khuck/install/boost-1.58-intel -cc=icc -c++=icpc -arch=mic_linux
 -apex -boost=/home/users/khuck/install/boost-1.55-intel -cc=icc -c++=icpc -arch=mic_linux
 -apex -boost=/home/users/khuck/install/mic/boost/1.58.0 -cc=icc -c++=icpc -arch=mic_linux
 -apex -boost=/home/users/khuck/install/boost-1.58
 -apex -boost=/home/users/khuck/install/boost-1.58 -pthread
 -apex -boost=/home/users/khuck/install/boost-1.58 -openmp
 -apex -boost=/home/users/khuck/install/boost-1.58 -openmp -ompt=download
 -apex -boost=/home/users/khuck/install/boost-1.58 -openmp
 -apex -boost=/home/users/khuck/install/boost-1.58 -openmp -ompt=download
 -pthread
 -pthread -prefix=/home/users/khuck/install/tau2-hpx
 -openmp -ompt=download
 -useropt=-O0#-g -openmp -ompt=download
 -ompt=download -cc=icc -c++=icpc -fortran=intel
 -bfd=download
 -bfd=/usr

 -bfd=download -unwind=download -arch=ibm64linux
 -c++=mpiicpc -cc=mpiicc -fortran=mpiifort -pdt=/usr/local/packages/pdtoolkit-3.21 -unwind=download -bfd=download -mpi -papi=/usr/local/packages/papi/papi-mic/5.3.0 -pdt_c++=g++ -tag=intel15-3_1_16 -openmp -ompt=download -arch=mic_linux
 -c++=icpc -cc=icc -fortran=intel -pdt=/usr/local/packages/pdtoolkit-3.21 -unwind=download -bfd=download -mpi -papi=/usr/local/packages/papi/papi-mic/5.3.0 -pdt_c++=g++ -tag=intel15-3_1_16 -openmp -ompt=download -arch=mic_linux
 -cc=icc -c++=icpc -fortran=intel -openmp -ompt=download -bfd=download -arch=mic_linux
 -cc=icc -c++=icpc -fortran=intel -openmp -ompt=download -bfd=download -arch=mic_linux -pdt=/usr/local/packages/pdtoolkit-3.21 -pdt_c++=g++
 -cc=icc -c++=icpc -fortran=intel -openmp -bfd=download -arch=mic_linux -pdt=/usr/local/packages/pdtoolkit-3.21 -pdt_c++=g++
 -cc=icc -c++=icpc -fortran=intel -bfd=download -arch=mic_linux -pdt=/usr/local/packages/pdtoolkit-3.21 -pdt_c++=g++
 -bfd=download -unwind=download -pdt=/usr/local/packages/pdtoolkit-3.21
 -useropt=-g#-O0 -bfd=download -unwind=download -pdt=/usr/local/packages/pdtoolkit-3.21
 -useropt=-g#-O2 -bfd=download -unwind=download -pdt=/usr/local/packages/pdtoolkit
 -c++=pgc++ -cc=pgcc -fortran=pgi -pdt=/usr/local/packages//pdtoolkit -pdt_c++=g++ -tag=pgi16
 -apex -openmp -ompt=download
 -apex -pthread
 -apex -openmp -ompt
 -apex -openmp -ompt=download
 -apex -openmp
 -apex -openmp -ompt
 -apex -openmp -ompt=download
 -pthread -apex
 -apex -openmp -ompt=download
 -tbb -bfd=download -unwind=download -cc=icc -c++=icpc -fortran=intel
 -pthread -apex
 -apex -openmp -ompt=download
 -openmp -ompt=download -bfd=download -cc=gcc -c++=g++ -fortran=gfortran
 -openmp -ompt=download -bfd=download -cc=gcc -c++=g++ -fortran=gfortran -prefix=/usr/local/packages/tau/git_gcc-4.9
 --help
 -openmp -ompt=/usr/local/packages/LLVM-ompt -bfd=/usr/local/packages/binutils/2.25 -cc=gcc -c++=g++ -fortran=gfortran -prefix=/usr/local/packages/tau/git_gcc-4.9
 -openmp -ompt=/usr/local/packages/LLVM-ompt/power8_gcc-4.9.2 -bfd=/usr/local/packages/binutils/2.25 -cc=gcc -c++=g++ -fortran=gfortran -prefix=/usr/local/packages/tau/git_gcc-4.9
 -openmp -ompt=download
 -cc=icc -c++=icpc -fortran=intel -openmp -ompt=download
 -mpi -cc=icc -c++=icpc -fortran=intel -openmp -ompt=download
 -cc=icc -c++=icpc -fortran=intel -openmp -ompt=download
 -openmp -ompt=download
 -openmp -ompt=download -bfd=download
 -useropt=-g#-O2#-DTAU_MAX_THREADS=160 -openmp -ompt=download -bfd=download
 -openmp -ompt=download
 -arch=mic_linux -openmp -ompt=download -cc=icc -c++=icpc -fortran=intel -bfd=download
 -arch=mic_linux -openmp -ompt=download -cc=icc -c++=icpc -fortran=intel -bfd=download -pdt=/usr/local/packages/pdtoolkit/3.22
 -arch=mic_linux -openmp -ompt=download -cc=icc -c++=icpc -fortran=intel -bfd=download -pdt=/usr/local/packages/pdtoolkit/3.22 -pdt=/usr/local/packages/pdtoolkit-3.22
 -arch=mic_linux -openmp -ompt=download -cc=icc -c++=icpc -fortran=intel -bfd=download -pdt=/usr/local/packages/pdtoolkit-3.22 -pdt_c++=g++
 -useropt=-g#-O0 -arch=mic_linux -openmp -ompt=download -cc=icc -c++=icpc -fortran=intel -bfd=download -pdt=/usr/local/packages/pdtoolkit-3.22 -pdt_c++=g++ -unwind=download
 -arch=mic_linux -openmp -ompt=download -cc=icc -c++=icpc -fortran=intel -bfd=download -pdt=/usr/local/packages/pdtoolkit-3.22 -pdt_c++=g++ -unwind=download
 -arch=mic_linux -openmp -ompt=download -cc=icc -c++=icpc -fortran=intel -bfd=download -pdt=/usr/local/packages/pdtoolkit-3.22 -pdt_c++=g++ -unwind=download -useropt=-g#-O3
 -openmp -ompt=download -cc=icc -c++=icpc -fortran=intel -bfd=download -pdt=/usr/local/packages/pdtoolkit-3.22 -pdt_c++=g++ -unwind=download -useropt=-g#-O3
 -openmp -ompt=download -cc=icc -c++=icpc -fortran=intel -bfd=download -pdt=/usr/local/packages/pdtoolkit-3.22 -pdt_c++=g++ -unwind=download -useropt=-g#-O3 -arc=mic_linux
 -openmp -ompt=download -cc=icc -c++=icpc -fortran=intel -bfd=no -pdt=/usr/local/packages/pdtoolkit-3.22 -pdt_c++=g++ -unwind=download -useropt=-g#-O3
 -openmp -ompt=download -cc=icc -c++=icpc -fortran=intel -pdt=/usr/local/packages/pdtoolkit-3.22 -pdt_c++=g++ -unwind=download -useropt=-g#-O3
 -openmp -ompt=download -cc=icc -c++=icpc -fortran=intel -bfd=download -pdt=/usr/local/packages/pdtoolkit-3.22 -pdt_c++=g++ -unwind=download -useropt=-g#-O3
 -openmp -ompt=download -cc=icc -c++=icpc -fortran=intel -pdt=/usr/local/packages/pdtoolkit-3.22 -pdt_c++=g++ -unwind=download -useropt=-g#-O3
 -openmp -ompt=download -cc=icc -c++=icpc -fortran=intel -bfd=download -pdt=/usr/local/packages/pdtoolkit-3.22 -pdt_c++=g++ -unwind=download -useropt=-g#-O3
 -openmp -ompt=download -cc=icc -c++=icpc -fortran=intel -bfd=download -pdt=/usr/local/packages/pdtoolkit-3.22 -pdt_c++=g++ -unwind=download -useropt=-g#-O0
 -openmp -ompt=download -cc=icc -c++=icpc -fortran=intel -bfd=download -pdt=/usr/local/packages/pdtoolkit-3.22 -pdt_c++=g++ -unwind=download -useropt=-03
 -openmp -ompt=download -cc=icc -c++=icpc -fortran=intel -bfd=download -pdt=/usr/local/packages/pdtoolkit-3.22 -pdt_c++=g++ -unwind=download -useropt=-O3
 -openmp -bfd=download -pdt=/usr/local/packages/pdtoolkit-3.22 -pdt_c++=g++ -unwind=download -useropt=-O3
 -openmp -ompt=download -cc=icc -c++=icpc -fortran=intel -bfd=download -pdt=/usr/local/packages/pdtoolkit-3.22 -pdt_c++=g++ -unwind=download -useropt=-O3
 -openmp -ompt=download -cc=icc -c++=icpc -fortran=intel -bfd=download -pdt=/usr/local/packages/pdtoolkit-3.22 -pdt_c++=g++ -unwind=download -useropt=-g#-O3 -arc=mic_linux
 -openmp -ompt=download -cc=icc -c++=icpc -fortran=intel -bfd=download -pdt=/usr/local/packages/pdtoolkit-3.22 -pdt_c++=g++ -unwind=download -useropt=-g#-O3 -arch=mic_linux
 -cc=icc -c++=icpc -fortran=intel -useropt=-g#-O3
 -openmp -ompt=download -cc=icc -c++=icpc -fortran=intel -bfd=download -pdt=/usr/local/packages/pdtoolkit-3.22 -pdt_c++=g++ -unwind=download -useropt=-g#-O3 -arch=mic_linux
 -pdt=/usr/local/packages/pdtoolkit-3.22.1 -c++=icpc -cc=icc -fortran=ifort -unwind=download -bfd=download -ompt=download
 -cc=icc -c++=icpc -fortran=intel -binutils=download -libunwind=download -ompt=download
 -cc=icc -c++=icpc -fortran=intel -bfd=download -libunwind=download -ompt=download
 -cc=icc -c++=icpc -fortran=intel -bfd=download -unwind=download -ompt=download
 -pdt=/usr/local/packages/pdtoolkit-3.22 -pdt_c++=g++ -cc=icc -c++=icpc -fortran=intel -bfd=download -unwind=download -ompt=download
 -useropt=-g#-DTAU_MAX_THREADS=272
 -useropt=-g#-DTAU_MAX_THREADS=272 -pdt=/usr/local/packages/pdtoolkit-3.22 -pdt_c++=g++ -cc=icc -c++=icpc -fortran=intel -bfd=download -unwind=download -ompt=download
 -useropt=-g#-DTAU_MAX_THREADS=272 -pdt=/usr/local/packages/pdtoolkit-3.22 -pdt_c++=g++ -papi=/home/users/khuck/install/papi/5.5.0-knl -cc=icc -c++=icpc -fortran=intel -bfd=download -unwind=download -ompt=download
 -useropt=-g#-DTAU_MAX_THREADS=272 -pdt=/home/users/khuck/install/pdtoolkit/3.22.1-knl -papi=/home/users/khuck/install/papi/5.5.0-knl -cc=icc -c++=icpc -fortran=intel -bfd=download -unwind=download -ompt=download
 -beacon=/home/users/khuck/install/BEACON/knl -useropt=-g#-DTAU_MAX_THREADS=272 -pdt=/home/users/khuck/install/pdtoolkit/3.22.1-knl -papi=/home/users/khuck/install/papi/5.5.0-knl -cc=icc -c++=icpc -fortran=intel -bfd=download -unwind=download -ompt=download
 -beacon=/home/users/khuck/install/BEACON/knl -useropt=-g#-DTAU_MAX_THREADS=272 -pdt=/home/users/khuck/install/pdtoolkit/3.22.1-knl -papi=/home/users/khuck/install/papi/git-knl -cc=icc -c++=icpc -fortran=intel -bfd=download -unwind=download -ompt=download
 -useropt=-g#-DTAU_MAX_THREADS=272 -pdt=/home/users/khuck/install/pdtoolkit/3.22.1-knl -papi=/home/users/khuck/install/papi/git-knl -cc=icc -c++=icpc -fortran=intel -bfd=download -unwind=download -ompt=download
 -useropt=-g#-DTAU_MAX_THREADS=272 -pdt=/home/users/khuck/install/pdtoolkit/3.22.1-knl -papi=/home/users/khuck/install/papi/git-knl -cc=icc -c++=icpc -fortran=intel -bfd=download -unwind=download
 -useropt=-g#-DTAU_MAX_THREADS=272 -pdt=/home/users/khuck/install/pdtoolkit/3.22.1-knl -papi=/home/users/khuck/install/papi/git-knl -cc=icc -c++=icpc -fortran=intel -bfd=download -unwind=download -mpi
 -pthread
 -mpi -pthread
 -otf2=/usr/local/packages/otf2-1.2.1 -mpi -pthread
 -otf=/usr/local/packages/otf2-1.2.1 -mpi -pthread
 -otf=/usr/local/packages/otf2-2.0 -mpi -pthread
 -otf=/usr/local/packages/otf2-1.2.1 -mpi -pthread
 -pthread
 -cc=icc -c++=icpc -fortran=intel -pthread
 -cc=icc -c++=icpc -fortran=intel -pthread -useropt=-g#-DTAU_MAX_THREADS=272#-O2
 -pdt=/usr/local/packages/pdtoolkit-3.23/ -ompt=download -c++=icpc -cc=icc -fortran=intel -bfd=download -iowrapper -unwind=download
 -pdt=/usr/local/packages/pdtoolkit-3.23/ -ompt=download -c++=icpc -cc=icc -fortran=intel -bfd=download -iowrapper
 -ompt=download -bfd=download -cc=icc -c++=icpc
 -bfd=download -unwind=download -cc=icc -c++=icpc -fortran=intel -pthread -useropt=-g#-DTAU_MAX_THREADS=272#-O2
 -bfd=download -unwind=download -cc=icc -c++=icpc -fortran=intel -pthread -useropt=-g#-DTAU_MAX_THREADS=272#-O2#-march=native#-Ofast
 -bfd=download -unwind=download -cc=icc -c++=icpc -fortran=intel -pthread -useropt=-g#-DTAU_MAX_THREADS=272#-march=native#-Ofast
 -bfd=download -unwind=download -cc=icc -c++=icpc -fortran=intel -pthread -useropt=-g#-DTAU_MAX_THREADS=272#-march=native#-Og
 -bfd=download -unwind=download -cc=icc -c++=icpc -fortran=intel -pthread -useropt=-g#-DTAU_MAX_THREADS=272#-march=native#-Ofast
 -unwind=download -cc=icc -c++=icpc -fortran=intel -pthread -useropt=-g#-DTAU_MAX_THREADS=272#-march=native#-Ofast
 -bfd=download -unwind=download -useropt=-g#-DTAU_MAX_THREADS=272#-march=native#-Ofast
 -bfd=download -unwind=download
 -bfd=download -unwind=download -cc=icc -c++=icpc -fortran=intel -pthread -useropt=-g#-DTAU_MAX_THREADS=272#-march=native#-Ofast
 -bfd=/usr -unwind=download -cc=icc -c++=icpc -fortran=intel -pthread -useropt=-g#-DTAU_MAX_THREADS=272#-march=native#-Ofast
 -bfd=/usr -unwind=download -pthread
 -unwind=download -pthread
 -bfd=download
 -bfd=download -unwind=download -pthread
 -mpi -pthread -sos=/home/users/khuck/src/sos_flow/build-linux
 -mpi -pthread -sos=/home/users/khuck/src/sos_flow/build-linux -adios=/usr/local/packages/adios/git-gcc/4.9
 -mpi -pthread -sos=/home/users/khuck/src/sos_flow/build-linux -adios=/usr/local/packages/adios/git-gcc/4.9 -adios=/usr/local/packages/adios/git-gcc-4.9

 -mpi -ompt=download -bfd=download
 -ompt=download -bfd=download
 -useropt=-g#-Og -ompt=download -bfd=download
 -mpi -pthread -sos=/home/users/khuck/src/sos_flow/build-linux -adios=/usr/local/packages/adios/git-gcc/4.9 -adios=/usr/local/packages/adios/git-gcc-4.9
 -mpi -pthread -sos=/home/users/khuck/src/sos_flow/build-linux -adios=/usr/local/packages/adios/git-gcc-4.9
 -useropt=-g#-Og -ompt=download -bfd=download
 -bfd=download -unwind=download -pthread
 -mpi -pthread -sos=/home/users/khuck/src/sos_flow/build-linux -adios=/usr/local/packages/adios/git-gcc-4.9
 -bfd=download
 -ompt=download -bfd=download -cc=icc -c++=icpc
 -ompt=download -bfd=download
 -ompt=download -bfd=download -useropt=-g#-O0
 -ompt=download -bfd=download -cc=icc -c++=icpc
 -ompt=download -bfd=download -cc=icc -c++=icpc -useropt=-O3#-xHost
 -mpi -pthread -sos=/home/users/khuck/src/sos_flow/build-linux -adios=/usr/local/packages/adios/git-gcc-4.9
 -pthread -mpi
 -pthread
 -mpi -pthread -sos=/home/users/khuck/src/sos_flow/build-linux -adios=/usr/local/packages/adios/git-gcc-4.9
 -pthread
 -pthread -bfd=download
 -mpi -pthread -sos=/home/users/khuck/src/sos_flow/build-linux -adios=/usr/local/packages/adios/git-gcc-4.9
 -pthread
 -pthread -bfd=download -unwind=download
 -bfd=download -unwind=download -ompt=download
 -mpi -pthread -sos=/home/users/khuck/src/sos_flow/build-linux -adios=/usr/local/packages/adios/git-gcc-4.9
 -pthread
 -pthread -mpi
 -pthread -mpi -bfd=download
 -pthread -bfd=/home/users/khuck/install/binutils-2.25-knl-gcc-6.1
 -pthread -bfd=download -unwind=download
 -mpi -pthread -sos=/home/users/khuck/src/sos_flow/build-linux -adios=/usr/local/packages/adios/git-gcc-4.9
 -iowrapper -DISABLE_MEMORY_MANAGER -mpi
 -bfd=download -iowrapper -DISABLE_MEMORY_MANAGER -mpi
 -c++=mpicxx -cc=mpicc -fortran=mpif90 -mpi -ompt=download -bfd=download -unwind=download -pdt=/usr/local/packages/pdtoolkit-3.24 -opencl=/usr/

 -pdt=/usr/local/packages/pdtoolkit/2.24 -bfd=download -unwind=download -pthread
 -pdt=/usr/local/packages/pdtoolkit-3.24 -bfd=download -unwind=download -pthread
 -pdt=/usr/local/packages/pdtoolkit-3.24 -bfd=download -unwind=download -pthread -mpi -adios=/home/users/khuck/src/ADIOS/x86_64.linux/adios
 -ompt=/home/users/khuck/src/LLVM-openmp/build-gcc-Debug -bfd=download -unwind=download
 -ompt=/home/users/khuck/src/LLVM-openmp/build-gcc-Release -bfd=download -unwind=download
 -PROFILEPARAM -ompt=/home/users/khuck/src/LLVM-openmp/build-gcc-Release -bfd=download -unwind=download
 -pthread -bfd=download -unwind=download
 -openmp -bfd=download -unwind=download
 -pthread -bfd=download -unwind=download
 -openmp -bfd=download -unwind=download
 -openmp -bfd=download -unwind=download -ompt=download
 -pthread -bfd=download -unwind=download
 -openmp -bfd=download -unwind=download
 -openmp -bfd=download -unwind=download -ompt=download
 -cc=icc -c++=icpc -pthread -bfd=download -unwind=download
 -cc=icc -c++=icpc -openmp -bfd=download -unwind=download
 -cc=icc -c++=icpc -openmp -bfd=download -unwind=download -ompt=download
 -cc=icc -c++=icpc -pthread -bfd=download -unwind=download
 -useropt=-DTAU_MAX_THREADS=272#-O2 -cc=icc -c++=icpc -pthread -bfd=download -unwind=download
 -useropt=-DTAU_MAX_THREADS=272#-O2 -cc=icc -c++=icpc -pthread -bfd=download -unwind=download -mpi
 -pdt=/home/users/khuck/src/tau2/bootstrap_install/pdt/3.25 -prefix=/home/users/khuck/src/tau2/bootstrap_install/tau/2.27 -iowrapper -bfd=download -otf=download -unwind=download -python -pythoninc=/packages/python/3.6.0/include -pythonlib=/packages/python/3.6.0/lib -papi=/usr/local/papi/5.5.0 -cuda=/usr/local/cuda-8.0 -cupti=/usr/local/cuda-8.0/extras/CUPTI -mpi -pthread
 -pdt=/home/users/khuck/src/tau2/bootstrap_install/pdt/3.25 -prefix=/home/users/khuck/src/tau2/bootstrap_install/tau/2.27 -iowrapper -bfd=download -otf=download -unwind=download -python -pythoninc=/packages/python/3.6.0/include -pythonlib=/packages/python/3.6.0/lib -papi=/usr/local/packages/papi/5.5.1 -cuda=/usr/local/cuda-8.0 -cupti=/usr/local/cuda-8.0/extras/CUPTI -mpi -pthread
 -pdt=/home/users/khuck/src/tau2/bootstrap_install/pdt/3.25 -prefix=/home/users/khuck/src/tau2/bootstrap_install/tau/2.27 -iowrapper -bfd=download -otf=download -unwind=download -python -pythoninc=/packages/python/3.6.0/include -pythonlib=/packages/python/3.6.0/lib -papi=/usr/local/packages/papi/5.5.1 -mpi -pthread
 -pdt=/home/users/khuck/src/tau2/bootstrap_install/pdt/3.25 -prefix=/home/users/khuck/src/tau2/bootstrap_install/tau/2.27 -iowrapper -bfd=download -otf=download -unwind=download -python -pythoninc=/packages/python/3.6.0/include -pythonlib=/packages/python/3.6.0/lib -papi=/usr/local/packages/papi/5.5.1 -pthread
 -pdt=/home/users/khuck/src/tau2/bootstrap_install/pdt/3.25 -prefix=/home/users/khuck/src/tau2/bootstrap_install/tau/2.27 -iowrapper -bfd=download -otf=download -unwind=download -python -pythoninc=/packages/python/3.6.0/include/python3.6m -pythonlib=/packages/python/3.6.0/lib -papi=/usr/local/packages/papi/5.5.1 -pthread
 -pdt=/home/users/khuck/src/tau2/bootstrap_install/pdt/3.25 -prefix=/home/users/khuck/src/tau2/bootstrap_install/tau/2.27 -iowrapper -bfd=download -otf=download -unwind=download -python -pythoninc=/packages/python/3.6.0/include/python3.6m -pythonlib=/packages/python/3.6.0/lib -papi=/usr/local/packages/papi/5.5.1 -openmp -opari
 -iowrapper -bfd=download -otf=download -unwind=download -python -pythoninc=/packages/python/3.6.0/include/python3.6m -pythonlib=/packages/python/3.6.0/lib -pthread
 -python -pythoninc=/packages/python/3.6.0/include/python3.6m -pythonlib=/packages/python/3.6.0/lib -pthread
 -pdt=/home/users/khuck/src/tau2/bootstrap_install/pdt/3.25 -prefix=/home/users/khuck/src/tau2/bootstrap_install/tau/2.27 -iowrapper -bfd=download -otf=download -unwind=download -pthread
 -pdt=/home/users/khuck/src/tau2/bootstrap_install/pdt/3.25 -prefix=/home/users/khuck/src/tau2/bootstrap_install/tau/2.27 -iowrapper -bfd=download -otf=download -unwind=download -openmp -opari
 -pdt=/home/users/khuck/src/tau2/bootstrap_install/pdt/3.25 -prefix=/home/users/khuck/src/tau2/bootstrap_install/tau/2.27 -iowrapper -bfd=download -otf=download -unwind=download -pthread
 -pdt=/home/users/khuck/src/tau2/bootstrap_install/pdt/3.25 -prefix=/home/users/khuck/src/tau2/bootstrap_install/tau/2.27 -iowrapper -bfd=download -otf=download -unwind=download -openmp -opari
 -mpi -bfd=download -unwind=download -iowrapper
 -ompt=download-tr6 -openmp -bfd=download -unwind=download
 -ompt=download-tr6 -openmp -bfd=download -unwind=download -otf2=download
 -ompt=download-tr6 -openmp -bfd=download -unwind=download -otf2=/usr/local/packages/otf2/2.1-gcc-7.1
 -ompt=download-tr6 -openmp -bfd=download -unwind=download -otf=/usr/local/packages/otf2/2.1-gcc-7.1
 -cc=icc -c++=icpc -fortran=intel -ompt=download-tr6 -openmp -bfd=download -unwind=download -otf=/usr/local/packages/otf2/2.1
 -mpi -cc=icc -c++=icpc -fortran=intel -ompt=download-tr6 -openmp -bfd=download -unwind=download
 -cc=xlc -c++=xlC -fortran=ibm -openmp -ompt
 -iowrapper -bfd=download -unwind=download
 -iowrapper -bfd=download -unwind=download -mpi
 -pthread -iowrapper -bfd=download -unwind=download -mpi
 -pthread -iowrapper -bfd=download -unwind=download -mpi -pdt=/usr/local/packages/pdtoolkit-3.25
 -pthread -iowrapper -bfd=download -unwind=download -mpi -pdt=/home/users/khuck/pdtoolkit-3.25
 -pthread -iowrapper -bfd=download -unwind=download -mpi -pdt=/home/users/khuck/src/pdtoolkit-3.25
 -ompt=download_tr6
 -ompt=download-tr6
 -cc=xlc -c++=xlC -openmp -ompt -bfd=download
 -cc=xlc -c++=xlC -openmp -ompt=download-tr6 -bfd=download
 -pthread
 -pthread -bfd=download
 -pdt=/home/users/khuck/src/pdtoolkit-3.25
 -pthread -bfd=download -iowrapper
 -pthread -adios2=/home/users/khuck/src/adios2/install
 -mpi -pthread -adios2=/home/users/khuck/src/adios2/install -bfd=download
 -pthread -useropt=-O2#-g#-DTAU_MAX_THREADS=640
 -bfd=download
 -bfd=download -pthread -cuda=/sw/summitdev/cuda/9.0.69 -iowrapper -cc=pgcc -c++=pgc++ -fortran=pgi
 -bfd=download -pthread -cuda=/usr/local//cuda-9.0 -iowrapper -cc=pgcc -c++=pgc++ -fortran=pgi
 -mpi -bfd=download -pthread -cuda=/usr/local/cuda-9.0 -iowrapper -cc=pgcc -c++=pgc++ -fortran=pgi
 -pthread -bfd=download -otf=download
 -pdt=/home/users/khuck/src/tau2/bootstrap_install/pdt/3.25 -prefix=/home/users/khuck/src/tau2/bootstrap_install/tau/2.27 -iowrapper -bfd=download -otf=download -unwind=download -python -cuda=/usr/local/cuda-8.0 -cupti=/usr/local/cuda-8.0/extras/CUPTI -mpi -pthread
 -pdt=/home/users/khuck/src/tau2/bootstrap_install/pdt/3.25 -prefix=/home/users/khuck/src/tau2/bootstrap_install/tau/2.27 -bfd=download -otf=download -unwind=download -mpi -pthread
 -pthread -cuda=/packages/cuda/9.2 -bfd=download
 -pthread -cuda=/packages/cuda/9.2 -bfd=download -useropt=-O0#-g#-fsanitize=address
 -pthread -cuda=/packages/cuda/9.2 -bfd=download -useropt=-O0#-g#-fsanitize=address#-lasan
 -pthread -cuda=/packages/cuda/9.2 -bfd=download -useropt=-O0#-g#-fsanitize=address
 -pthread -cuda=/packages/cuda/9.2 -bfd=download -useropt=-O0#-g#-fsanitize=address -extrashlibopts=-fsanitize=address
 -pthread -cuda=/packages/cuda/9.2 -bfd=download -useropt=-O0#-g
 -setnode0 -pthread -cuda=/packages/cuda/9.2 -bfd=download -useropt=-O0#-g
 -pthread -cuda=/packages/cuda/9.2 -bfd=download -useropt=-O0#-g
 -pthread -cuda=/packages/cuda/9.2 -bfd=download -ompt=download
 -cuda=/packages/cuda/9.2 -bfd=download -ompt=download
 -cuda=/packages/cuda/9.2 -bfd=download -ompt=download-tr6
 -otf=download -cuda=/packages/cuda/9.2 -bfd=download -ompt=download-tr6
 -mpi -pthread -adios2=/home/users/khuck/src/adios2/install -bfd=download
 -pthread -bfd=download -unwind=download -mpi -darshan=/usr/local/packages/darshan/
 -pthread -bfd=download -unwind=download -mpi -darshan=/usr/local/packages/darshan/3.1.6-openmpi-2.1_gcc-7.3
 -cuda=/packages/cuda/9.2/bin -pthread -bfd=download -unwind=download
 -cuda=/packages/cuda/9.2 -pthread -bfd=download -unwind=download
 -useropt=-O0#-g -cuda=/packages/cuda/9.2 -pthread -bfd=download -unwind=download
 -useropt=-Og#-g -cuda=/packages/cuda/9.2 -pthread -bfd=download -unwind=download
 -cuda=/packages/cuda/9.2 -pthread -bfd=download -unwind=download
 -cuda=/packages/cuda/9.2 -bfd=download -unwind=download
 -cuda=/packages/cuda/9.2 -bfd=download -unwind=download -pthread
 -cuda=/packages/cuda/8.0 -bfd=download -unwind=download -pthread
 -cuda=/packages/cuda/9.2 -bfd=download -unwind=download -pthread
 -cuda=/packages/cuda/9.2 -bfd=download -unwind=download
 -cuda=/packages/cuda/9.2 -bfd=download -unwind=download -pthread
 -bfd=download -unwind=download
 -cuda=/packages/cuda/9.2 -bfd=download -unwind=download -pthread
 -mpi -pthread -sos=/home/users/khuck/src/sos_flow/build-linux
 -mpi -pthread -sos=/home/users/khuck/src/sos_flow/build
 -mpi -pthread -sos=/home/users/khuck/src/sos_flow/build -bfd=download
 -pdt=/home/users/khuck/src/tau2/bootstrap_install/pdt/3.25 -mpi -pthread -sos=/home/users/khuck/src/sos_flow/build -bfd=download
 -pdt=/home/users/khuck/src/tau2/bootstrap_install/pdt/3.25 -pdt=/home/users/khuck/src/tau2/bootstrap_install/pdt/3.25 -mpi -pthread -sos=/home/users/khuck/src/sos_flow/build -bfd=download
 -pdt=/home/users/khuck/src/tau2/bootstrap_install/pdt/3.25 -mpi -pthread -sos=/home/users/khuck/src/sos_flow/build -bfd=download
 -otf=download -cuda=/packages/cuda/9.2 -bfd=download -unwind=download -pthread
 -useropt=-O0#-g -otf=download -cuda=/packages/cuda/9.2 -bfd=download -unwind=download -pthread
 -otf=download -cuda=/packages/cuda/9.2 -bfd=download -unwind=download -pthread
 -otf=download -cuda=/usr/local/cuda-9.2 -bfd=download -unwind=download -pthread
 -otf=download -cuda=/usr/local/cuda-9.2 -pthread -mpi
 -cuda=/usr/local/cuda-9.2 -pthread -mpi
 -bfd=download -unwind=download -otf2=download -cuda=/usr/local/cuda-9.2 -pthread
 -bfd=download -unwind=download -otf=download -cuda=/usr/local/cuda-9.2 -pthread
 -otf=download -cuda=/packages/cuda/9.2 -bfd=download -unwind=download -pthread
 -bfd=download -unwind=download -otf=download -cuda=/usr/local/cuda-9.2 -pthread
 -otf=download -cuda=/packages/cuda/9.2 -bfd=download -unwind=download -pthread
 -bfd=download -unwind=download -pthread
 -bfd=/home/users/khuck/install/binutils-2.31-gcc-7.1 -unwind=download -pthread
 -bfd=download -unwind=download -pthread
 -mpi -cc=clang -c++=clang++ -pthread
 -pthread -bfd=download -cc=clang -c++=clang++
 -otf=download -cuda=/packages/cuda/9.2 -bfd=download -unwind=download -pthread
 -pthread -bfd=download -cc=clang -c++=clang++
 -cc=clang -c++=clang++ -bfd=download -unwind=download -otf=download -pthread
 -mpi -bfd=download -unwind=download -otf=download -pthread -adios2=/home/users/khuck/src/adios2/adios2_greg/build
 -bfd=download -unwind=download -otf=download -pthread -cuda=/packages/cuda/9.2/bin
 -bfd=download -unwind=download -otf=download -pthread -cuda=/packages/cuda/9.2
 -mpi -bfd=download -unwind=download -otf=download -pthread -cuda=/packages/cuda/9.2
 -bfd=download -unwind=download -otf=download -pthread -cuda=/packages/cuda/9.2
 -papi=/packages/papi/5.6.0 -bfd=download -unwind=download -otf=download -pthread -cuda=/packages/cuda/9.2
 -bfd=download -unwind=download -otf=download -pthread
 -bfd=download -unwind=download -otf=download -pthread -cuda=/packages/cuda/9.2
 -bfd=download -unwind=download -otf=download -cuda=/packages/cuda/9.2
 -bfd=download -unwind=download -otf=download -prefix=/home/users/sramesh/MPI_T/TAU_INSTALLATION -mpi
 -bfd=download -unwind=download -otf=download -prefix=/home/users/khuck/install//TAU_INSTALLATION -mpi
 -bfd=download -unwind=download -otf=download -prefix=/home/users/khuck/install/TAU_INSTALLATION -mpi
 -bfd=download -unwind=download -otf=download -prefix=/home/users/khuck/install/TAU_INSTALLATION -mpi -useropt=-std=c++11#-g#-O2#-DTAU_OTF2_DEBUG
 -bfd=download -unwind=download -otf=download -prefix=/home/users/khuck/install/TAU_INSTALLATION -mpi -useropt=-std=c++11\ -g\ -DTAU_OTF2_DEBUG
 -bfd=download -cuda=/packages/cuda/8.0
 -bfd=download -cuda=/packages/cuda/8.0 -useropt=-g#-O2#-DTAU_DEBUG_CUPTI
 -bfd=download -cuda=/packages/cuda/9.2 -useropt=-g#-O2#-DTAU_DEBUG_CUPTI
 -bfd=download -pthreads -PROFILEPHASE
 -bfd=download -pthread -PROFILEPHASE
 -sos=/home/users/khuck/src/sos_flow/build -bfd=download -mpi -pthread
 -sos=/home/users/khuck/src/sos_flow/build -bfd=download -mpi -pthread -pdt=/usr/local/packages/pdtoolkit-3.25
 -pthread -bfd=download -adios=/storage/users/khuck/spack/opt/spack/linux-centos7-x86_64/gcc-8.1.0/adios2-2.3.1-uus4p5nehhabc3kc2np3ycwanw5m7occ -mpi
 -pthread -bfd=download -adios=/storage/users/khuck/spack/opt/spack/linux-centos7-x86_64/gcc-8.1.0/adios2-2.3.1-uus4p5nehhabc3kc2np3ycwanw5m7occ
 -pthread -bfd=download -adios=/home/users/khuck/src/ADIOS2/install_nompi
 -pthread -bfd=download -adios=/storage/users/khuck/spack/opt/spack/linux-centos7-x86_64/gcc-8.1.0/adios2-2.3.1-uus4p5nehhabc3kc2np3ycwanw5m7occ -mpi
 -pthread -bfd=download
 -pthread -bfd=download -ompt=download-tr6
 -pthread -bfd=download -ompt=download-tr6 -trackio
 -pthread -bfd=download -ompt=download-tr6 -io
 -pthread -bfd=download -ompt=download-tr6 -iowrapper
 -pthread -bfd=download -ompt=download-tr6 -iowrapper -unwind=download
 -pthread -bfd=download
 -pthread -bfd=download -papi=/home/users/khuck/src/papi-5.7.0/install
 -mpi -pthread -bfd=download
 -mpi -pthread -bfd=download -ompt=download-tr6
 -mpi -pthread -bfd=download -ompt=download-tr6 -PROFILEPHASE
 -mpi -pthread -bfd=download -ompt=download-tr6
 -pthread -bfd=download -mpi -adios=/home/users/khuck/src/ADIOS2/install
 -pthread -bfd=download -mpi -adios=/home/users/khuck/src/ADIOS2/install_mpi
 -pthread -bfd=download -mpi -adios=/home/users/khuck/src/ADIOS2/install_mpi -ompt=download
 -mpi -pthread -bfd=download -ompt=download-tr6
 -mpi -pthread -bfd=download
 -papi=/home/users/khuck/src/papi-5.7.0/install -pthread -bfd=download -mpi -adios=/home/users/khuck/src/ADIOS2/install_mpi
 -sos=/home/users/khuck/install/sos_flow -pthread -bfd=download -mpi
 -pthread -bfd=download -mpi
 -sos=/home/users/khuck/install/sos_flow -pthread -bfd=download -mpi
 -pthread -bfd=download -mpi
 -pthread -bfd=download -mpi -papi=/home/users/khuck/src/papi-5.7.0/install
 -pthread -bfd=download -mpi -adios=/home/users/khuck/src/ADIOS2/install_mpi
 -pthread -bfd=download -mpi -adios=/home/users/khuck/src/ADIOS2/install_mpi -papi=/home/users/khuck/src/papi-5.7.0/install
 -pthread -bfd=download -mpi -papi=/home/users/khuck/src/papi-5.7.0/install
 -pthread -bfd=download -mpi -papi=/home/users/khuck/src/papi-5.7.0/install
 -pthread -bfd=download -mpi -papi=/home/users/khuck/src/papi-5.7.0/install -cuda=/packages/cuda/9.2
 -pthread -bfd=download -mpi -papi=/home/users/khuck/src/papi-5.7.0/install
 -pthread -bfd=download -mpi -papi=/home/users/khuck/src/papi-5.7.0/install -useropt=-g#-O0
 -pthread -bfd=download -mpi -papi=/home/users/khuck/src/papi-5.7.0/install
 -pthread -bfd=download -mpi -papi=/packages/papi/5.7.0
 -pthread -bfd=download -mpi -papi=/packages/papi/5.7.0 -cuda=/packages/cuda/9.2
 -pthread -bfd=download -papi=/packages/papi/5.7.0 -cuda=/packages/cuda/9.2
 -pdt=/usr/local/packages/pdtoolkit-3.25 -pthread -bfd=download -papi=/packages/papi/5.7.0 -cuda=/packages/cuda/9.2
 -pdt=/usr/local/packages/pdtoolkit-3.25 -pthread -bfd=download -papi=/packages/papi/5.7.0
 -mpi -pdt=/usr/local/packages/pdtoolkit-3.25 -pthread -bfd=download -papi=/packages/papi/5.7.0
 -pthread -bfd=download -mpi -papi=/packages/papi/5.7.0
 -pthread -bfd=download -mpi
 -pthread -bfd=download -mpi -papi=/packages/papi/5.7.0
 -pthread -bfd=download -mpi -papi=/packages/papi/5.7.0 -cuda=/packages/cuda/9.2
 -pthread -bfd=download -papi=/packages/papi/5.7.0 -cuda=/packages/cuda/9.2
 -pthread -bfd=download -papi=/packages/papi/5.7.0
 -bfd=download -dwarf=download -cuda=/usr/local//cuda-10.1
 -pthread -bfd=download -dwarf=download -cuda=/usr/local//cuda-10.1
 -pthread -pthread -bfd=download -dwarf=download -cuda=/usr/local//cuda-10.1
 -pthread -bfd=download -mpi -papi=/packages/papi/5.7.0 -dwarf=download
 -pthread -bfd=download -mpi -papi=/packages/papi/5.7.0 -dwarf=download -adios=/home/users/khuck/src/ADIOS2/install_mpi
 -pthread -bfd=download -dwarf=download -cuda=/usr/local//cuda-9.2
 -pthread -bfd=download -dwarf=download -cuda=/usr/local//cuda-10.1
 -pthread -bfd=download -dwarf=download -cuda=/usr/local//cuda-9.2
 -bfd=download -dwarf=download -cuda=/usr/local//cuda-9.2

 -bfd=download -dwarf=download -cuda=/usr/local/cuda-10.1
 -bfd=download -dwarf=download -cuda=/packages/cuda/10.0/bin
 -bfd=download -dwarf=download -cuda=/packages/cuda/10.0
 -pthread -bfd=download -mpi -papi=/packages/papi/5.7.0 -dwarf=download -adios=/home/users/khuck/src/ADIOS2/install_mpi
 -pthread -bfd=download -dwarf=download
 -bfd=download -dwarf=download
 -bfd=download -dwarf=download -cc=clang -c++=clang++
 -bfd=download -dwarf=download -cc=clang -c++=clang++ -ompt -openmp
 -pthread -bfd=download -mpi -papi=/packages/papi/5.7.0 -dwarf=download
 -cc=clang -c++=clang++ -pthread -bfd=download -mpi -papi=/packages/papi/5.7.0 -dwarf=download
 -cc=clang -c++=clang++ -pthread -bfd=download -mpi -dwarf=download
 -pthread -bfd=download -mpi -dwarf=download -trackio
 -pthread -bfd=download -mpi -dwarf=download -iowrapper
 -cc=clang -c++=clang++ -pthread -bfd=download -mpi -dwarf=download
 -cc=clang -c++=clang++ -pthread -bfd=download -mpi -dwarf=download -iowrapper
 -pthread -bfd=download -mpi -papi=/packages/papi/5.7.0 -dwarf=download -adios=/home/users/khuck/src/ADIOS2/install_mpi
 -pthread -bfd=download -mpi -papi=/packages/papi/5.7.0 -dwarf=download -adios=/home/users/khuck/src/ADIOS2/install_mpi -iowrapper
 -cc=clang -c++=clang++ -pthread -bfd=download -mpi -dwarf=download -iowrapper
 -cc=pgcc -c++=pgCC -pthread
 -cc=pgcc -c++=pgc++ -pthread
 -cc=clang -c++=clang++ -pthread -bfd=download -dwarf=download -iowrapper
 -cc=clang -c++=clang++ -pthread -bfd=download -dwarf=download -iowrapper -ompt=download -openmp
 -cc=clang -c++=clang++ -pthread -bfd=download -dwarf=download -iowrapper -ompt=download -openmp -ompt -openmp
 -cc=clang -c++=clang++ -pthread -bfd=download -dwarf=download -iowrapper -ompt=download -openmp -ompt -openmp -ompt=/usr/local/packages/llvm/8.0.1/lib -openmp
 -cc=clang -c++=clang++ -pthread -bfd=download -dwarf=download -iowrapper -ompt -openmp
 -cc=clang -c++=clang++ -bfd=download -dwarf=download -iowrapper -ompt -openmp
 -cc=clang -c++=clang++ -fortran=flang -bfd=download -unwind=download -dwarf=download
 -cc=icc -c++=icpc -fortran=intel
 -cc=clang -c++=clang++ -fortran=flang -bfd=download -unwind=download -dwarf=download
 -cc=icc -c++=icpc -fortran=intel
 -cc=clang -c++=clang++ -pthread -bfd=download -mpi -dwarf=download -iowrapper
 -pthread -bfd=download -mpi -dwarf=download -iowrapper
 -cc=icc -c++=icpc -fortran=intel
 -pthread -bfd=download -mpi -dwarf=download -iowrapper
 -cuda -pthread -bfd=download -mpi -dwarf=download -iowrapper
 -cuda=/usr/local//cuda-9.2 -pthread -bfd=download -mpi -dwarf=download -iowrapper
 -pthread -bfd=download -mpi -dwarf=download -iowrapper
 -cuda=/usr/local//cuda-9.2 -pthread -bfd=download -mpi -dwarf=download -iowrapper
 -cuda=/packages/cuda/9.2 -pthread -bfd=download -mpi -dwarf=download -papi=/usr/local/packages/papi/5.7.0
 -cuda=/packages/cuda/9.2 -pthread -bfd=download -dwarf=download -papi=/usr/local/packages/papi/5.7.0
 -cuda=/packages/cuda/9.2 -bfd=download -dwarf=download -papi=/usr/local/packages/papi/5.7.0
 -mpi -bfd=download -adios=/home/users/khuck/src/ADIOS2/install_mpi -pthread -papi=/usr/local/packages/papi/5.7.0
 -mpi -bfd=download -adios=/home/users/khuck/src/ADIOS2/install_mpi -pthread -papi=/usr/local/packages/papi/5.7.0 -otf2=download
 -mpi -bfd=download -adios=/home/users/khuck/src/ADIOS2/install_mpi -pthread -papi=/usr/local/packages/papi/5.7.0 -otf2=download -otf=download
 -mpi -bfd=download -adios=/home/users/khuck/src/ADIOS2/install_mpi -pthread -papi=/usr/local/packages/papi/5.7.0 -otf=download
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/path/to/papi -pthread
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/packages/papi/5.7.0 -pthread
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/packages/papi/5.7.0 -pthread -mpi
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/packages/papi/5.7.0 -pthread -mpi -iowrapper
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi= -pthread -mpi -iowrapper -cuda= -prefix=/path/to/installation
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/packages/papi/5.7.0 -pthread -mpi -iowrapper -cuda=/packages/cuda/9.2 -prefix=/path/to/installation
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/packages/papi/5.7.0 -pthread -mpi -iowrapper -cuda=/packages/cuda/9.2 -prefix=/home/users/khuck/install/tau2-test
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/packages/papi/5.7.0 -pthread -mpi -iowrapper -cuda=/packages/cuda/9.2 -prefix=/path/to/installation
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/packages/papi/5.7.0 -pthread -mpi -iowrapper -cuda=/packages/cuda/9.2 -prefix=/home/users/khuck/install/tau2-test
 -dwarf=download -elf=download -unwind=download -otf=download -pthread -mpi -iowrapper
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/packages/papi/5.7.0 -pthread -mpi -iowrapper -cuda=/packages/cuda/9.2 -prefix=/home/users/khuck/install/tau2-test
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/packages/papi/5.7.0 -pthread -mpi -iowrapper -cuda=/packages/cuda/9.2
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/packages/papi/5.7.0 -pthread -mpi -iowrapper
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -pthread -mpi -iowrapper
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -pthread -iowrapper
 -tag=ascent -dwarf=download -elf=download -unwind=download -otf=download -pthread -mpi -iowrapper
 -tag=adios2_hdf5 -dwarf=download -elf=download -unwind=download -otf=download -pthread -mpi -iowrapper
 -tag=papyrus -dwarf=download -elf=download -unwind=download -otf=download -pthread -mpi -iowrapper
 -tag=adios2_hdf5 -dwarf=download -elf=download -unwind=download -otf=download -pthread -mpi -iowrapper
 -pdt=/home/users/khuck/src/pdtoolkit-2.25/ibm64linux -tag=adios2_hdf5 -dwarf=download -elf=download -unwind=download -otf=download -pthread -mpi -iowrapper
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/packages/papi/5.7.0 -pthread -cuda=/packages/cuda/9.2
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -cuda=/packages/cuda/9.2
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -cuda=/packages/cuda/9.2 -pthread
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -cuda=/packages/cuda/9.2 -pthread -pdt=/usr/local/packages/pdtoolkit-3.25
 -mpi -cc=clang -c++=clang++ -fortran=flang -pthread
 -mpi -cc=clang -c++=clang++ -fortran=flang -pthread -bfd=download -dwarf=download -elf=download -unwind=download -otf=download
[khuck@delphi tau2]$ cat .all_configs | grep papi
 -mpi -papi=/home/users/khuck/install/papi
 -pdt=/usr/local/packages/pdtoolkit-3.18 -papi=/home/users/khuck/install/papi-5.0.0 -mpi -cc=icc -c++=icpc -fortran=intel
 -pdt=/usr/local/packages/pdtoolkit-3.18 -papi=/home/users/khuck/install/papi-5.0.0 -mpi -cc=icc -c++=icpc -fortran=intel -iowrapper
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -openmp -useropt=-O3 -prefix=/home/users/khuck/build/tau2-master -bfd=download -mpi -opari -iowrapper -papi=/home/users/khuck/install/papi-5.0.0
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -openmp -useropt=-g -prefix=/home/users/khuck/build/tau2-master -bfd=download -mpi -opari -iowrapper -papi=/home/users/khuck/install/papi-5.0.0
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -openmp -useropt=-g\ -O0 -prefix=/home/users/khuck/build/tau2-master -bfd=download -mpi -opari -iowrapper -papi=/home/users/khuck/install/papi-5.0.0
 -cc=pgcc -c++=pgCC -fortran=pgi -pdt=/usr/local/packages/pdtoolkit-3.17-tank -pdtcompdir=pgi -papi=/usr/local/packages/papi-4.1.3/ -iowrapper -pthread -useropt=-g\ -O0
 -cc=pgcc -c++=pgCC -fortran=pgi -pdt=/usr/local/packages/pdtoolkit-3.17-tank -pdtcompdir=pgi -papi=/usr/local/packages/papi-4.1.3/ -iowrapper -pthread
 -cc=pgcc -c++=pgCC -fortran=pgi -pdt=/usr/local/packages/pdtoolkit-3.17-tank -pdtcompdir=pgi -papi=/usr/local/packages/papi-4.1.3/ -iowrapper -pthread -useropt=-g\ -O0
 -openmp -pdt=/usr/local/packages/pdtoolkit-3.18.1 -useropt=-O0#-g -bfd=download -unwind_inc=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2/include -unwind_lib=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2/lib -unwinder=libunwind -papi=/usr/local/packages/papi/5.0.1 -iowrapper
 -papi= -openmp -pdt=/usr/local/packages/pdtoolkit-3.18.1 -useropt=-O0#-g -bfd=download -unwind_inc=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2/include -unwind_lib=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2/lib -unwinder=libunwind
 -papi=/usr/local/packages/papi/5.0.1 -openmp -pdt=/usr/local/packages/pdtoolkit-3.18.1 -useropt=-O0#-g -bfd=download -unwind_inc=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2/include -unwind_lib=/home/users/khuck/install/libunwind-1.1-gcc-4.7.2/lib -unwinder=libunwind
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-cvs -papi= -iowrapper -bfd=download -openmp -useropt=-g#-O2
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-cvs -papi=/usr/local/packages/papi/5.0.1 -iowrapper -bfd=download -openmp -useropt=-g#-O2
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-cvs -papi= -iowrapper -bfd=download -openmp -useropt=-g#-O2
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-cvs -papi=/usr/local/packages/papi/5.0.1 -iowrapper -bfd=download -openmp -useropt=-g#-O2
 -fortran=gfortran -pdt=/usr/local/packages/pdtoolkit-3.17-tank -papi=/usr/local/packages/papi-4.1.3/ -iowrapper -bfd=download -pthread -useropt=-g#-O2
 -cc=pgcc -c++=pgCC -fortran=pgi -pdt=/usr/local/packages/pdtoolkit-3.17-tank -pdtcompdir=pgi -papi=/usr/local/packages/papi-4.1.3/ -iowrapper -bfd=download -openmp -useropt=-g#-O2
 -cc=pgcc -c++=pgCC -fortran=pgi -pdt=/usr/local/packages/pdtoolkit-3.17-tank -pdtcompdir=pgi -papi=/usr/local/packages/papi-4.1.3/ -iowrapper -bfd=download -openmp -useropt=-g#-O0
 -cc=pgcc -c++=pgCC -fortran=pgi -pdt=/usr/local/packages/pdtoolkit-3.17-tank -pdtcompdir=pgi -papi=/usr/local/packages/papi-4.1.3/ -iowrapper -bfd=download -openmp -useropt=-g#-O0
 -papi=/usr/local/packages/papi/5.0.1 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -cc=opencc -c++=openCC -fortran=openf90 -useropt=-O3
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -cc=opencc -c++=openCC -fortran=openf90 -bfd=download -unwind=/home/users/khuck/install/libunwind-1.1-opencc -papi=/usr/local/packages/papi/5.0.1
 -bfd=download -unwind=download -mpi -papi=/usr/local/packages/papi/5.0.1
 -bfd=download -unwind=download -mpi -papi=/usr/local/packages/papi/5.0.1 -pdt=/home/users/khuck/install/pdtoolkit-3.19p1
 -cc=icc -cxx=icpc -fortran=intel -bfd=download -unwind=download -mpi -papi=/usr/local/packages/papi/5.0.1 -pdt=/home/users/khuck/install/pdtoolkit-3.19p1
 -cc=icc -c++=icpc -fortran=intel -bfd=download -unwind=download -mpi -papi=/usr/local/packages/papi/5.0.1 -pdt=/home/users/khuck/install/pdtoolkit-3.19p1
 -bfd=download -unwind=download -papi=/usr/local/packages/papi/5.0.1 -pdt=/home/users/khuck/install/pdtoolkit-3.19p1
 -papi=/usr/local/packages/papi/5.0.1 -pdt=/home/users/khuck/install/pdtoolkit-3.19p1
 -ompt -openmp -pdt=/home/users/khuck/install/pdtoolkit-3.19p1 -bfd=download -unwind=download -papi=/usr/local/packages/papi/4.2.1
 -ompt -openmp -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=download -unwind=download -papi=/usr/local/packages/papi/4.2.1
 -ompt -openmp -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=/usr -unwind=download -papi=
 -ompt -openmp -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=/usr -unwind=download -papi=/usr/local/packages/papi/4.2.1
 -ompt -openmp -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=/home/users/khuck/install/binutils-2.20.1a -unwind=download -papi=/usr/local/packages/papi/4.2.1
 -ompt -openmp -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=download -unwind=download -papi=/usr/local/packages/papi/4.2.1
 -cc=orcc -c++=orCC -fortran=open64 -openmp -binutils=download -papi=/usr/local/packages/papi/5.0.1
 -cc=orcc -c++=orCC -fortran=open64 -openmp -bfd=download -papi=/usr/local/packages/papi/5.0.1
 -useropt=-g#-O0 -cc=orcc -c++=orCC -fortran=open64 -openmp -bfd=download -papi=/usr/local/packages/papi/5.0.1
 -useropt=-g#-O0 -cc=orcc -c++=orCC -fortran=open64 -openmp -bfd=download -papi=/usr/local/packages/papi/5.0.1 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -unwind=download
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -cc=opencc -c++=openCC -fortran=openf90 -bfd=download -unwind=/home/users/khuck/install/libunwind-1.1-opencc -papi=/usr/local/packages/papi/5.0.1
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -cc=opencc -c++=openCC -fortran=openf90 -bfd=download -unwind=/home/users/khuck/install/libunwind-1.1-opencc -papi=/usr/local/packages/papi/5.0.1
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -cc=opencc -c++=openCC -fortran=openf90 -bfd=download -unwind=/home/users/khuck/install/libunwind-1.1-opencc -papi=/usr/local/packages/papi/5.0.1 -useropt=-g#-O0
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -cc=opencc -c++=openCC -fortran=openf90 -bfd=/home/users/khuck/install/binutils-2.22-opencc -unwind=/home/users/khuck/install/libunwind-1.1-opencc -papi=/usr/local/packages/papi/5.0.1
 -pdt=/home/users/khuck/install/pdtoolkit-cvs -pdt_c++=g++ -openmp -cc=opencc -c++=openCC -fortran=openf90 -bfd=download -unwind=/home/users/khuck/install/libunwind-1.1-opencc -papi=/usr/local/packages/papi/5.0.1
 -openmp -bfd=/usr -unwind=download -papi=/usr/local/packages/papi/5.0.1
 -bfd=/home/users/khuck/install/binutils-2.20.1a -unwind=download -pthread -useropt=-O2#-DTAU_TBB_SUPPORT -cc=icc -c++=icpc -fortran=intel -papi=/usr/local/packages/papi/5.0.1
 -bfd=download -unwind=download -pthread -useropt=-O2#-DTAU_TBB_SUPPORT -cc=icc -c++=icpc -fortran=intel -pap=/usr/local/packages/papi/5.0.1
 -pthread -papi=/usr/local/packages/papi-5.3.0 -prefix=/home/users/khuck/src/hpx-build/tau-hpx
 -cc=orcc -c++=orCC -fortran=open64 -openmp -bfd=download -papi=/usr/local/packages/papi/5.0.1 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -pdt_c++=g++ -unwind=download
 -bfd=download -unwind=download -openmp -papi=/usr/local/packages/papi/5.0.1
 -arch=mic_linux -cc=icc -c++=icpc -fortran=intel -arch=mic_linux -bfd=download -unwind=download -pdt=/work/02295/jlinford/pdtoolkit-3.20 -iowrapper -useropt=-O2\ -g\ -fPIC -openmp -ompt=download -papi=/opt/apps/papi-mic/5.3.0
 -arch=mic_linux -cc=icc -c++=icpc -fortran=intel -arch=mic_linux -bfd=download -unwind=download -pdt=/home/users/khuck/install/pdtoolkit-3.20 -iowrapper -useropt=-O2#-g#-fPIC -openmp -ompt=download -papi=
 -arch=mic_linux -cc=icc -c++=icpc -fortran=intel -arch=mic_linux -bfd=download -unwind=download -pdt=/home/users/khuck/install/pdtoolkit-3.20 -iowrapper -useropt=-O2#-g#-fPIC -openmp -ompt=download -papi=/usr/local/packages/papi/5.0.1
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -openmp -bfd=download -unwind=download -papi=/usr/local/packages/papi/5.0.1
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -bfd=download -unwind=download -papi=/usr/local/packages/papi/5.0.1
 -pdt=/home/users/khuck/install/pdtoolkit-3.20 -openmp -bfd=download -unwind=download -papi=/usr/local/packages/papi/5.0.1
 -bfd=download -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/usr/local/packages/papi/5.0.1
 -useropt=-Wall#-Werror -bfd=download -unwind=download -papi=/usr/local/packages/papi/4.1.3
 -useropt=-Wall#-Werror -bfd=download -unwind=download -papi=/usr/local/packages/papi/4.1.3 -cc=pgcc -c++=pgCC -fortran=pgi -mpi -mpiinc=/usr/local/packages/openmpi/1.7_pgi-13-tm/include -mpilib=/usr/local/packages/openmpi/1.7_pgi-13-tm/lib
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/usr/local/packages/papi/5.0.1 -unwind=download -iowrapper -bfd=download -openmp -useropt=-g#-O2-Wall#-Werror
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/usr/local/packages/papi/5.0.1 -unwind=download -iowrapper -bfd=download -openmp -useropt=-g#-O2
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/usr/local/packages/papi/5.0.1 -unwind=download -iowrapper -bfd=download -openmp -useropt=-g#-O0#-DDEBUG_LOCK_PROBLEMS
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/usr/local/packages/papi/5.0.1 -unwind=download -bfd=download -openmp -useropt=-g#-O0#-DDEBUG_LOCK_PROBLEMS
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/usr/local/packages/papi/5.0.1 -unwind=download -bfd=download -openmp -useropt=-g#-O0#-DDEBUG_LOCK_PROBLEMS -setnode0
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/usr/local/packages/papi/5.0.1 -unwind=download -iowrapper -bfd=download -openmp -useropt=-g#-O2-Wall#-Werror#-DDEBUG_LOCK_PROBLEMS
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/usr/local/packages/papi/5.0.1 -unwind=download -iowrapper -bfd=download -openmp -useropt=-g#-O2#-Wall#-Werror#-DDEBUG_LOCK_PROBLEMS
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/usr/local/packages/papi/5.0.1 -unwind=download -iowrapper -bfd=download -openmp -useropt=-g#-O2#-Wall#-Werror
 -cc=mpicc -c++=mpicxx -fortran=intel -mpi -pthread -papi=/usr/local/packages/papi/5.0.1
 -iowrapper -bfd=download -unwind=download -pdt=/opt/tools/pdtoolkit-3.20 -papi=/opt/tools/papi-5.3.0 -openmp
 -iowrapper -bfd=download -unwind=download -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/usr/local/packages/papi/5.3.0 -openmp
 -iowrapper -bfd=download -unwind=download -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/home/users/khuck/install/papi-5.3.0/ -openmp
 -iowrapper -bfd=download -unwind=download -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/home/users/khuck/install/papi-5.3.0/ -openmp -useropt=-g#-O0
 -iowrapper -bfd=download -unwind=download -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/home/users/khuck/install/papi-5.3.0/ -openmp -useropt=-g#-O2
 -iowrapper -bfd=download -unwind=download -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/home/users/khuck/install/papi-5.3.0/ -openmp -useropt=-g#-O0
 -mpi -mpiinc=/usr/local/packages/openmpi/1.5_gcc-4.5-tm/include -mpilib=/usr/local/packages/openmpi/1.5_gcc-4.5-tm/lib -papi=/usr/local/packages/papi/5.0.1
 -mpi -mpiinc=/usr/local/packages/openmpi/1.7_gcc-4.8-tm/include -mpilib=/usr/local/packages/openmpi/1.7_gcc-4.8-tm/lib -papi=/usr/local/packages/papi/5.0.1
 -mpi -mpiinc=/usr/local/packages/openmpi/1.7_gcc-4.8-tm/include -mpilib=/usr/local/packages/openmpi/1.7_gcc-4.8-tm/lib -papi=/usr/local/packages/papi/5.0.1 -useropt=-O0#-g
 -fortran=gfortran -pdt=/home/users/wspear/bin/pdtoolkit-3.19-manticore -papi=/usr/local/packages/papi/5.0.1 -unwind=/home/users/wspear/bin/libunwind-1.1/ -iowrapper -bfd=download -openmp -opari -useropt=-g\ -O2
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/usr/local/packages/papi/5.0.1 -unwind=download -iowrapper -bfd=download -openmp -opari -useropt=-g-O2
 -fortran=gfortran -pdt=/home/users/khuck/install/pdtoolkit-3.20 -papi=/usr/local/packages/papi/5.0.1 -unwind=download -iowrapper -bfd=download -openmp -opari -useropt=-g#-O2
 -mpi -mpiinc=/usr/local/packages/openmpi/1.7_gcc-4.8-tm/include -mpilib=/usr/local/packages/openmpi/1.7_gcc-4.8-tm/lib -papi=/home/users/khuck/install/papi-5.3.0
 -cc=icc -c++=icpc -fortran=intel -mpi -mpiinc=/usr/local/packages/openmpi/1.7_intel-14-tm/include -mpilib=/usr/local/packages/openmpi/1.7_intel-14-tm/lib -papi=/home/users/khuck/install/papi-5.3.0
 -cc=icc -c++=icpc -fortran=intel -mpi -mpiinc=/usr/local/packages/openmpi/1.7_intel-14-tm/include -mpilib=/usr/local/packages/openmpi/1.7_intel-14-tm/lib -papi=/home/users/khuck/install/papi-5.3.0 -pdt=/home/users/khuck/install/pdtoolkit-3.20
 -cc=icc -c++=icpc -fortran=intel -mpi -mpiinc=/usr/local/packages/openmpi/1.7_intel-13-tm/include -mpilib=/usr/local/packages/openmpi/1.7_intel-13-tm/lib -papi=/home/users/khuck/install/papi-5.3.0 -pdt=/home/users/khuck/install/pdtoolkit-3.20
 -mpi -mpiinc=/usr/local/packages/openmpi/1.7_gcc-4.8-tm/include -mpilib=/usr/local/packages/openmpi/1.7_gcc-4.8-tm/lib -papi=/home/users/khuck/install/papi-5.3.0
 -ompt=download -c++=icpc -cc=icc -fortran=intel -mpi -mpiinc=/usr/local/packages/openmpi/1.7_intel-14-tm/include -mpilib=/usr/local/packages/openmpi/1.7_intel-14-tm/lib -pdt=/usr/local/packages/pdtoolkit-3.20 -papi=/usr/local/packages/papi/5.0.1 -bfd=download -iowrapper -unwind=download
 -c++=mpiicpc -cc=mpiicc -fortran=mpiifort -pdt=/usr/local/packages/pdtoolkit-3.21 -unwind=download -bfd=download -mpi -papi=/usr/local/packages/papi/papi-mic/5.3.0 -pdt_c++=g++ -tag=intel15-3_1_16 -openmp -ompt=download -arch=mic_linux
 -c++=icpc -cc=icc -fortran=intel -pdt=/usr/local/packages/pdtoolkit-3.21 -unwind=download -bfd=download -mpi -papi=/usr/local/packages/papi/papi-mic/5.3.0 -pdt_c++=g++ -tag=intel15-3_1_16 -openmp -ompt=download -arch=mic_linux
 -useropt=-g#-DTAU_MAX_THREADS=272 -pdt=/usr/local/packages/pdtoolkit-3.22 -pdt_c++=g++ -papi=/home/users/khuck/install/papi/5.5.0-knl -cc=icc -c++=icpc -fortran=intel -bfd=download -unwind=download -ompt=download
 -useropt=-g#-DTAU_MAX_THREADS=272 -pdt=/home/users/khuck/install/pdtoolkit/3.22.1-knl -papi=/home/users/khuck/install/papi/5.5.0-knl -cc=icc -c++=icpc -fortran=intel -bfd=download -unwind=download -ompt=download
 -beacon=/home/users/khuck/install/BEACON/knl -useropt=-g#-DTAU_MAX_THREADS=272 -pdt=/home/users/khuck/install/pdtoolkit/3.22.1-knl -papi=/home/users/khuck/install/papi/5.5.0-knl -cc=icc -c++=icpc -fortran=intel -bfd=download -unwind=download -ompt=download
 -beacon=/home/users/khuck/install/BEACON/knl -useropt=-g#-DTAU_MAX_THREADS=272 -pdt=/home/users/khuck/install/pdtoolkit/3.22.1-knl -papi=/home/users/khuck/install/papi/git-knl -cc=icc -c++=icpc -fortran=intel -bfd=download -unwind=download -ompt=download
 -useropt=-g#-DTAU_MAX_THREADS=272 -pdt=/home/users/khuck/install/pdtoolkit/3.22.1-knl -papi=/home/users/khuck/install/papi/git-knl -cc=icc -c++=icpc -fortran=intel -bfd=download -unwind=download -ompt=download
 -useropt=-g#-DTAU_MAX_THREADS=272 -pdt=/home/users/khuck/install/pdtoolkit/3.22.1-knl -papi=/home/users/khuck/install/papi/git-knl -cc=icc -c++=icpc -fortran=intel -bfd=download -unwind=download
 -useropt=-g#-DTAU_MAX_THREADS=272 -pdt=/home/users/khuck/install/pdtoolkit/3.22.1-knl -papi=/home/users/khuck/install/papi/git-knl -cc=icc -c++=icpc -fortran=intel -bfd=download -unwind=download -mpi
 -pdt=/home/users/khuck/src/tau2/bootstrap_install/pdt/3.25 -prefix=/home/users/khuck/src/tau2/bootstrap_install/tau/2.27 -iowrapper -bfd=download -otf=download -unwind=download -python -pythoninc=/packages/python/3.6.0/include -pythonlib=/packages/python/3.6.0/lib -papi=/usr/local/papi/5.5.0 -cuda=/usr/local/cuda-8.0 -cupti=/usr/local/cuda-8.0/extras/CUPTI -mpi -pthread
 -pdt=/home/users/khuck/src/tau2/bootstrap_install/pdt/3.25 -prefix=/home/users/khuck/src/tau2/bootstrap_install/tau/2.27 -iowrapper -bfd=download -otf=download -unwind=download -python -pythoninc=/packages/python/3.6.0/include -pythonlib=/packages/python/3.6.0/lib -papi=/usr/local/packages/papi/5.5.1 -cuda=/usr/local/cuda-8.0 -cupti=/usr/local/cuda-8.0/extras/CUPTI -mpi -pthread
 -pdt=/home/users/khuck/src/tau2/bootstrap_install/pdt/3.25 -prefix=/home/users/khuck/src/tau2/bootstrap_install/tau/2.27 -iowrapper -bfd=download -otf=download -unwind=download -python -pythoninc=/packages/python/3.6.0/include -pythonlib=/packages/python/3.6.0/lib -papi=/usr/local/packages/papi/5.5.1 -mpi -pthread
 -pdt=/home/users/khuck/src/tau2/bootstrap_install/pdt/3.25 -prefix=/home/users/khuck/src/tau2/bootstrap_install/tau/2.27 -iowrapper -bfd=download -otf=download -unwind=download -python -pythoninc=/packages/python/3.6.0/include -pythonlib=/packages/python/3.6.0/lib -papi=/usr/local/packages/papi/5.5.1 -pthread
 -pdt=/home/users/khuck/src/tau2/bootstrap_install/pdt/3.25 -prefix=/home/users/khuck/src/tau2/bootstrap_install/tau/2.27 -iowrapper -bfd=download -otf=download -unwind=download -python -pythoninc=/packages/python/3.6.0/include/python3.6m -pythonlib=/packages/python/3.6.0/lib -papi=/usr/local/packages/papi/5.5.1 -pthread
 -pdt=/home/users/khuck/src/tau2/bootstrap_install/pdt/3.25 -prefix=/home/users/khuck/src/tau2/bootstrap_install/tau/2.27 -iowrapper -bfd=download -otf=download -unwind=download -python -pythoninc=/packages/python/3.6.0/include/python3.6m -pythonlib=/packages/python/3.6.0/lib -papi=/usr/local/packages/papi/5.5.1 -openmp -opari
 -papi=/packages/papi/5.6.0 -bfd=download -unwind=download -otf=download -pthread -cuda=/packages/cuda/9.2
 -pthread -bfd=download -papi=/home/users/khuck/src/papi-5.7.0/install
 -papi=/home/users/khuck/src/papi-5.7.0/install -pthread -bfd=download -mpi -adios=/home/users/khuck/src/ADIOS2/install_mpi
 -pthread -bfd=download -mpi -papi=/home/users/khuck/src/papi-5.7.0/install
 -pthread -bfd=download -mpi -adios=/home/users/khuck/src/ADIOS2/install_mpi -papi=/home/users/khuck/src/papi-5.7.0/install
 -pthread -bfd=download -mpi -papi=/home/users/khuck/src/papi-5.7.0/install
 -pthread -bfd=download -mpi -papi=/home/users/khuck/src/papi-5.7.0/install
 -pthread -bfd=download -mpi -papi=/home/users/khuck/src/papi-5.7.0/install -cuda=/packages/cuda/9.2
 -pthread -bfd=download -mpi -papi=/home/users/khuck/src/papi-5.7.0/install
 -pthread -bfd=download -mpi -papi=/home/users/khuck/src/papi-5.7.0/install -useropt=-g#-O0
 -pthread -bfd=download -mpi -papi=/home/users/khuck/src/papi-5.7.0/install
 -pthread -bfd=download -mpi -papi=/packages/papi/5.7.0
 -pthread -bfd=download -mpi -papi=/packages/papi/5.7.0 -cuda=/packages/cuda/9.2
 -pthread -bfd=download -papi=/packages/papi/5.7.0 -cuda=/packages/cuda/9.2
 -pdt=/usr/local/packages/pdtoolkit-3.25 -pthread -bfd=download -papi=/packages/papi/5.7.0 -cuda=/packages/cuda/9.2
 -pdt=/usr/local/packages/pdtoolkit-3.25 -pthread -bfd=download -papi=/packages/papi/5.7.0
 -mpi -pdt=/usr/local/packages/pdtoolkit-3.25 -pthread -bfd=download -papi=/packages/papi/5.7.0
 -pthread -bfd=download -mpi -papi=/packages/papi/5.7.0
 -pthread -bfd=download -mpi -papi=/packages/papi/5.7.0
 -pthread -bfd=download -mpi -papi=/packages/papi/5.7.0 -cuda=/packages/cuda/9.2
 -pthread -bfd=download -papi=/packages/papi/5.7.0 -cuda=/packages/cuda/9.2
 -pthread -bfd=download -papi=/packages/papi/5.7.0
 -pthread -bfd=download -mpi -papi=/packages/papi/5.7.0 -dwarf=download
 -pthread -bfd=download -mpi -papi=/packages/papi/5.7.0 -dwarf=download -adios=/home/users/khuck/src/ADIOS2/install_mpi
 -pthread -bfd=download -mpi -papi=/packages/papi/5.7.0 -dwarf=download -adios=/home/users/khuck/src/ADIOS2/install_mpi
 -pthread -bfd=download -mpi -papi=/packages/papi/5.7.0 -dwarf=download
 -cc=clang -c++=clang++ -pthread -bfd=download -mpi -papi=/packages/papi/5.7.0 -dwarf=download
 -pthread -bfd=download -mpi -papi=/packages/papi/5.7.0 -dwarf=download -adios=/home/users/khuck/src/ADIOS2/install_mpi
 -pthread -bfd=download -mpi -papi=/packages/papi/5.7.0 -dwarf=download -adios=/home/users/khuck/src/ADIOS2/install_mpi -iowrapper
 -cuda=/packages/cuda/9.2 -pthread -bfd=download -mpi -dwarf=download -papi=/usr/local/packages/papi/5.7.0
 -cuda=/packages/cuda/9.2 -pthread -bfd=download -dwarf=download -papi=/usr/local/packages/papi/5.7.0
 -cuda=/packages/cuda/9.2 -bfd=download -dwarf=download -papi=/usr/local/packages/papi/5.7.0
 -mpi -bfd=download -adios=/home/users/khuck/src/ADIOS2/install_mpi -pthread -papi=/usr/local/packages/papi/5.7.0
 -mpi -bfd=download -adios=/home/users/khuck/src/ADIOS2/install_mpi -pthread -papi=/usr/local/packages/papi/5.7.0 -otf2=download
 -mpi -bfd=download -adios=/home/users/khuck/src/ADIOS2/install_mpi -pthread -papi=/usr/local/packages/papi/5.7.0 -otf2=download -otf=download
 -mpi -bfd=download -adios=/home/users/khuck/src/ADIOS2/install_mpi -pthread -papi=/usr/local/packages/papi/5.7.0 -otf=download
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/path/to/papi -pthread
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/packages/papi/5.7.0 -pthread
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/packages/papi/5.7.0 -pthread -mpi
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/packages/papi/5.7.0 -pthread -mpi -iowrapper
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi= -pthread -mpi -iowrapper -cuda= -prefix=/path/to/installation
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/packages/papi/5.7.0 -pthread -mpi -iowrapper -cuda=/packages/cuda/9.2 -prefix=/path/to/installation
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/packages/papi/5.7.0 -pthread -mpi -iowrapper -cuda=/packages/cuda/9.2 -prefix=/home/users/khuck/install/tau2-test
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/packages/papi/5.7.0 -pthread -mpi -iowrapper -cuda=/packages/cuda/9.2 -prefix=/path/to/installation
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/packages/papi/5.7.0 -pthread -mpi -iowrapper -cuda=/packages/cuda/9.2 -prefix=/home/users/khuck/install/tau2-test
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/packages/papi/5.7.0 -pthread -mpi -iowrapper -cuda=/packages/cuda/9.2 -prefix=/home/users/khuck/install/tau2-test
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/packages/papi/5.7.0 -pthread -mpi -iowrapper -cuda=/packages/cuda/9.2
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/packages/papi/5.7.0 -pthread -mpi -iowrapper
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/packages/papi/5.7.0 -pthread -cuda=/packages/cuda/9.2
[khuck@delphi tau2]$ git pull
./Welcome to the NIC/PRL!

configure  -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/packages/papi/5.7.0 -pthread -cuda=/packages/cuda/9.2
remote: Counting objects: 49, done.
remote: Compressing objects: 100% (39/39), done.
remote: Total 39 (delta 29), reused 0 (delta 0)
Unpacking objects: 100% (39/39), done.
From git.nic.uoregon.edu:/gitroot/tau2
   2720dc0..703051d  master     -> origin/master
Updating 2720dc0..703051d
Fast-forward
 configure                       | 160 ++++++++++++++++++++++++++++++++++++++++++++++++++++++++--------------
 examples/mm_sos/README          |  14 ++++---
 src/wrappers/opencl/cl_wrap.cpp |  89 ++++++++++++++++++++++++++++++++++++++-
 3 files changed, 226 insertions(+), 37 deletions(-)
[khuck@delphi tau2]$ ./configure  -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/packages/papi/5.7.0 -pthread -cuda=/packages/cuda/9.2
Unset ParaProf's cubeclasspath...
Unset Perfdmf cubeclasspath...
Downloading libdwarf...
Downloading libunwind...
Downloading libotf2...
-------------------- TAU configure script ------------------
  The TAU source code has just been configured to use the
  tau root directory /home/users/khuck/src/tau2.
  If you move the Tau distribution, you must run configure
  again and recompile
------------------------------------------------------------
Attempting to auto-configure system, determining architecture...
I think this is a x86_64...
Default C++ compiler will be  gcc version 4.8.5 20150623 (Red Hat 4.8.5-36) (GCC)
Setting F90 compiler based on requested: gfortran
Default Fortran compiler will be GNU gfortran
Default C compiler will be  gcc version 4.8.5 20150623 (Red Hat 4.8.5-36) (GCC)
Using GNU lib dir as /usr/lib/gcc/x86_64-redhat-linux/4.8.5/
Using GNU stdc++ lib dir as 
Using LD AUDITOR.
Found an x86_64 configuration definition
LINUX_TIMERS enabled
Found: libunwind
libunwind download already found, skipping
***********************************************************************
Checking for standard C++ library <string>... yes
Check if valid to declare strsignal with <string.h>... yes
Checking if C++ compiler supports Std Runtime Type Information... yes
Checking if open takes O_LARGEFILE... yes
Checking for weak symbols... yes

Found: /home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib/libbfd.a
BFD download already found, skipping
Checking for bfd.h... yes
Checking for elf-bfd.h... yes
Checking for linking dependencies for libbfd... -lbfd -liberty -lz -ldl
Checking for demangle.h... yes
Checking for shared library compatible libbfd... yes
Checking for ss_allocator support... yes
Checking for librt linkage support ... yes
Checking for Basic librt Real Time Clock Signal support... yes
Smallest Sane Clock Signal Resolution = 1 microseconds
Checking for tr1/unordered_map... ^C
[khuck@delphi tau2]$ ^C
[khuck@delphi tau2]$ ^C
[khuck@delphi tau2]$ module load gcc/7.3
[khuck@delphi tau2]$ ./configure  -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/packages/papi/5.7.0 -pthread -cuda=/packages/cuda/9.2 && make -j install
Unset ParaProf's cubeclasspath...
Unset Perfdmf cubeclasspath...
Downloading libdwarf...
Downloading libunwind...
Downloading libotf2...
-------------------- TAU configure script ------------------
  The TAU source code has just been configured to use the
  tau root directory /home/users/khuck/src/tau2.
  If you move the Tau distribution, you must run configure
  again and recompile
------------------------------------------------------------
Attempting to auto-configure system, determining architecture...
I think this is a x86_64...
Default C++ compiler will be  gcc version 7.3.0 (GCC)
Setting F90 compiler based on requested: gfortran
Default Fortran compiler will be GNU gfortran
Default C compiler will be  gcc version 7.3.0 (GCC)
Using GNU lib dir as /storage/packages/gcc/7.3/bin/../lib/gcc/x86_64-pc-linux-gnu/7.3.0/
Using GNU stdc++ lib dir as /storage/packages/gcc/7.3/bin/../lib/gcc/x86_64-pc-linux-gnu/7.3.0/../../../../lib64/
Using LD AUDITOR.
Found an x86_64 configuration definition
LINUX_TIMERS enabled
Found: libunwind
libunwind download already found, skipping
***********************************************************************
Checking for standard C++ library <string>... yes
Check if valid to declare strsignal with <string.h>... yes
Checking if C++ compiler supports Std Runtime Type Information... yes
Checking if open takes O_LARGEFILE... yes
Checking for weak symbols... yes

Found: /home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib/libbfd.a
BFD download already found, skipping
Checking for bfd.h... yes
Checking for elf-bfd.h... yes
Checking for linking dependencies for libbfd... -lbfd -liberty -lz -ldl
Checking for demangle.h... yes
Checking for shared library compatible libbfd... yes
Checking for ss_allocator support... yes
Checking for librt linkage support ... yes
Checking for Basic librt Real Time Clock Signal support... yes
Smallest Sane Clock Signal Resolution = 1 microseconds
Checking for tr1/unordered_map... yes
Checking for pthread wrappable routines... yes
Checking for thread local storage support... yes
Checking g++ compatibility with OpenCL... yes
Using CUPTI library found in /packages/cuda/9.2/extras/CUPTI.
Checking CUPTI version at /packages/cuda/9.2/extras/CUPTI/include ... 
CUPTI version >= 4.1 found.
Found: libotf2
libotf2 download already found, skipping
OTF Library implicitly set to /home/users/khuck/src/tau2/x86_64/otf2-gcc/lib
OTF Header directory implicitly set to /home/users/khuck/src/tau2/x86_64/otf2-gcc/include
Found: libdwarf
libdwarf download already found, skipping
Using libdwarf at /home/users/khuck/src/tau2/x86_64/libdwarf-gcc
Adjust ParaProf to use CubeReader...
Adjust PerfDmf to use CubeReader...
***********************************************************************
Installing utilities...
====================================================
 Copy /home/users/khuck/src/tau2/tools/src/contrib/CubeReader.jar to /home/users/khuck/src/tau2/x86_64/lib
====================================================
... done
***********************************************************************
NOTE: Enabling power measurements using PAPI's Perf RAPL interface ***
NOTE: Saving configuration environment to /home/users/khuck/src/tau2/.configure_env/982f8426161fca526f9c4ed3801b2264
NOTE: Enabled Profiling. Compiling with -DPROFILING_ON
NOTE: GNU gfortran compiler specific options used
NOTE: Using PAPI interface for Hardware Performance Counters ***
NOTE: Using PAPI with -lpfm option ***
NOTE: Using fixes for GNU 4.6+ compiler
NOTE: GNU g++ options used
NOTE: Using LD AUDITOR
NOTE: Using PAPI with x86_64 options
NOTE: Using Linux TSC Counters for low overhead wallclock time
NOTE: Using the O_LARGEFILE flag to open
NOTE: Using Weak Symbol support
NOTE: Using BFD support
NOTE: Using ELF support in BFD
NOTE: Using DEMANGLE support
NOTE: Using BFD Shared Linking support
NOTE: Compiler supports Sampling Allocator
NOTE: Using tr1 hash map
NOTE: Creating LD_PRELOAD wrapper for pthreads. ***
NOTE: __thread Using Thread Local Storage (TLS) ***
NOTE: Using pthreads as the thread package. ***
NOTE: Using the TAU's CUDA Profiling Interface 
NOTE: Using CUDA for GPU analysis, source in /packages/cuda/9.2/include
NOTE: Using the TAU's OPENCL Profiling Interface 
NOTE: Using OPENCL for GPU analysis, source in /packages/cuda/9.2/include
NOTE: Using the TAU's CUPTI Profiling Interface 
NOTE: Using CUPTI for GPU analysis, source in /packages/cuda/9.2/extras/CUPTI/include
NOTE: Using the TAU's CUPTI Activity API 
NOTE: Enabling Stack Unwinding support
NOTE: Using libunwind Unwinder.
NOTE: Using OTF2 library to build tau2otf2 trace converter ***
NOTE: Using DWARF support from libdwarf
NOTE: Using multi-threaded access to H/W Performance Counters ***
Script to modify Makefiles created.
Applying script to Makefile, please wait, this may take a while...
 
***********************************************************************
Configuring TAU Build scripts...
Modifying Makefiles in the examples subdirectory...
Setting enduring example Makefiles.

Configuration complete!
   Please add  /home/users/khuck/src/tau2/x86_64/bin  to your path
   Type "make install" to begin compilation
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/TraceInput'
/bin/rm -rf TAU_tf.o TAU_Cwrapper.o TAU_tf_writer.o libTAU_traceinput-papi-pthread-cupti.a *.ii *.ti ti_files cxx_repository ii_files rii_files 
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/TraceInput'
make[1]: Entering directory `/storage/users/khuck/src/tau2/utils'
/bin/rm -rf *.o tau_reduce pprof tau_convert tau_merge        trace2profile/trace2profile          tau_trace2json *.dep lib*.a *.ii *.ti ti_files cxx_repository ii_files rii_files 
cd opari ; make clean
make[2]: Entering directory `/storage/users/khuck/src/tau2/utils/opari'
/bin/rm -f opari opari.o process_c.o process_f.o process_omp.o ompragma.o ompragma_c.o ompragma_f.o ompregion.o handler.o 
make[2]: Leaving directory `/storage/users/khuck/src/tau2/utils/opari'
cd trace2profile ; make clean
make[2]: Entering directory `/storage/users/khuck/src/tau2/utils/trace2profile'
/bin/rm -f trace2profile.o trace2profile.*.~* handlers.o handlers.*.~* readTrace.o readTrace.*.~* Makefile.~*
make[2]: Leaving directory `/storage/users/khuck/src/tau2/utils/trace2profile'
cd otf2profile ; make clean
make[2]: Entering directory `/storage/users/khuck/src/tau2/utils/otf2profile'
rm -f trace2profile/trace2profile  handlers.o handlers.*.~* readTrace.o readTrace.*.~* Makefile.~* *.o otf2profile
make[2]: Leaving directory `/storage/users/khuck/src/tau2/utils/otf2profile'
cd opari2 ; /bin/rm -rf _build
cd ebs2otf ; make clean
make[2]: Entering directory `/storage/users/khuck/src/tau2/utils/ebs2otf'
rm -f OTF_CopyHandler.h OTF_FileManager.h OTF_inttypes.h OTF_Reader.h OTF_Writer.h OTF_Definitions.h OTF_Filenames.h OTF_inttypes_unix.h OTF_RStream.h OTF_WStream.h OTF_Errno.h otf.h OTF_MasterControl.h OTF_Version.h OTF_File.h OTF_HandlerArray.h OTF_RBuffer.h OTF_WBuffer.h OTF_KeyValue.h ebs2otf.pm ebs2otf_wrap.c *.o *~ 
rm -f ebs2otf.so
make[2]: Leaving directory `/storage/users/khuck/src/tau2/utils/ebs2otf'
make[1]: Leaving directory `/storage/users/khuck/src/tau2/utils'
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/Profile'
Makefile:538: warning: overriding recipe for target `/home/users/khuck/src/tau2/x86_64/lib/'
Makefile:493: warning: ignoring old recipe for target `/home/users/khuck/src/tau2/x86_64/lib/'
/bin/rm -rf *.ii *.ti ti_files cxx_repository ii_files rii_files *.a *.o *.so  
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/Profile'
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/wrappers/taupreload'
/bin/rm -f taupreload.o libTAU-preload.so dl_auditor.o libTAU-dl-auditor.so
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/wrappers/taupreload'
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/wrappers/memory'
/bin/rm -f libTauMemoryWrap.a libTAU-memorywrap.so dynamic.o memory_wrapper_dynamic.o static.o memory_wrapper_static.o 
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/wrappers/memory'
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/wrappers/cuda'
/bin/rm -f cudart_wrap.o cuda_wrap.o libTAU-CUDArt.so libTAU-CUDA.so
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/wrappers/cuda'
make[1]: Entering directory `/storage/users/khuck/src/tau2/utils/tau_cupti_avail'
/bin/rm -f tau_cupti_avail.o tau_cupti_avail  
make[1]: Leaving directory `/storage/users/khuck/src/tau2/utils/tau_cupti_avail'
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/wrappers/opencl'
/bin/rm -f cl_wrap.o libTAU-OpenCL.so  
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/wrappers/opencl'
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/wrappers/pthread'
/bin/rm -f pthread_wrap_preload.o pthread_wrap_ld.o libTauPthreadWrap.a  libTAU-pthread.so 
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/wrappers/pthread'
make[1]: Entering directory `/storage/users/khuck/src/tau2/utils/otf2profile'
rm -f trace2profile/trace2profile  handlers.o handlers.*.~* readTrace.o readTrace.*.~* Makefile.~* *.o otf2profile
make[1]: Leaving directory `/storage/users/khuck/src/tau2/utils/otf2profile'
make[1]: Entering directory `/storage/users/khuck/src/tau2/plugins'
make[2]: Entering directory `/storage/users/khuck/src/tau2/plugins/testplugins'
/bin/rm -rf *.o libtau_plugin_phases.so libtau_plugin_function_registration_complete.so libtau_plugin_atomic_event_trigger.so libtau_plugin_atomic_event_registration_complete.so libtau_plugin_end_of_execution.so libtau_plugin_interrupt_trigger.so
make[2]: Leaving directory `/storage/users/khuck/src/tau2/plugins/testplugins'
make[2]: Entering directory `/storage/users/khuck/src/tau2/plugins/examples'
/bin/rm -rf *.o libTAU-memory-usage-async.so libTAU-emulate-profiles-analysis-async.so libTAU-load-balance-async.so libTAU-analyze-node-profiles.so libTAU-analyze-node-profiles-async.so libTAU-filter-plugin.so libTAU-mpit-recommend-sharp-usage-plugin.so libTAU-mpit-mvapich-free_unused_vbufs.so libTAU-sos-plugin.so libTAU-thread-summary-plugin.so libTAU-selective-tracing.so libTAU-snapshot-trigger.so libTAU-mpit-exchange-data.so libTAU-analyze-profiles.so libTAU-load-balance.so libTAU-memory-usage-async.so libTAU-adios2-plugin.so libTAU-adios2-trace-plugin.so libTAU-atomic-trigger.so libTAU-adios2-trace-plugin.so libTAU-null-plugin.so libTAU-papi-components-plugin.so
make[2]: Leaving directory `/storage/users/khuck/src/tau2/plugins/examples'
make[1]: Leaving directory `/storage/users/khuck/src/tau2/plugins'
make[1]: Entering directory `/storage/users/khuck/src/tau2/examples/instrument'
/bin/rm -f simple.o simple
make[1]: Leaving directory `/storage/users/khuck/src/tau2/examples/instrument'
make[1]: Entering directory `/storage/users/khuck/src/tau2/examples/threads'
/bin/rm -f hello.o hello
make[1]: Leaving directory `/storage/users/khuck/src/tau2/examples/threads'
make[1]: Entering directory `/storage/users/khuck/src/tau2/examples/cthreads'
/bin/rm -f hello.o hello
make[1]: Leaving directory `/storage/users/khuck/src/tau2/examples/cthreads'
make[1]: Entering directory `/storage/users/khuck/src/tau2/examples/fortran'
/bin/rm -f hello.o hello
make[1]: Leaving directory `/storage/users/khuck/src/tau2/examples/fortran'
make[1]: Entering directory `/storage/users/khuck/src/tau2/examples/f90'
/bin/rm -f cubes.o cubes
make[1]: Leaving directory `/storage/users/khuck/src/tau2/examples/f90'
touch .clean
Determining Configuration...
System previously configured as a x86_64
*********** RECURSIVELY MAKING SUBDIRECTORIES ***********
*** COMPILING src/TraceInput DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/TraceInput'
g++   -I/home/users/khuck/src/tau2/include  -O2 -g -I. -c TAU_tf.cpp
g++   -I/home/users/khuck/src/tau2/include  -O2 -g -I. -c TAU_Cwrapper.cpp
g++   -I/home/users/khuck/src/tau2/include  -O2 -g -I. -c TAU_tf_writer.cpp
ar rcv  libTAU_traceinput-papi-pthread-cupti.a TAU_tf.o TAU_Cwrapper.o TAU_tf_writer.o 
a - TAU_tf.o
a - TAU_Cwrapper.o
a - TAU_tf_writer.o
echo "Built" libTAU_traceinput-papi-pthread-cupti.a
Built libTAU_traceinput-papi-pthread-cupti.a
Installing libTAU_traceinput-papi-pthread-cupti.a in /home/users/khuck/src/tau2/x86_64/lib
/bin/cp libTAU_traceinput-papi-pthread-cupti.a /home/users/khuck/src/tau2/x86_64/lib
/bin/rm -rf /home/users/khuck/src/tau2/x86_64/lib/libTAU_tf.a
cd /home/users/khuck/src/tau2/x86_64/lib && ln -s libTAU_traceinput-papi-pthread-cupti.a libTAU_tf.a
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/TraceInput'
*** COMPILING utils DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/utils'
g++   -O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC   -c pprof.cpp
g++   -O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC   -c function_data.cpp
g++   -O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC   -c user_event_data.cpp
g++   -O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC   -c tau_reduce.cpp
g++   -O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC   -c pprof_elem.cpp
gcc   -O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC      -c tau_merge.c
g++   -O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC    -c tau_events.cpp
gcc   -O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC      tau_convert.c -o tau_convert -lm 
cd opari ; make opari
cd trace2profile; make "MAKE=make" "CFLAGS=-O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC  "
g++   -O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC      tau2otf2.cpp -c -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include
g++   -O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC   -std=c++11  tau_trace2json.cpp -c 
g++    -O2 -g -I../include  -w         -DTAU_USE_SIZE_INSTEAD_OF_SIZEOF  -I/include -c tau_selectfile.cpp 
g++    -O2 -g -I../include  -w         -DTAU_USE_SIZE_INSTEAD_OF_SIZEOF  -DTAU_DYNINST -DTAU_DYNINST41PLUS  -I/include -c tau_selective.dyn.cpp -o tau_selective_dyn.o
g++    -O2 -g -I../include  -w         -DTAU_USE_SIZE_INSTEAD_OF_SIZEOF  -DTAU_DYNINST -DTAU_DYNINST41PLUS -I/include -c tau_instrument.dyn.cpp -o tau_instrument.dyn.o
make[2]: Entering directory `/storage/users/khuck/src/tau2/utils/opari'
g++   -O2 -g -c -o opari.o opari.cc
g++   -O2 -g -c -o process_c.o process_c.cc
g++   -O2 -g -c -o process_f.o process_f.cc
make[2]: Entering directory `/storage/users/khuck/src/tau2/utils/trace2profile'
g++   -O2 -g -I/home/users/khuck/src/tau2/include -I. -c handlers.cpp
g++   -O2 -g -c -o process_omp.o process_omp.cc
g++   -O2 -g -I/home/users/khuck/src/tau2/include -I. -c readTrace.cpp
g++   -O2 -g -c -o ompragma.o ompragma.cc
g++   -O2 -g -I/home/users/khuck/src/tau2/include -I. -c trace2profile.cpp
g++   -O2 -g -c -o ompragma_c.o ompragma_c.cc
g++   -O2 -g -c -o ompragma_f.o ompragma_f.cc
g++   -O2 -g -c -o ompregion.o ompregion.cc
g++   -O2 -g -c -o handler.o handler.cc
Installing tau_convert in /home/users/khuck/src/tau2/x86_64/bin
if [ -d /home/users/khuck/src/tau2/x86_64/bin ] ; then true; \
                   else mkdir /home/users/khuck/src/tau2/x86_64/bin ;fi
/bin/cp tau_convert /home/users/khuck/src/tau2/x86_64/bin
g++   -O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC   tau_merge.o tau_events.o -o tau_merge -lm 
Installing tau_merge in /home/users/khuck/src/tau2/x86_64/bin
if [ -d /home/users/khuck/src/tau2/x86_64/bin ] ; then true; \
                   else mkdir /home/users/khuck/src/tau2/x86_64/bin ;fi
/bin/cp tau_merge /home/users/khuck/src/tau2/x86_64/bin
g++   -O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC   tau_reduce.o pprof_elem.o -o tau_reduce -lm 
CFLAGS -O2 -g -I../include -w -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC  LEXTRAUTIL 
Installing tau_reduce in /home/users/khuck/src/tau2/x86_64/bin
if [ -d /home/users/khuck/src/tau2/x86_64/bin ] ; then true; \
	  else mkdir /home/users/khuck/src/tau2/x86_64/bin ;fi
/bin/cp tau_reduce /home/users/khuck/src/tau2/x86_64/bin
g++   -O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC   pprof.o user_event_data.o function_data.o -o pprof -lm 
Installing pprof in /home/users/khuck/src/tau2/x86_64/bin
if [ -d /home/users/khuck/src/tau2/x86_64/bin ] ; then true; \
                   else mkdir /home/users/khuck/src/tau2/x86_64/bin ;fi
/bin/cp pprof /home/users/khuck/src/tau2/x86_64/bin
g++    tau_selectfile.o tau_selective_dyn.o tau_instrument.dyn.o -o tau_selectfile  -lm  -O2 -g
g++   -O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC   tau2otf2.o -o tau2otf2 -lm  -L/home/users/khuck/src/tau2/x86_64/otf2-gcc/lib64 -L/home/users/khuck/src/tau2/x86_64/otf2-gcc/lib -lotf2 -L/home/users/khuck/src/tau2/x86_64/lib -lTAU_traceinput-papi-pthread-cupti -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/otf2-gcc/lib -L/home/users/khuck/src/tau2/x86_64/otf2-gcc/src -lrt  -lz
g++   -O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC   tau_trace2json.o -o tau_trace2json -lm -L/home/users/khuck/src/tau2/x86_64/lib -lTAU_traceinput-papi-pthread-cupti 
Installing tau_selectfile in /home/users/khuck/src/tau2/x86_64/bin
if [ -d /home/users/khuck/src/tau2/x86_64/bin ] ; then true; \
                   else mkdir /home/users/khuck/src/tau2/x86_64/bin ;fi
/bin/cp tau_selectfile /home/users/khuck/src/tau2/x86_64/bin
Installing tau_trace2json in /home/users/khuck/src/tau2/x86_64/bin
if [ -d /home/users/khuck/src/tau2/x86_64/bin ] ; then true; \
                   else mkdir /home/users/khuck/src/tau2/x86_64/bin ;fi
/bin/cp tau_trace2json /home/users/khuck/src/tau2/x86_64/bin
Installing tau2otf2 in /home/users/khuck/src/tau2/x86_64/bin
if [ -d /home/users/khuck/src/tau2/x86_64/bin ] ; then true; \
                   else mkdir /home/users/khuck/src/tau2/x86_64/bin ;fi 
/bin/rm -f /home/users/khuck/src/tau2/x86_64/bin/tau2otf
/bin/cp tau2otf2 /home/users/khuck/src/tau2/x86_64/bin
ln -s /home/users/khuck/src/tau2/x86_64/bin/tau2otf2 /home/users/khuck/src/tau2/x86_64/bin/tau2otf
g++   -O2 -g opari.o process_c.o process_f.o process_omp.o ompragma.o ompragma_c.o ompragma_f.o ompregion.o handler.o  -o opari
g++   -O2 -g -I/home/users/khuck/src/tau2/include -I. -o trace2profile handlers.o readTrace.o trace2profile.o -L/home/users/khuck/src/tau2/x86_64/lib -lTAU_traceinput-papi-pthread-cupti
make[2]: Leaving directory `/storage/users/khuck/src/tau2/utils/opari'
Installing opari/opari in /home/users/khuck/src/tau2/x86_64/bin
if [ -d /home/users/khuck/src/tau2/x86_64/bin ] ; then true; \
                   else mkdir /home/users/khuck/src/tau2/x86_64/bin ;fi
/bin/cp opari/opari /home/users/khuck/src/tau2/x86_64/bin
make[2]: Leaving directory `/storage/users/khuck/src/tau2/utils/trace2profile'
Installing trace2profile/trace2profile in /home/users/khuck/src/tau2/x86_64/bin
if [ -d /home/users/khuck/src/tau2/x86_64/bin ] ; then true; \
                   else mkdir /home/users/khuck/src/tau2/x86_64/bin ;fi
/bin/cp trace2profile/trace2profile /home/users/khuck/src/tau2/x86_64/bin
make[1]: Leaving directory `/storage/users/khuck/src/tau2/utils'
*** COMPILING src/Profile DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/Profile'
Makefile:538: warning: overriding recipe for target `/home/users/khuck/src/tau2/x86_64/lib/'
Makefile:493: warning: ignoring old recipe for target `/home/users/khuck/src/tau2/x86_64/lib/'
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI             -I/packages/cuda/9.2/extras/CUPTI/include -I/packages/cuda/9.2/include -c Profiler.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI           -c UserEvent.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI           -c FunctionInfo.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI           -I/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/include -I/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/include/extra -c TauKokkos.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI            -c RtsLayer.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI            -c RtsThread.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI              -c TauCAPI.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI            -c TauFAPI.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI           -c TauMapping.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI           -c TauHooks.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI           -c TauHandler.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI           -c TauMemory.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI            -c TauMetaData.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI            -c TauEnv.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI            -c TauInit.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI            -c Comp_intel9.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI            -c Comp_pgi.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI           -c Comp_xl.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI           -I/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/include -I/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/include/extra -c Comp_gnu.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI           -c TauCallPath.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI             -c -o TauBackTrace.o TauBackTrace.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI           -c TauXML.cpp
g++     -std=c++11 -DTAU_USE_STDCXX11  -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI           -c TauUtil.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI           -c TauSnapshot.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI            -c TauUnify.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI            -c TauCollate.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI            -c TauMonCommon.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI             -c TauMonMrnet.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI           -c TauCallSite.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI            -c TauGenericAPI.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI            -c Tracer.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI           -I/packages/cuda/9.2/extras/CUPTI/include -I/packages/cuda/9.2/include -c TauMetrics.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI           -I/packages/cuda/9.2/extras/CUPTI/include -I/packages/cuda/9.2/include -c TauReadMetrics.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI           -c PthreadLayer.cpp
gcc       -DTAU_LIBRARY_SOURCE   -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include -fPIC  -DCUPTI      -c -o TauWrapSyscalls.o TauWrapSyscalls.c
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI           -c PapiLayer.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI           -c TauKojakOpariDisable.cpp
gcc -c -fPIC  -O2 -g TauLinuxTimers.c
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI            -c TauSampling.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI           -c TauSampling_hpctoolkit.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI           -c TauSampling_stackwalker.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI           -c TauSampling_libunwind.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI           -c TauMmapMemMgr.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI           -c TauIoWrap.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI           -c TauCompensate.cpp
g++ -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include -fPIC  -DCUPTI        -g -I/packages/cuda/9.2/extras/CUPTI/include -I/packages/cuda/9.2/include -c CuptiLayer.cpp
g++ -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include -fPIC  -DCUPTI        -g -I/packages/cuda/9.2/extras/CUPTI/include -I/packages/cuda/9.2/include -I/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/include -I/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/include/extra -c CudaSass.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI            -c TauProfileMerge.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI            -c TauMetaDataMerge.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI             -c TracerOTF2.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI             -c TauCollectives.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI           -c TauCaliper.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI           -I/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/include -I/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/include/extra -c TauBfd.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI           -c TauDisable.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI           -I/packages/cuda/9.2/include -g -c TauGpuAdapterOpenCL.cpp
g++     -DTAU_GPU -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI           -c TauGpu.cpp
g++ -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include -fPIC  -DCUPTI        -fpermissive  -g -I/packages/cuda/9.2/extras/CUPTI/include -I/packages/cuda/9.2/include -I/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/include -I/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/include/extra -c TauGpuAdapterCUDA.cpp
g++ -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include -fPIC  -DCUPTI        -g -I/packages/cuda/9.2/extras/CUPTI/include  -I/packages/cuda/9.2/include -I/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/include -I/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/include/extra -c CuptiActivity.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI           -g -I/packages/cuda/9.2/extras/CUPTI/include -I/packages/cuda/9.2/include -I/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/include -I/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/include/extra -c TauGpuAdapterCupti.cpp
g++     -shared  	 -o   libTauDisable.so  TauDisable.o TauKojakOpariDisable.o
ar rcv  libTauDisable.a TauDisable.o TauKojakOpariDisable.o
a - TauDisable.o
a - TauKojakOpariDisable.o
echo "Built" libTauDisable.a
Built libTauDisable.a
Installing libTauDisable.a libTauDisable.so in /home/users/khuck/src/tau2/x86_64/lib
/bin/cp libTauDisable.a libTauDisable.so /home/users/khuck/src/tau2/x86_64/lib
cd /home/users/khuck/src/tau2/x86_64/lib
cd /home/users/khuck/src/tau2/x86_64/lib/shared-disable ; rm -f libTAU.so TAU.dll
cd /home/users/khuck/src/tau2/x86_64/lib/shared-disable ; /bin/ln -sf ../libTauDisable.so libTAU.so
cd /home/users/khuck/src/tau2/x86_64/lib/shared-disable ; /bin/ln -sf ../libTauDisable.so TAU.dll
ar rcv  libtau-papi-pthread-cupti.a Profiler.o UserEvent.o FunctionInfo.o TauKokkos.o RtsLayer.o RtsThread.o TauCAPI.o TauFAPI.o TauMapping.o TauHooks.o TauHandler.o TauMemory.o TauMetaData.o TauEnv.o TauInit.o Comp_intel9.o Comp_pgi.o Comp_xl.o Comp_gnu.o TauCallPath.o TauBackTrace.o TauXML.o TauUtil.o TauSnapshot.o TauUnify.o TauCollate.o TauMonCommon.o TauMonMrnet.o TauCallSite.o TauGenericAPI.o  Tracer.o TauMetrics.o TauReadMetrics.o PthreadLayer.o TauWrapSyscalls.o         PapiLayer.o 	             TauKojakOpariDisable.o   TauLinuxTimers.o         TauSampling.o TauSampling_hpctoolkit.o TauSampling_stackwalker.o TauSampling_libunwind.o TauMmapMemMgr.o  TauIoWrap.o TauCompensate.o      CuptiLayer.o CudaSass.o     TauProfileMerge.o TauMetaDataMerge.o    TracerOTF2.o TauCollectives.o  TauCaliper.o     TauBfd.o   
a - Profiler.o
a - UserEvent.o
a - FunctionInfo.o
a - TauKokkos.o
a - RtsLayer.o
a - RtsThread.o
a - TauCAPI.o
a - TauFAPI.o
a - TauMapping.o
a - TauHooks.o
a - TauHandler.o
a - TauMemory.o
a - TauMetaData.o
a - TauEnv.o
a - TauInit.o
a - Comp_intel9.o
a - Comp_pgi.o
a - Comp_xl.o
a - Comp_gnu.o
a - TauCallPath.o
a - TauBackTrace.o
a - TauXML.o
a - TauUtil.o
a - TauSnapshot.o
a - TauUnify.o
a - TauCollate.o
a - TauMonCommon.o
a - TauMonMrnet.o
a - TauCallSite.o
a - TauGenericAPI.o
a - Tracer.o
a - TauMetrics.o
a - TauReadMetrics.o
a - PthreadLayer.o
a - TauWrapSyscalls.o
a - PapiLayer.o
a - TauKojakOpariDisable.o
a - TauLinuxTimers.o
a - TauSampling.o
a - TauSampling_hpctoolkit.o
a - TauSampling_stackwalker.o
a - TauSampling_libunwind.o
a - TauMmapMemMgr.o
a - TauIoWrap.o
a - TauCompensate.o
a - CuptiLayer.o
a - CudaSass.o
a - TauProfileMerge.o
a - TauMetaDataMerge.o
a - TracerOTF2.o
a - TauCollectives.o
a - TauCaliper.o
a - TauBfd.o
echo "Built" libtau-papi-pthread-cupti.a
Built libtau-papi-pthread-cupti.a
g++     -shared  	 -o  libTAUsh-papi-pthread-cupti.so Profiler.o UserEvent.o FunctionInfo.o TauKokkos.o RtsLayer.o RtsThread.o TauCAPI.o TauFAPI.o TauMapping.o TauHooks.o TauHandler.o TauMemory.o TauMetaData.o TauEnv.o TauInit.o Comp_intel9.o Comp_pgi.o Comp_xl.o Comp_gnu.o TauCallPath.o TauBackTrace.o TauXML.o TauUtil.o TauSnapshot.o TauUnify.o TauCollate.o TauMonCommon.o TauMonMrnet.o TauCallSite.o TauGenericAPI.o  Tracer.o TauMetrics.o TauReadMetrics.o PthreadLayer.o TauWrapSyscalls.o         PapiLayer.o 	             TauKojakOpariDisable.o   TauLinuxTimers.o         TauSampling.o TauSampling_hpctoolkit.o TauSampling_stackwalker.o TauSampling_libunwind.o TauMmapMemMgr.o  TauIoWrap.o TauCompensate.o      CuptiLayer.o CudaSass.o     TauProfileMerge.o TauMetaDataMerge.o    TracerOTF2.o TauCollectives.o  TauCaliper.o     TauBfd.o   -L/packages/cuda/9.2/include/../lib64 -lcudart -L/packages/cuda/9.2/extras/CUPTI/include/../lib64 -lcupti -L/packages/cuda/9.2/include/../lib       -lpthread -ldl	        -L/packages/papi/5.7.0/lib/ -L/packages/papi/5.7.0/lib64/ -lpapi     -Wl,-rpath,/packages/papi/5.7.0/lib   -L/packages/papi/5.7.0/lib/ -L/packages/papi/5.7.0/lib64/ -lpapi   -lpthread -ld                -L/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib -L/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib64 -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib64 -lbfd -liberty -lz -ldl       -Wl,--export-dynamic  -lrt -L/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/lib -lunwind -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/lib -Wl,-rpath=/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/lib        -L/packages/cuda/9.2/extras/CUPTI//lib64 -Wl,-rpath,/packages/cuda/9.2/extras/CUPTI//lib64 -lcupti -L/packages/cuda/9.2//lib64/stubs -lcuda -L/packages/cuda/9.2//lib64  -Wl,-rpath,/packages/cuda/9.2//lib64          -L/home/users/khuck/src/tau2/x86_64/otf2-gcc/lib -lotf2 -lotf2 -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/otf2-gcc/lib   -L/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/lib -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/lib -ldwarf -lz -lelf   
Installing libtau-papi-pthread-cupti.a in /home/users/khuck/src/tau2/x86_64/lib
/bin/cp libtau-papi-pthread-cupti.a /home/users/khuck/src/tau2/x86_64/lib
/bin/cp /home/users/khuck/src/tau2/include/Makefile /home/users/khuck/src/tau2/x86_64/lib/Makefile.tau-papi-pthread-cupti
Installing libTAUsh-papi-pthread-cupti.so in /home/users/khuck/src/tau2/x86_64/lib
/bin/cp libTAUsh-papi-pthread-cupti.so /home/users/khuck/src/tau2/x86_64/lib/
/bin/rm -rf /home/users/khuck/src/tau2/x86_64/lib/libTAU.so /home/users/khuck/src/tau2/x86_64/lib/TAU.dll
cd /home/users/khuck/src/tau2/x86_64/lib && /bin/ln -sf libTAUsh-papi-pthread-cupti.so libTAU.so
cd /home/users/khuck/src/tau2/x86_64/lib && /bin/ln -sf libTAUsh-papi-pthread-cupti.so TAU.dll
cd /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti ; rm -f libTAU.so TAU.dll
cd /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti ; /bin/ln -sf ../libTAUsh-papi-pthread-cupti.so libTAU.so
cd /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti ; /bin/ln -sf ../libTAUsh-papi-pthread-cupti.so TAU.dll
ls /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti
libTAU.so  TAU.dll
g++     -shared  	 -o  libTAU-OCLci.so  TauGpuAdapterOpenCL.o TauGpu.o  \
	-L/home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti -lTAU -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti   -lpthread
g++     -shared  	 -o  libTAU-CudaQP.so  TauGpuAdapterCUDA.o TauGpu.o  \
	-L/home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti -lTAU -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti 
g++ -shared  	 -o  libTAU-CUact.so  CuptiActivity.o  TauGpuAdapterCupti.o TauGpu.o  \
	-L/home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti -lTAU -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti 
g++     -shared  	 -o  libTAU-CUpti.so  TauGpuAdapterCupti.o TauGpu.o  \
	-L/home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti -lTAU -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti 
echo "Built" libTAU-CUpti.so 
Built libTAU-CUpti.so
Installing libTAU-CUpti.so in /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti
echo "Built" libTAU-CudaQP.so 
Installing libTAU-OCLci.so in /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti
Built libTAU-CudaQP.so
Installing libTAU-CudaQP.so in /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti
echo "Built" libTAU-CUact.so 
Built libTAU-CUact.so
Installing libTAU-CUact.so in /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/Profile'
*** COMPILING src/wrappers/taupreload DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/wrappers/taupreload'
gcc       -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI    -c taupreload.c
gcc       -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI    -c dl_auditor.c
gcc       -lc -ldl -shared  	         -o libTAU-dl-auditor.so dl_auditor.o -ldl
gcc       -shared  	         -o libTAU-preload.so taupreload.o  -L/home/users/khuck/src/tau2/x86_64/lib -lTAU -Wl,-rpath,/packages/papi/5.7.0/lib   -L/packages/papi/5.7.0/lib/ -L/packages/papi/5.7.0/lib64/ -lpapi   -lpthread -ldl	                -L/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib -L/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib64 -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib64 -lbfd -liberty -lz -ldl       -Wl,--export-dynamic  -lrt -L/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/lib -lunwind -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/lib -Wl,-rpath=/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/lib        -L/packages/cuda/9.2/extras/CUPTI//lib64 -Wl,-rpath,/packages/cuda/9.2/extras/CUPTI//lib64 -lcupti -L/packages/cuda/9.2//lib64/stubs -lcuda -L/packages/cuda/9.2//lib64  -Wl,-rpath,/packages/cuda/9.2//lib64          -L/home/users/khuck/src/tau2/x86_64/otf2-gcc/lib -lotf2 -lotf2 -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/otf2-gcc/lib   -L/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/lib -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/lib -ldwarf -lz -lelf  -ldl
if [ "XlibTAU-preload.so libTAU-dl-auditor.so" != "X" ]; then mkdir -p /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti && cp libTAU-preload.so libTAU-dl-auditor.so /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti; fi 
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/wrappers/taupreload'
*** COMPILING src/wrappers/memory DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/wrappers/memory'
gcc       -c -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI  -O2 -g  -I/home/users/khuck/src/tau2/src/wrappers/memory  memory_wrapper.c -o static.o
gcc       -c -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI  -O2 -g  -I/home/users/khuck/src/tau2/src/wrappers/memory  memory_wrapper_static.c -o memory_wrapper_static.o 
gcc       -c -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI  -O2 -g  -I/home/users/khuck/src/tau2/src/wrappers/memory  -DTAU_MEMORY_WRAPPER_DYNAMIC=1 memory_wrapper.c -o dynamic.o
gcc       -c -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -DCUPTI  -O2 -g  -I/home/users/khuck/src/tau2/src/wrappers/memory  memory_wrapper_dynamic.c -o memory_wrapper_dynamic.o 
ar rcv libTauMemoryWrap.a static.o memory_wrapper_static.o
a - static.o
a - memory_wrapper_static.o
if [ "XlibTauMemoryWrap.a" != "X" ]; then mkdir -p /home/users/khuck/src/tau2/x86_64/lib/static-papi-pthread-cupti && cp libTauMemoryWrap.a /home/users/khuck/src/tau2/x86_64/lib/static-papi-pthread-cupti; fi
gcc       -shared  	         -o libTAU-memorywrap.so dynamic.o memory_wrapper_dynamic.o  -L/home/users/khuck/src/tau2/x86_64/lib -lTAU -Wl,-rpath,/packages/papi/5.7.0/lib   -L/packages/papi/5.7.0/lib/ -L/packages/papi/5.7.0/lib64/ -lpapi   -lpthread -ldl	                -L/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib -L/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib64 -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib64 -lbfd -liberty -lz -ldl       -Wl,--export-dynamic  -lrt -L/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/lib -lunwind -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/lib -Wl,-rpath=/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/lib        -L/packages/cuda/9.2/extras/CUPTI//lib64 -Wl,-rpath,/packages/cuda/9.2/extras/CUPTI//lib64 -lcupti -L/packages/cuda/9.2//lib64/stubs -lcuda -L/packages/cuda/9.2//lib64  -Wl,-rpath,/packages/cuda/9.2//lib64          -L/home/users/khuck/src/tau2/x86_64/otf2-gcc/lib -lotf2 -lotf2 -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/otf2-gcc/lib   -L/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/lib -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/lib -ldwarf -lz -lelf  -ldl
if [ "XlibTAU-memorywrap.so" != "X" ]; then mkdir -p /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti && cp libTAU-memorywrap.so /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti; fi
mkdir -p /home/users/khuck/src/tau2/x86_64/lib/wrappers/memory_wrapper
cp link_options.tau /home/users/khuck/src/tau2/x86_64/lib/wrappers/memory_wrapper
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/wrappers/memory'
*** COMPILING src/wrappers/cuda DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/wrappers/cuda'
g++ -g -fPIC  -DCUPTI  -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include -fPIC  -I/home/users/khuck/src/tau2/include -I. -fpermissive  -I/packages/cuda/9.2/include -c cuda_wrap.cpp -o cuda_wrap.o
g++ -g -fPIC  -DCUPTI  -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include -fPIC  -I/home/users/khuck/src/tau2/include -I. -fpermissive  -I/packages/cuda/9.2/include -c cudart_wrap.cpp -o cudart_wrap.o
g++ -g -shared  	         -o libTAU-CUDA.so cuda_wrap.o -L/home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti -lTAU -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti  -ldl -L/home/users/khuck/src/tau2/x86_64/lib/shared
g++ -g -shared  	         -o libTAU-CUDArt.so cudart_wrap.o -L/home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti -lTAU -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti  -ldl -L/home/users/khuck/src/tau2/x86_64/lib/shared
if [ "XlibTAU-CUDA.so libTAU-CUDArt.so" != "X" ]; then mkdir -p /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti && cp libTAU-CUDA.so libTAU-CUDArt.so /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti; fi 
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/wrappers/cuda'
*** COMPILING utils/tau_cupti_avail DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/utils/tau_cupti_avail'
g++ -O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC   -I/packages/cuda/9.2/include -I/packages/cuda/9.2/extras/CUPTI/include -I/home/users/khuck/src/tau2/include -c tau_cupti_avail.cpp
g++   -o tau_cupti_avail tau_cupti_avail.o -L/home/users/khuck/src/tau2/x86_64/lib -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti   -L/home/users/khuck/src/tau2/x86_64/lib -lTAUsh-papi-pthread-cupti -Wl,-rpath,/packages/papi/5.7.0/lib   -L/packages/papi/5.7.0/lib/ -L/packages/papi/5.7.0/lib64/ -lpapi   -lpthread -ldl	                -L/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib -L/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib64 -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib64 -lbfd -liberty -lz -ldl       -Wl,--export-dynamic  -lrt -L/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/lib -lunwind -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/lib -Wl,-rpath=/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/lib        -L/packages/cuda/9.2/extras/CUPTI//lib64 -Wl,-rpath,/packages/cuda/9.2/extras/CUPTI//lib64 -lcupti -L/packages/cuda/9.2//lib64/stubs -lcuda -L/packages/cuda/9.2//lib64  -Wl,-rpath,/packages/cuda/9.2//lib64          -L/home/users/khuck/src/tau2/x86_64/otf2-gcc/lib -lotf2 -lotf2 -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/otf2-gcc/lib   -L/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/lib -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/lib -ldwarf -lz -lelf   -ldl /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti/libTAU-CUact.so  -lcuda -O2 -g -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/lib
Installing tau_cupti_avail in /home/users/khuck/src/tau2/x86_64/bin
if [ -d /home/users/khuck/src/tau2/x86_64/bin ] ; then true; \
                   else mkdir /home/users/khuck/src/tau2/x86_64/bin ;fi
/bin/cp tau_cupti_avail  /home/users/khuck/src/tau2/x86_64/bin
make[1]: Leaving directory `/storage/users/khuck/src/tau2/utils/tau_cupti_avail'
*** COMPILING src/wrappers/opencl DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/wrappers/opencl'
g++   -g -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -I/home/users/khuck/src/tau2/include -O2 -g -I/packages/cuda/9.2/include -c cl_wrap.cpp -o cl_wrap.o
cl_wrap.cpp:15:14: fatal error: demangle.h: No such file or directory
 #    include <demangle.h>
              ^~~~~~~~~~~~
compilation terminated.
make[1]: *** [cl_wrap.o] Error 1
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/wrappers/opencl'
make: *** [install] Error 2
[khuck@delphi tau2]$ locate demangle.h
[khuck@delphi tau2]$ ls x86_64/
bin/                   libdwarf-clang/        libunwind-1.3.1-gcc/   
binutils-2.23.2/       libdwarf-gcc/          otf2-clang/            
lib/                   libunwind-1.3.1-clang/ otf2-gcc/              
[khuck@delphi tau2]$ ls x86_64/binutils-2.23.2/include/
alloca-conf.h   dwarf2.h           elf-linux-core.h   libbfd.h      pef.h
ansidecl.h      dyn-string.h       elf-nacl.h         libbfd-in.h   pef-traceback.h
aout            ecoffswap.h        elf-vxworks.h      libcoff.h     peicode.h
aoutf1.h        elf                elfxx-aarch64.h    libcoff-in.h  plugin-api.h
aout-target.h   elf32-avr.h        elfxx-ia64.h       libecoff.h    plugin.h
aoutx.h         elf32-dlx.h        elfxx-mips.h       libhppa.h     progress.h
arc-plt.h       elf32-hppa.h       elfxx-sparc.h      libiberty.h   safe-ctype.h
bfd.h           elf32-m68hc1x.h    elfxx-target.h     libieee.h     sha1.h
bfd-in2.h       elf32-metag.h      elfxx-tilegx.h     libnlm.h      simple-object.h
bfd-in3.h       elf32-nds32.h      environ.h          liboasys.h    som
bfd-in.h        elf32-nios2.h      fibheap.h          libpei.h      som.h
bfdlink.h       elf32-ppc.h        filenames.h        libxcoff.h    sort.h
bfd_stdint.h    elf32-rx.h         floatformat.h      longlong.h    splay-tree.h
bfdver.h        elf32-score.h      fnmatch.h          lto-symtab.h  symcat.h
binary-io.h     elf32-sh64.h       fopen-bin.h        mach-o        sysdep.h
bout.h          elf32-sh-relocs.h  fopen-same.h       mach-o.h      targmatch.h
cgen            elf32-spu.h        fopen-vms.h        MAINTAINERS   timeval-utils.h
ChangeLog       elf32-target.h     freebsd.h          md5.h         version.h
ChangeLog-0415  elf32-tic6x.h      gcc-c-fe.def       netbsd.h      vms
ChangeLog-9103  elf32-tilegx.h     gcc-c-interface.h  nlm           vms.h
coff            elf32-tilepro.h    gcc-interface.h    nlmcode.h     vtv-change-permission.h
coff-bfd.h      elf32-xgate.h      gdb                nlmswap.h     xregex2.h
coffcode.h      elf64-hppa.h       genlink.h          nlm-target.h  xregex.h
coffswap.h      elf64-ppc.h        getopt.h           ns32k.h       xsym.h
config.h        elf64-target.h     go32stub.h         oasys.h       xtensa-config.h
COPYING         elf64-tilegx.h     hashtab.h          objalloc.h    xtensa-isa.h
COPYING3        elf-bfd.h          hp-symtab.h        obstack.h     xtensa-isa-internal.h
demangle.h      elfcode.h          ieee.h             opcode
dis-asm.h       elfcore.h          leb128.h           os9k.h
dwarf2.def      elf-hppa.h         libaout.h          partition.h
[khuck@delphi tau2]$ make install
Determining Configuration...
System previously configured as a x86_64
*********** RECURSIVELY MAKING SUBDIRECTORIES ***********
*** COMPILING src/TraceInput DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/TraceInput'
make[1]: Nothing to be done for `install'.
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/TraceInput'
*** COMPILING utils DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/utils'
make[1]: Nothing to be done for `install'.
make[1]: Leaving directory `/storage/users/khuck/src/tau2/utils'
*** COMPILING src/Profile DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/Profile'
Makefile:538: warning: overriding recipe for target `/home/users/khuck/src/tau2/x86_64/lib/'
Makefile:493: warning: ignoring old recipe for target `/home/users/khuck/src/tau2/x86_64/lib/'
make[1]: Nothing to be done for `install'.
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/Profile'
*** COMPILING src/wrappers/taupreload DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/wrappers/taupreload'
if [ "XlibTAU-preload.so libTAU-dl-auditor.so" != "X" ]; then mkdir -p /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti && cp libTAU-preload.so libTAU-dl-auditor.so /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti; fi 
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/wrappers/taupreload'
*** COMPILING src/wrappers/memory DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/wrappers/memory'
if [ "XlibTauMemoryWrap.a" != "X" ]; then mkdir -p /home/users/khuck/src/tau2/x86_64/lib/static-papi-pthread-cupti && cp libTauMemoryWrap.a /home/users/khuck/src/tau2/x86_64/lib/static-papi-pthread-cupti; fi
if [ "XlibTAU-memorywrap.so" != "X" ]; then mkdir -p /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti && cp libTAU-memorywrap.so /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti; fi
mkdir -p /home/users/khuck/src/tau2/x86_64/lib/wrappers/memory_wrapper
cp link_options.tau /home/users/khuck/src/tau2/x86_64/lib/wrappers/memory_wrapper
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/wrappers/memory'
*** COMPILING src/wrappers/cuda DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/wrappers/cuda'
if [ "XlibTAU-CUDA.so libTAU-CUDArt.so" != "X" ]; then mkdir -p /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti && cp libTAU-CUDA.so libTAU-CUDArt.so /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti; fi 
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/wrappers/cuda'
*** COMPILING utils/tau_cupti_avail DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/utils/tau_cupti_avail'
make[1]: Nothing to be done for `install'.
make[1]: Leaving directory `/storage/users/khuck/src/tau2/utils/tau_cupti_avail'
*** COMPILING src/wrappers/opencl DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/wrappers/opencl'
g++   -g -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -I/home/users/khuck/src/tau2/include -O2 -g -I/packages/cuda/9.2/include -c cl_wrap.cpp -o cl_wrap.o
cl_wrap.cpp:15:14: fatal error: demangle.h: No such file or directory
 #    include <demangle.h>
              ^~~~~~~~~~~~
compilation terminated.
make[1]: *** [cl_wrap.o] Error 1
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/wrappers/opencl'
make: *** [install] Error 2
[khuck@delphi tau2]$ cat .last_config 
 -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/packages/papi/5.7.0 -pthread -cuda=/packages/cuda/9.2
[khuck@delphi tau2]$ make
Determining Configuration...
System previously configured as a x86_64
*********** RECURSIVELY MAKING SUBDIRECTORIES ***********
*** COMPILING src/TraceInput DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/TraceInput'
make[1]: Nothing to be done for `install'.
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/TraceInput'
*** COMPILING utils DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/utils'
make[1]: Nothing to be done for `install'.
make[1]: Leaving directory `/storage/users/khuck/src/tau2/utils'
*** COMPILING src/Profile DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/Profile'
Makefile:538: warning: overriding recipe for target `/home/users/khuck/src/tau2/x86_64/lib/'
Makefile:493: warning: ignoring old recipe for target `/home/users/khuck/src/tau2/x86_64/lib/'
make[1]: Nothing to be done for `install'.
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/Profile'
*** COMPILING src/wrappers/taupreload DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/wrappers/taupreload'
if [ "XlibTAU-preload.so libTAU-dl-auditor.so" != "X" ]; then mkdir -p /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti && cp libTAU-preload.so libTAU-dl-auditor.so /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti; fi 
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/wrappers/taupreload'
*** COMPILING src/wrappers/memory DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/wrappers/memory'
if [ "XlibTauMemoryWrap.a" != "X" ]; then mkdir -p /home/users/khuck/src/tau2/x86_64/lib/static-papi-pthread-cupti && cp libTauMemoryWrap.a /home/users/khuck/src/tau2/x86_64/lib/static-papi-pthread-cupti; fi
if [ "XlibTAU-memorywrap.so" != "X" ]; then mkdir -p /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti && cp libTAU-memorywrap.so /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti; fi
mkdir -p /home/users/khuck/src/tau2/x86_64/lib/wrappers/memory_wrapper
cp link_options.tau /home/users/khuck/src/tau2/x86_64/lib/wrappers/memory_wrapper
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/wrappers/memory'
*** COMPILING src/wrappers/cuda DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/wrappers/cuda'
if [ "XlibTAU-CUDA.so libTAU-CUDArt.so" != "X" ]; then mkdir -p /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti && cp libTAU-CUDA.so libTAU-CUDArt.so /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti; fi 
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/wrappers/cuda'
*** COMPILING utils/tau_cupti_avail DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/utils/tau_cupti_avail'
make[1]: Nothing to be done for `install'.
make[1]: Leaving directory `/storage/users/khuck/src/tau2/utils/tau_cupti_avail'
*** COMPILING src/wrappers/opencl DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/wrappers/opencl'
g++   -g -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -I/home/users/khuck/src/tau2/include -O2 -g -I/packages/cuda/9.2/include -c cl_wrap.cpp -o cl_wrap.o
cl_wrap.cpp:15:14: fatal error: demangle.h: No such file or directory
 #    include <demangle.h>
              ^~~~~~~~~~~~
compilation terminated.
make[1]: *** [cl_wrap.o] Error 1
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/wrappers/opencl'
make: *** [install] Error 2
[khuck@delphi tau2]$ vi include/Makefile
[khuck@delphi tau2]$ vi src/wrappers/opencl/Makefile 
[khuck@delphi tau2]$ make
Determining Configuration...
System previously configured as a x86_64
*********** RECURSIVELY MAKING SUBDIRECTORIES ***********
*** COMPILING src/TraceInput DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/TraceInput'
make[1]: Nothing to be done for `install'.
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/TraceInput'
*** COMPILING utils DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/utils'
make[1]: Nothing to be done for `install'.
make[1]: Leaving directory `/storage/users/khuck/src/tau2/utils'
*** COMPILING src/Profile DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/Profile'
Makefile:538: warning: overriding recipe for target `/home/users/khuck/src/tau2/x86_64/lib/'
Makefile:493: warning: ignoring old recipe for target `/home/users/khuck/src/tau2/x86_64/lib/'
make[1]: Nothing to be done for `install'.
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/Profile'
*** COMPILING src/wrappers/taupreload DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/wrappers/taupreload'
if [ "XlibTAU-preload.so libTAU-dl-auditor.so" != "X" ]; then mkdir -p /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti && cp libTAU-preload.so libTAU-dl-auditor.so /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti; fi 
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/wrappers/taupreload'
*** COMPILING src/wrappers/memory DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/wrappers/memory'
if [ "XlibTauMemoryWrap.a" != "X" ]; then mkdir -p /home/users/khuck/src/tau2/x86_64/lib/static-papi-pthread-cupti && cp libTauMemoryWrap.a /home/users/khuck/src/tau2/x86_64/lib/static-papi-pthread-cupti; fi
if [ "XlibTAU-memorywrap.so" != "X" ]; then mkdir -p /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti && cp libTAU-memorywrap.so /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti; fi
mkdir -p /home/users/khuck/src/tau2/x86_64/lib/wrappers/memory_wrapper
cp link_options.tau /home/users/khuck/src/tau2/x86_64/lib/wrappers/memory_wrapper
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/wrappers/memory'
*** COMPILING src/wrappers/cuda DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/wrappers/cuda'
if [ "XlibTAU-CUDA.so libTAU-CUDArt.so" != "X" ]; then mkdir -p /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti && cp libTAU-CUDA.so libTAU-CUDArt.so /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread-cupti; fi 
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/wrappers/cuda'
*** COMPILING utils/tau_cupti_avail DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/utils/tau_cupti_avail'
make[1]: Nothing to be done for `install'.
make[1]: Leaving directory `/storage/users/khuck/src/tau2/utils/tau_cupti_avail'
*** COMPILING src/wrappers/opencl DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/wrappers/opencl'
g++   -g -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL            -DTAU_ENABLE_OPENCL    -DTAU_GPU       -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -I/home/users/khuck/src/tau2/include -O2 -g -I/packages/cuda/9.2/include -I/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/include -I/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/include/extra -c cl_wrap.cpp -o cl_wrap.o
cl_wrap.cpp:129:91: error: ‘cl_queue_properties’ does not name a type; did you mean ‘cl_context_properties’?
 cl_command_queue clCreateCommandQueueWithProperties(cl_context a1, cl_device_id a2, const cl_queue_propertie * a3, cl_int * a4) {
                                                                                           ^~~~~~~~~~~~~~~~~~
                                                                                           cl_context_properties
cl_wrap.cpp: In function ‘_cl_command_queue* clCreateCommandQueueWithProperties(cl_context, cl_device_id, const int*, cl_int*)’:
cl_wrap.cpp:149:5: error: ‘cl_queue_properties’ was not declared in this scope
     cl_queue_properties props[] = {CL_QUEUE_PROPERTIES, CL_QUEUE_PROFILING_ENABLE, 0};
     ^~~~~~~~~~~~~~~~~~~
cl_wrap.cpp:149:5: note: suggested alternative: ‘cl_context_properties’
     cl_queue_properties props[] = {CL_QUEUE_PROPERTIES, CL_QUEUE_PROFILING_ENABLE, 0};
     ^~~~~~~~~~~~~~~~~~~
     cl_context_properties
cl_wrap.cpp:150:57: error: ‘props’ was not declared in this scope
     return clCreateCommandQueueWithProperties_h(a1, a2, props, a4);
                                                         ^~~~~
cl_wrap.cpp:162:7: error: ‘cl_queue_properties’ was not declared in this scope
       cl_queue_properties props[size+1];
       ^~~~~~~~~~~~~~~~~~~
cl_wrap.cpp:162:7: note: suggested alternative: ‘cl_context_properties’
       cl_queue_properties props[size+1];
       ^~~~~~~~~~~~~~~~~~~
       cl_context_properties
cl_wrap.cpp:165:11: error: ‘props’ was not declared in this scope
           props[i] = a3[i] | CL_QUEUE_PROFILING_ENABLE;
           ^~~~~
cl_wrap.cpp:167:11: error: ‘props’ was not declared in this scope
           props[i] = a3[i];
           ^~~~~
cl_wrap.cpp:170:7: error: ‘props’ was not declared in this scope
       props[size] = 0;
       ^~~~~
cl_wrap.cpp:174:7: error: ‘cl_queue_properties’ was not declared in this scope
       cl_queue_properties props[size+3];
       ^~~~~~~~~~~~~~~~~~~
cl_wrap.cpp:174:7: note: suggested alternative: ‘cl_context_properties’
       cl_queue_properties props[size+3];
       ^~~~~~~~~~~~~~~~~~~
       cl_context_properties
cl_wrap.cpp:176:11: error: ‘props’ was not declared in this scope
           props[i] = a3[i];
           ^~~~~
cl_wrap.cpp:178:7: error: ‘props’ was not declared in this scope
       props[size] = CL_QUEUE_PROPERTIES;
       ^~~~~
make[1]: *** [cl_wrap.o] Error 1
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/wrappers/opencl'
make: *** [install] Error 2
[khuck@delphi tau2]$ ./configure  -bfd=download -dwarf=download -elf=download -unwind=download -otf=download -papi=/packages/papi/5.7.0 -pthread
Unset ParaProf's cubeclasspath...
Unset Perfdmf cubeclasspath...
Downloading libdwarf...
Downloading libunwind...
Downloading libotf2...
-------------------- TAU configure script ------------------
  The TAU source code has just been configured to use the
  tau root directory /home/users/khuck/src/tau2.
  If you move the Tau distribution, you must run configure
  again and recompile
------------------------------------------------------------
Attempting to auto-configure system, determining architecture...
I think this is a x86_64...
Default C++ compiler will be  gcc version 7.3.0 (GCC)
Setting F90 compiler based on requested: gfortran
Default Fortran compiler will be GNU gfortran
Default C compiler will be  gcc version 7.3.0 (GCC)
Using GNU lib dir as /storage/packages/gcc/7.3/bin/../lib/gcc/x86_64-pc-linux-gnu/7.3.0/
Using GNU stdc++ lib dir as /storage/packages/gcc/7.3/bin/../lib/gcc/x86_64-pc-linux-gnu/7.3.0/../../../../lib64/
Using LD AUDITOR.
Found an x86_64 configuration definition
LINUX_TIMERS enabled
Found: libunwind
libunwind download already found, skipping
***********************************************************************
Checking for standard C++ library <string>... yes
Check if valid to declare strsignal with <string.h>... yes
Checking if C++ compiler supports Std Runtime Type Information... yes
Checking if open takes O_LARGEFILE... yes
Checking for weak symbols... yes

Found: /home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib/libbfd.a
BFD download already found, skipping
Checking for bfd.h... yes
Checking for elf-bfd.h... yes
Checking for linking dependencies for libbfd... -lbfd -liberty -lz -ldl
Checking for demangle.h... yes
Checking for shared library compatible libbfd... yes
Checking for ss_allocator support... yes
Checking for librt linkage support ... yes
Checking for Basic librt Real Time Clock Signal support... yes
Smallest Sane Clock Signal Resolution = 1 microseconds
Checking for tr1/unordered_map... yes
Checking for pthread wrappable routines... yes
Checking for thread local storage support... yes
Found: libotf2
libotf2 download already found, skipping
OTF Library implicitly set to /home/users/khuck/src/tau2/x86_64/otf2-gcc/lib
OTF Header directory implicitly set to /home/users/khuck/src/tau2/x86_64/otf2-gcc/include
Found: libdwarf
libdwarf download already found, skipping
Using libdwarf at /home/users/khuck/src/tau2/x86_64/libdwarf-gcc
Adjust ParaProf to use CubeReader...
Adjust PerfDmf to use CubeReader...
***********************************************************************
Installing utilities...
====================================================
 Copy /home/users/khuck/src/tau2/tools/src/contrib/CubeReader.jar to /home/users/khuck/src/tau2/x86_64/lib
====================================================
... done
***********************************************************************
NOTE: Enabling power measurements using PAPI's Perf RAPL interface ***
NOTE: Saving configuration environment to /home/users/khuck/src/tau2/.configure_env/e0416a6b7530d891548dfc8513c37dd5
NOTE: Enabled Profiling. Compiling with -DPROFILING_ON
NOTE: GNU gfortran compiler specific options used
NOTE: Using PAPI interface for Hardware Performance Counters ***
NOTE: Using PAPI with -lpfm option ***
NOTE: Using fixes for GNU 4.6+ compiler
NOTE: GNU g++ options used
NOTE: Using LD AUDITOR
NOTE: Using PAPI with x86_64 options
NOTE: Using Linux TSC Counters for low overhead wallclock time
NOTE: Using the O_LARGEFILE flag to open
NOTE: Using Weak Symbol support
NOTE: Using BFD support
NOTE: Using ELF support in BFD
NOTE: Using DEMANGLE support
NOTE: Using BFD Shared Linking support
NOTE: Compiler supports Sampling Allocator
NOTE: Using tr1 hash map
NOTE: Creating LD_PRELOAD wrapper for pthreads. ***
NOTE: __thread Using Thread Local Storage (TLS) ***
NOTE: Using pthreads as the thread package. ***
NOTE: Enabling Stack Unwinding support
NOTE: Using libunwind Unwinder.
NOTE: Using OTF2 library to build tau2otf2 trace converter ***
NOTE: Using DWARF support from libdwarf
NOTE: Using multi-threaded access to H/W Performance Counters ***
Script to modify Makefiles created.
Applying script to Makefile, please wait, this may take a while...
 
***********************************************************************
Configuring TAU Build scripts...
Modifying Makefiles in the examples subdirectory...
Setting enduring example Makefiles.

Configuration complete!
   Please add  /home/users/khuck/src/tau2/x86_64/bin  to your path
   Type "make install" to begin compilation
[khuck@delphi tau2]$ make -j install
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/TraceInput'
/bin/rm -rf TAU_tf.o TAU_Cwrapper.o TAU_tf_writer.o libTAU_traceinput-papi-pthread.a *.ii *.ti ti_files cxx_repository ii_files rii_files 
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/TraceInput'
make[1]: Entering directory `/storage/users/khuck/src/tau2/utils'
/bin/rm -rf *.o tau_reduce pprof tau_convert tau_merge        trace2profile/trace2profile          tau_trace2json *.dep lib*.a *.ii *.ti ti_files cxx_repository ii_files rii_files 
cd opari ; make clean
make[2]: Entering directory `/storage/users/khuck/src/tau2/utils/opari'
/bin/rm -f opari opari.o process_c.o process_f.o process_omp.o ompragma.o ompragma_c.o ompragma_f.o ompregion.o handler.o 
make[2]: Leaving directory `/storage/users/khuck/src/tau2/utils/opari'
cd trace2profile ; make clean
make[2]: Entering directory `/storage/users/khuck/src/tau2/utils/trace2profile'
/bin/rm -f trace2profile.o trace2profile.*.~* handlers.o handlers.*.~* readTrace.o readTrace.*.~* Makefile.~*
make[2]: Leaving directory `/storage/users/khuck/src/tau2/utils/trace2profile'
cd otf2profile ; make clean
make[2]: Entering directory `/storage/users/khuck/src/tau2/utils/otf2profile'
rm -f trace2profile/trace2profile  handlers.o handlers.*.~* readTrace.o readTrace.*.~* Makefile.~* *.o otf2profile
make[2]: Leaving directory `/storage/users/khuck/src/tau2/utils/otf2profile'
cd opari2 ; /bin/rm -rf _build
cd ebs2otf ; make clean
make[2]: Entering directory `/storage/users/khuck/src/tau2/utils/ebs2otf'
rm -f OTF_CopyHandler.h OTF_FileManager.h OTF_inttypes.h OTF_Reader.h OTF_Writer.h OTF_Definitions.h OTF_Filenames.h OTF_inttypes_unix.h OTF_RStream.h OTF_WStream.h OTF_Errno.h otf.h OTF_MasterControl.h OTF_Version.h OTF_File.h OTF_HandlerArray.h OTF_RBuffer.h OTF_WBuffer.h OTF_KeyValue.h ebs2otf.pm ebs2otf_wrap.c *.o *~ 
rm -f ebs2otf.so
make[2]: Leaving directory `/storage/users/khuck/src/tau2/utils/ebs2otf'
make[1]: Leaving directory `/storage/users/khuck/src/tau2/utils'
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/Profile'
Makefile:493: warning: overriding recipe for target `/home/users/khuck/src/tau2/x86_64/lib/'
Makefile:487: warning: ignoring old recipe for target `/home/users/khuck/src/tau2/x86_64/lib/'
Makefile:499: warning: overriding recipe for target `/home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread/'
Makefile:481: warning: ignoring old recipe for target `/home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread/'
Makefile:505: warning: overriding recipe for target `/home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread/'
Makefile:499: warning: ignoring old recipe for target `/home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread/'
Makefile:511: warning: overriding recipe for target `/home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread/'
Makefile:505: warning: ignoring old recipe for target `/home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread/'
Makefile:538: warning: overriding recipe for target `/home/users/khuck/src/tau2/x86_64/lib/'
Makefile:493: warning: ignoring old recipe for target `/home/users/khuck/src/tau2/x86_64/lib/'
/bin/rm -rf *.ii *.ti ti_files cxx_repository ii_files rii_files *.a *.o *.so  
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/Profile'
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/wrappers/taupreload'
/bin/rm -f taupreload.o libTAU-preload.so dl_auditor.o libTAU-dl-auditor.so
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/wrappers/taupreload'
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/wrappers/memory'
/bin/rm -f libTauMemoryWrap.a libTAU-memorywrap.so dynamic.o memory_wrapper_dynamic.o static.o memory_wrapper_static.o 
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/wrappers/memory'
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/wrappers/opencl'
/bin/rm -f cl_wrap.o  
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/wrappers/opencl'
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/wrappers/pthread'
/bin/rm -f pthread_wrap_preload.o pthread_wrap_ld.o libTauPthreadWrap.a  libTAU-pthread.so 
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/wrappers/pthread'
make[1]: Entering directory `/storage/users/khuck/src/tau2/utils/otf2profile'
rm -f trace2profile/trace2profile  handlers.o handlers.*.~* readTrace.o readTrace.*.~* Makefile.~* *.o otf2profile
make[1]: Leaving directory `/storage/users/khuck/src/tau2/utils/otf2profile'
make[1]: Entering directory `/storage/users/khuck/src/tau2/plugins'
make[2]: Entering directory `/storage/users/khuck/src/tau2/plugins/testplugins'
/bin/rm -rf *.o libtau_plugin_phases.so libtau_plugin_function_registration_complete.so libtau_plugin_atomic_event_trigger.so libtau_plugin_atomic_event_registration_complete.so libtau_plugin_end_of_execution.so libtau_plugin_interrupt_trigger.so
make[2]: Leaving directory `/storage/users/khuck/src/tau2/plugins/testplugins'
make[2]: Entering directory `/storage/users/khuck/src/tau2/plugins/examples'
/bin/rm -rf *.o libTAU-memory-usage-async.so libTAU-emulate-profiles-analysis-async.so libTAU-load-balance-async.so libTAU-analyze-node-profiles.so libTAU-analyze-node-profiles-async.so libTAU-filter-plugin.so libTAU-mpit-recommend-sharp-usage-plugin.so libTAU-mpit-mvapich-free_unused_vbufs.so libTAU-sos-plugin.so libTAU-thread-summary-plugin.so libTAU-selective-tracing.so libTAU-snapshot-trigger.so libTAU-mpit-exchange-data.so libTAU-analyze-profiles.so libTAU-load-balance.so libTAU-memory-usage-async.so libTAU-adios2-plugin.so libTAU-adios2-trace-plugin.so libTAU-atomic-trigger.so libTAU-adios2-trace-plugin.so libTAU-null-plugin.so libTAU-papi-components-plugin.so
make[2]: Leaving directory `/storage/users/khuck/src/tau2/plugins/examples'
make[1]: Leaving directory `/storage/users/khuck/src/tau2/plugins'
make[1]: Entering directory `/storage/users/khuck/src/tau2/examples/instrument'
/bin/rm -f simple.o simple
make[1]: Leaving directory `/storage/users/khuck/src/tau2/examples/instrument'
make[1]: Entering directory `/storage/users/khuck/src/tau2/examples/threads'
/bin/rm -f hello.o hello
make[1]: Leaving directory `/storage/users/khuck/src/tau2/examples/threads'
make[1]: Entering directory `/storage/users/khuck/src/tau2/examples/cthreads'
/bin/rm -f hello.o hello
make[1]: Leaving directory `/storage/users/khuck/src/tau2/examples/cthreads'
make[1]: Entering directory `/storage/users/khuck/src/tau2/examples/fortran'
/bin/rm -f hello.o hello
make[1]: Leaving directory `/storage/users/khuck/src/tau2/examples/fortran'
make[1]: Entering directory `/storage/users/khuck/src/tau2/examples/f90'
/bin/rm -f cubes.o cubes
make[1]: Leaving directory `/storage/users/khuck/src/tau2/examples/f90'
touch .clean
Determining Configuration...
System previously configured as a x86_64
*********** RECURSIVELY MAKING SUBDIRECTORIES ***********
*** COMPILING src/TraceInput DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/TraceInput'
g++   -I/home/users/khuck/src/tau2/include  -O2 -g -I. -c TAU_tf.cpp
g++   -I/home/users/khuck/src/tau2/include  -O2 -g -I. -c TAU_Cwrapper.cpp
g++   -I/home/users/khuck/src/tau2/include  -O2 -g -I. -c TAU_tf_writer.cpp
ar rcv  libTAU_traceinput-papi-pthread.a TAU_tf.o TAU_Cwrapper.o TAU_tf_writer.o 
a - TAU_tf.o
a - TAU_Cwrapper.o
a - TAU_tf_writer.o
echo "Built" libTAU_traceinput-papi-pthread.a
Built libTAU_traceinput-papi-pthread.a
Installing libTAU_traceinput-papi-pthread.a in /home/users/khuck/src/tau2/x86_64/lib
/bin/cp libTAU_traceinput-papi-pthread.a /home/users/khuck/src/tau2/x86_64/lib
/bin/rm -rf /home/users/khuck/src/tau2/x86_64/lib/libTAU_tf.a
cd /home/users/khuck/src/tau2/x86_64/lib && ln -s libTAU_traceinput-papi-pthread.a libTAU_tf.a
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/TraceInput'
*** COMPILING utils DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/utils'
g++   -O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC   -c pprof.cpp
g++   -O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC   -c function_data.cpp
g++   -O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC   -c user_event_data.cpp
g++   -O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC   -c tau_reduce.cpp
g++   -O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC   -c pprof_elem.cpp
gcc   -O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC      -c tau_merge.c
g++   -O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC    -c tau_events.cpp
gcc   -O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC      tau_convert.c -o tau_convert -lm 
cd opari ; make opari
cd trace2profile; make "MAKE=make" "CFLAGS=-O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC  "
g++   -O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC      tau2otf2.cpp -c -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include
g++   -O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC   -std=c++11  tau_trace2json.cpp -c 
g++    -O2 -g -I../include  -w         -DTAU_USE_SIZE_INSTEAD_OF_SIZEOF  -I/include -c tau_selectfile.cpp 
g++    -O2 -g -I../include  -w         -DTAU_USE_SIZE_INSTEAD_OF_SIZEOF  -DTAU_DYNINST -DTAU_DYNINST41PLUS  -I/include -c tau_selective.dyn.cpp -o tau_selective_dyn.o
g++    -O2 -g -I../include  -w         -DTAU_USE_SIZE_INSTEAD_OF_SIZEOF  -DTAU_DYNINST -DTAU_DYNINST41PLUS -I/include -c tau_instrument.dyn.cpp -o tau_instrument.dyn.o
make[2]: Entering directory `/storage/users/khuck/src/tau2/utils/opari'
g++   -O2 -g -c -o opari.o opari.cc
make[2]: Entering directory `/storage/users/khuck/src/tau2/utils/trace2profile'
g++   -O2 -g -I/home/users/khuck/src/tau2/include -I. -c handlers.cpp
g++   -O2 -g -c -o process_c.o process_c.cc
g++   -O2 -g -I/home/users/khuck/src/tau2/include -I. -c readTrace.cpp
g++   -O2 -g -c -o process_f.o process_f.cc
g++   -O2 -g -I/home/users/khuck/src/tau2/include -I. -c trace2profile.cpp
g++   -O2 -g -c -o process_omp.o process_omp.cc
g++   -O2 -g -c -o ompragma.o ompragma.cc
g++   -O2 -g -c -o ompragma_c.o ompragma_c.cc
g++   -O2 -g -c -o ompragma_f.o ompragma_f.cc
g++   -O2 -g -c -o ompregion.o ompregion.cc
g++   -O2 -g -c -o handler.o handler.cc
Installing tau_convert in /home/users/khuck/src/tau2/x86_64/bin
if [ -d /home/users/khuck/src/tau2/x86_64/bin ] ; then true; \
                   else mkdir /home/users/khuck/src/tau2/x86_64/bin ;fi
/bin/cp tau_convert /home/users/khuck/src/tau2/x86_64/bin
g++   -O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC   tau_merge.o tau_events.o -o tau_merge -lm 
Installing tau_merge in /home/users/khuck/src/tau2/x86_64/bin
if [ -d /home/users/khuck/src/tau2/x86_64/bin ] ; then true; \
                   else mkdir /home/users/khuck/src/tau2/x86_64/bin ;fi
/bin/cp tau_merge /home/users/khuck/src/tau2/x86_64/bin
g++   -O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC   tau_reduce.o pprof_elem.o -o tau_reduce -lm 
CFLAGS -O2 -g -I../include -w -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC  LEXTRAUTIL 
Installing tau_reduce in /home/users/khuck/src/tau2/x86_64/bin
if [ -d /home/users/khuck/src/tau2/x86_64/bin ] ; then true; \
	  else mkdir /home/users/khuck/src/tau2/x86_64/bin ;fi
/bin/cp tau_reduce /home/users/khuck/src/tau2/x86_64/bin
g++   -O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC   pprof.o user_event_data.o function_data.o -o pprof -lm 
g++   -O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC   tau2otf2.o -o tau2otf2 -lm  -L/home/users/khuck/src/tau2/x86_64/otf2-gcc/lib64 -L/home/users/khuck/src/tau2/x86_64/otf2-gcc/lib -lotf2 -L/home/users/khuck/src/tau2/x86_64/lib -lTAU_traceinput-papi-pthread -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/otf2-gcc/lib -L/home/users/khuck/src/tau2/x86_64/otf2-gcc/src -lrt  -lz
Installing pprof in /home/users/khuck/src/tau2/x86_64/bin
if [ -d /home/users/khuck/src/tau2/x86_64/bin ] ; then true; \
                   else mkdir /home/users/khuck/src/tau2/x86_64/bin ;fi
/bin/cp pprof /home/users/khuck/src/tau2/x86_64/bin
g++    tau_selectfile.o tau_selective_dyn.o tau_instrument.dyn.o -o tau_selectfile  -lm  -O2 -g
g++   -O2 -g -I../include  -w       -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS -fPIC   tau_trace2json.o -o tau_trace2json -lm -L/home/users/khuck/src/tau2/x86_64/lib -lTAU_traceinput-papi-pthread 
Installing tau_selectfile in /home/users/khuck/src/tau2/x86_64/bin
if [ -d /home/users/khuck/src/tau2/x86_64/bin ] ; then true; \
                   else mkdir /home/users/khuck/src/tau2/x86_64/bin ;fi
/bin/cp tau_selectfile /home/users/khuck/src/tau2/x86_64/bin
Installing tau2otf2 in /home/users/khuck/src/tau2/x86_64/bin
if [ -d /home/users/khuck/src/tau2/x86_64/bin ] ; then true; \
                   else mkdir /home/users/khuck/src/tau2/x86_64/bin ;fi 
/bin/rm -f /home/users/khuck/src/tau2/x86_64/bin/tau2otf
/bin/cp tau2otf2 /home/users/khuck/src/tau2/x86_64/bin
Installing tau_trace2json in /home/users/khuck/src/tau2/x86_64/bin
if [ -d /home/users/khuck/src/tau2/x86_64/bin ] ; then true; \
                   else mkdir /home/users/khuck/src/tau2/x86_64/bin ;fi
/bin/cp tau_trace2json /home/users/khuck/src/tau2/x86_64/bin
ln -s /home/users/khuck/src/tau2/x86_64/bin/tau2otf2 /home/users/khuck/src/tau2/x86_64/bin/tau2otf
g++   -O2 -g opari.o process_c.o process_f.o process_omp.o ompragma.o ompragma_c.o ompragma_f.o ompregion.o handler.o  -o opari
g++   -O2 -g -I/home/users/khuck/src/tau2/include -I. -o trace2profile handlers.o readTrace.o trace2profile.o -L/home/users/khuck/src/tau2/x86_64/lib -lTAU_traceinput-papi-pthread
make[2]: Leaving directory `/storage/users/khuck/src/tau2/utils/opari'
Installing opari/opari in /home/users/khuck/src/tau2/x86_64/bin
if [ -d /home/users/khuck/src/tau2/x86_64/bin ] ; then true; \
                   else mkdir /home/users/khuck/src/tau2/x86_64/bin ;fi
/bin/cp opari/opari /home/users/khuck/src/tau2/x86_64/bin
make[2]: Leaving directory `/storage/users/khuck/src/tau2/utils/trace2profile'
Installing trace2profile/trace2profile in /home/users/khuck/src/tau2/x86_64/bin
if [ -d /home/users/khuck/src/tau2/x86_64/bin ] ; then true; \
                   else mkdir /home/users/khuck/src/tau2/x86_64/bin ;fi
/bin/cp trace2profile/trace2profile /home/users/khuck/src/tau2/x86_64/bin
make[1]: Leaving directory `/storage/users/khuck/src/tau2/utils'
*** COMPILING src/Profile DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/Profile'
Makefile:493: warning: overriding recipe for target `/home/users/khuck/src/tau2/x86_64/lib/'
Makefile:487: warning: ignoring old recipe for target `/home/users/khuck/src/tau2/x86_64/lib/'
Makefile:499: warning: overriding recipe for target `/home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread/'
Makefile:481: warning: ignoring old recipe for target `/home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread/'
Makefile:505: warning: overriding recipe for target `/home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread/'
Makefile:499: warning: ignoring old recipe for target `/home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread/'
Makefile:511: warning: overriding recipe for target `/home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread/'
Makefile:505: warning: ignoring old recipe for target `/home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread/'
Makefile:538: warning: overriding recipe for target `/home/users/khuck/src/tau2/x86_64/lib/'
Makefile:493: warning: ignoring old recipe for target `/home/users/khuck/src/tau2/x86_64/lib/'
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC                -c Profiler.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC            -c UserEvent.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC            -c FunctionInfo.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC            -I/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/include -I/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/include/extra -c TauKokkos.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC             -c RtsLayer.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC             -c RtsThread.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC               -c TauCAPI.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC             -c TauFAPI.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC            -c TauMapping.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC            -c TauHooks.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC            -c TauHandler.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC            -c TauMemory.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC             -c TauMetaData.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC             -c TauEnv.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC             -c TauInit.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC             -c Comp_intel9.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC             -c Comp_pgi.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC            -c Comp_xl.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC            -I/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/include -I/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/include/extra -c Comp_gnu.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC            -c TauCallPath.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC              -c -o TauBackTrace.o TauBackTrace.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC            -c TauXML.cpp
g++     -std=c++11 -DTAU_USE_STDCXX11  -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC            -c TauUtil.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC            -c TauSnapshot.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC             -c TauUnify.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC             -c TauCollate.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC             -c TauMonCommon.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC              -c TauMonMrnet.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC            -c TauCallSite.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC             -c TauGenericAPI.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC             -c Tracer.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC              -c TauMetrics.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC              -c TauReadMetrics.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC            -c PthreadLayer.cpp
gcc       -DTAU_LIBRARY_SOURCE   -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include -fPIC       -c -o TauWrapSyscalls.o TauWrapSyscalls.c
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC            -c PapiLayer.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC            -c TauKojakOpariDisable.cpp
gcc -c -fPIC  -O2 -g TauLinuxTimers.c
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC             -c TauSampling.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC            -c TauSampling_hpctoolkit.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC            -c TauSampling_stackwalker.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC            -c TauSampling_libunwind.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC            -c TauMmapMemMgr.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC            -c TauIoWrap.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC            -c TauCompensate.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC             -c TauProfileMerge.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC             -c TauMetaDataMerge.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC              -c TracerOTF2.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC              -c TauCollectives.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC            -c TauCaliper.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC            -I/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/include -I/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/include/extra -c TauBfd.cpp
g++     -DTAU_LIBRARY_SOURCE  -O2 -g -I/home/users/khuck/src/tau2/include -I/home/users/khuck/src/tau2/include/Profile -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC            -c TauDisable.cpp
g++     -shared  	 -o   libTauDisable.so  TauDisable.o TauKojakOpariDisable.o
ar rcv  libTauDisable.a TauDisable.o TauKojakOpariDisable.o
a - TauDisable.o
a - TauKojakOpariDisable.o
echo "Built" libTauDisable.a
Built libTauDisable.a
Installing libTauDisable.a libTauDisable.so in /home/users/khuck/src/tau2/x86_64/lib
/bin/cp libTauDisable.a libTauDisable.so /home/users/khuck/src/tau2/x86_64/lib
cd /home/users/khuck/src/tau2/x86_64/lib
cd /home/users/khuck/src/tau2/x86_64/lib/shared-disable ; rm -f libTAU.so TAU.dll
cd /home/users/khuck/src/tau2/x86_64/lib/shared-disable ; /bin/ln -sf ../libTauDisable.so libTAU.so
cd /home/users/khuck/src/tau2/x86_64/lib/shared-disable ; /bin/ln -sf ../libTauDisable.so TAU.dll
ar rcv  libtau-papi-pthread.a Profiler.o UserEvent.o FunctionInfo.o TauKokkos.o RtsLayer.o RtsThread.o TauCAPI.o TauFAPI.o TauMapping.o TauHooks.o TauHandler.o TauMemory.o TauMetaData.o TauEnv.o TauInit.o Comp_intel9.o Comp_pgi.o Comp_xl.o Comp_gnu.o TauCallPath.o TauBackTrace.o TauXML.o TauUtil.o TauSnapshot.o TauUnify.o TauCollate.o TauMonCommon.o TauMonMrnet.o TauCallSite.o TauGenericAPI.o  Tracer.o TauMetrics.o TauReadMetrics.o PthreadLayer.o TauWrapSyscalls.o         PapiLayer.o 	             TauKojakOpariDisable.o   TauLinuxTimers.o         TauSampling.o TauSampling_hpctoolkit.o TauSampling_stackwalker.o TauSampling_libunwind.o TauMmapMemMgr.o  TauIoWrap.o TauCompensate.o          TauProfileMerge.o TauMetaDataMerge.o    TracerOTF2.o TauCollectives.o  TauCaliper.o     TauBfd.o   
a - Profiler.o
a - UserEvent.o
a - FunctionInfo.o
a - TauKokkos.o
a - RtsLayer.o
a - RtsThread.o
a - TauCAPI.o
a - TauFAPI.o
a - TauMapping.o
a - TauHooks.o
a - TauHandler.o
a - TauMemory.o
a - TauMetaData.o
a - TauEnv.o
a - TauInit.o
a - Comp_intel9.o
a - Comp_pgi.o
a - Comp_xl.o
a - Comp_gnu.o
a - TauCallPath.o
a - TauBackTrace.o
a - TauXML.o
a - TauUtil.o
a - TauSnapshot.o
a - TauUnify.o
a - TauCollate.o
a - TauMonCommon.o
a - TauMonMrnet.o
a - TauCallSite.o
a - TauGenericAPI.o
a - Tracer.o
a - TauMetrics.o
a - TauReadMetrics.o
a - PthreadLayer.o
a - TauWrapSyscalls.o
a - PapiLayer.o
a - TauKojakOpariDisable.o
a - TauLinuxTimers.o
a - TauSampling.o
a - TauSampling_hpctoolkit.o
a - TauSampling_stackwalker.o
a - TauSampling_libunwind.o
a - TauMmapMemMgr.o
a - TauIoWrap.o
a - TauCompensate.o
a - TauProfileMerge.o
a - TauMetaDataMerge.o
a - TracerOTF2.o
a - TauCollectives.o
a - TauCaliper.o
a - TauBfd.o
echo "Built" libtau-papi-pthread.a
Built libtau-papi-pthread.a
g++     -shared  	 -o  libTAUsh-papi-pthread.so Profiler.o UserEvent.o FunctionInfo.o TauKokkos.o RtsLayer.o RtsThread.o TauCAPI.o TauFAPI.o TauMapping.o TauHooks.o TauHandler.o TauMemory.o TauMetaData.o TauEnv.o TauInit.o Comp_intel9.o Comp_pgi.o Comp_xl.o Comp_gnu.o TauCallPath.o TauBackTrace.o TauXML.o TauUtil.o TauSnapshot.o TauUnify.o TauCollate.o TauMonCommon.o TauMonMrnet.o TauCallSite.o TauGenericAPI.o  Tracer.o TauMetrics.o TauReadMetrics.o PthreadLayer.o TauWrapSyscalls.o         PapiLayer.o 	             TauKojakOpariDisable.o   TauLinuxTimers.o         TauSampling.o TauSampling_hpctoolkit.o TauSampling_stackwalker.o TauSampling_libunwind.o TauMmapMemMgr.o  TauIoWrap.o TauCompensate.o          TauProfileMerge.o TauMetaDataMerge.o    TracerOTF2.o TauCollectives.o  TauCaliper.o     TauBfd.o   -L/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib -L/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib64 -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib64 -lbfd -liberty -lz -ldl       -lpthread -ldl	        -L/packages/papi/5.7.0/lib/ -L/packages/papi/5.7.0/lib64/ -lpapi     -Wl,-rpath,/packages/papi/5.7.0/lib   -L/packages/papi/5.7.0/lib/ -L/packages/papi/5.7.0/lib64/ -lpapi   -lpthread -ldl	                -L/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib -L/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib64 -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib64 -lbfd -liberty -lz -ldl       -Wl,--export-dynamic  -lrt -L/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/lib -lunwind -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/lib -Wl,-rpath=/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/lib                  -L/home/users/khuck/src/tau2/x86_64/otf2-gcc/lib -lotf2 -lotf2 -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/otf2-gcc/lib   -L/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/lib -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/lib -ldwarf -lz -lelf   
Installing libtau-papi-pthread.a in /home/users/khuck/src/tau2/x86_64/lib
/bin/cp libtau-papi-pthread.a /home/users/khuck/src/tau2/x86_64/lib
/bin/cp /home/users/khuck/src/tau2/include/Makefile /home/users/khuck/src/tau2/x86_64/lib/Makefile.tau-papi-pthread
Installing libTAUsh-papi-pthread.so in /home/users/khuck/src/tau2/x86_64/lib
/bin/cp libTAUsh-papi-pthread.so /home/users/khuck/src/tau2/x86_64/lib/
/bin/rm -rf /home/users/khuck/src/tau2/x86_64/lib/libTAU.so /home/users/khuck/src/tau2/x86_64/lib/TAU.dll
cd /home/users/khuck/src/tau2/x86_64/lib && /bin/ln -sf libTAUsh-papi-pthread.so libTAU.so
cd /home/users/khuck/src/tau2/x86_64/lib && /bin/ln -sf libTAUsh-papi-pthread.so TAU.dll
cd /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread ; rm -f libTAU.so TAU.dll
cd /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread ; /bin/ln -sf ../libTAUsh-papi-pthread.so libTAU.so
cd /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread ; /bin/ln -sf ../libTAUsh-papi-pthread.so TAU.dll
ls /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread
libTAU.so  TAU.dll
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/Profile'
*** COMPILING src/wrappers/taupreload DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/wrappers/taupreload'
gcc       -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC     -c taupreload.c
gcc       -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC     -c dl_auditor.c
gcc       -shared  	         -o libTAU-preload.so taupreload.o  -L/home/users/khuck/src/tau2/x86_64/lib -lTAU -Wl,-rpath,/packages/papi/5.7.0/lib   -L/packages/papi/5.7.0/lib/ -L/packages/papi/5.7.0/lib64/ -lpapi   -lpthread -ldl	                -L/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib -L/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib64 -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib64 -lbfd -liberty -lz -ldl       -Wl,--export-dynamic  -lrt -L/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/lib -lunwind -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/lib -Wl,-rpath=/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/lib                  -L/home/users/khuck/src/tau2/x86_64/otf2-gcc/lib -lotf2 -lotf2 -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/otf2-gcc/lib   -L/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/lib -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/lib -ldwarf -lz -lelf  -ldl
gcc       -lc -ldl -shared  	         -o libTAU-dl-auditor.so dl_auditor.o -ldl
if [ "XlibTAU-preload.so libTAU-dl-auditor.so" != "X" ]; then mkdir -p /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread && cp libTAU-preload.so libTAU-dl-auditor.so /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread; fi 
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/wrappers/taupreload'
*** COMPILING src/wrappers/memory DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/wrappers/memory'
gcc       -c -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC   -O2 -g  -I/home/users/khuck/src/tau2/src/wrappers/memory  memory_wrapper.c -o static.o
gcc       -c -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC   -O2 -g  -I/home/users/khuck/src/tau2/src/wrappers/memory  memory_wrapper_static.c -o memory_wrapper_static.o 
gcc       -c -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC   -O2 -g  -I/home/users/khuck/src/tau2/src/wrappers/memory  -DTAU_MEMORY_WRAPPER_DYNAMIC=1 memory_wrapper.c -o dynamic.o
gcc       -c -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC   -O2 -g  -I/home/users/khuck/src/tau2/src/wrappers/memory  memory_wrapper_dynamic.c -o memory_wrapper_dynamic.o 
gcc       -shared  	         -o libTAU-memorywrap.so dynamic.o memory_wrapper_dynamic.o  -L/home/users/khuck/src/tau2/x86_64/lib -lTAU -Wl,-rpath,/packages/papi/5.7.0/lib   -L/packages/papi/5.7.0/lib/ -L/packages/papi/5.7.0/lib64/ -lpapi   -lpthread -ldl	                -L/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib -L/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib64 -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib64 -lbfd -liberty -lz -ldl       -Wl,--export-dynamic  -lrt -L/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/lib -lunwind -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/lib -Wl,-rpath=/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/lib                  -L/home/users/khuck/src/tau2/x86_64/otf2-gcc/lib -lotf2 -lotf2 -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/otf2-gcc/lib   -L/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/lib -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/lib -ldwarf -lz -lelf  -ldl
ar rcv libTauMemoryWrap.a static.o memory_wrapper_static.o
a - static.o
a - memory_wrapper_static.o
if [ "XlibTauMemoryWrap.a" != "X" ]; then mkdir -p /home/users/khuck/src/tau2/x86_64/lib/static-papi-pthread && cp libTauMemoryWrap.a /home/users/khuck/src/tau2/x86_64/lib/static-papi-pthread; fi
if [ "XlibTAU-memorywrap.so" != "X" ]; then mkdir -p /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread && cp libTAU-memorywrap.so /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread; fi
mkdir -p /home/users/khuck/src/tau2/x86_64/lib/wrappers/memory_wrapper
cp link_options.tau /home/users/khuck/src/tau2/x86_64/lib/wrappers/memory_wrapper
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/wrappers/memory'
*** COMPILING src/wrappers/opencl DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/wrappers/opencl'
if [ "X" != "X" ]; then mkdir -p /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread && cp  /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread; fi 
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/wrappers/opencl'
*** COMPILING src/wrappers/pthread DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/src/wrappers/pthread'
gcc     -DTAU_LIBRARY_SOURCE -DTAU_PRELOAD_LIB -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -I/home/users/khuck/src/tau2/include   -g -c pthread_wrap.c -o pthread_wrap_preload.o
gcc     -DTAU_LIBRARY_SOURCE -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -fPIC  -I/home/users/khuck/src/tau2/include   -g -c pthread_wrap.c  -o pthread_wrap_ld.o
ar rcv  libTauPthreadWrap.a pthread_wrap_ld.o
gcc     -shared  	         -o libTAU-pthread.so  -L/home/users/khuck/src/tau2/x86_64/lib -lTAUsh-papi-pthread -Wl,-rpath,/packages/papi/5.7.0/lib   -L/packages/papi/5.7.0/lib/ -L/packages/papi/5.7.0/lib64/ -lpapi   -lpthread -ldl	                -L/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib -L/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib64 -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/binutils-2.23.2/lib64 -lbfd -liberty -lz -ldl       -Wl,--export-dynamic  -lrt -L/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/lib -lunwind -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/lib -Wl,-rpath=/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/lib                  -L/home/users/khuck/src/tau2/x86_64/otf2-gcc/lib -lotf2 -lotf2 -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/otf2-gcc/lib   -L/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/lib -Wl,-rpath,/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/lib -ldwarf -lz -lelf   -ldl -L/home/users/khuck/src/tau2/x86_64/lib pthread_wrap_preload.o -ldl
a - pthread_wrap_ld.o
if [ "XlibTauPthreadWrap.a" != "X" ]; then mkdir -p /home/users/khuck/src/tau2/x86_64/lib/static-papi-pthread && cp libTauPthreadWrap.a /home/users/khuck/src/tau2/x86_64/lib/static-papi-pthread; fi
mkdir -p /home/users/khuck/src/tau2/x86_64/lib/wrappers/pthread_wrapper
cp link_options.tau /home/users/khuck/src/tau2/x86_64/lib/wrappers/pthread_wrapper
if [ "XlibTAU-pthread.so" != "X" ]; then mkdir -p /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread && cp libTAU-pthread.so /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread; fi
make[1]: Leaving directory `/storage/users/khuck/src/tau2/src/wrappers/pthread'
*** COMPILING utils/otf2profile DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/utils/otf2profile'
g++     -O2 -g  -I. -c handlers.cpp
gcc        -O2 -g  -DNOCROSS_BUILD -D__STDC_FORMAT_MACROS -DFRONTEND_BUILD   -I. -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -c otf2_hash_table.c
gcc        -O2 -g  -DNOCROSS_BUILD -D__STDC_FORMAT_MACROS -DFRONTEND_BUILD   -I. -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -c otf2_vector.c
gcc        -O2 -g  -DNOCROSS_BUILD -D__STDC_FORMAT_MACROS -DFRONTEND_BUILD   -I. -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -c UTILS_Error.c
gcc        -O2 -g  -DNOCROSS_BUILD -D__STDC_FORMAT_MACROS -DFRONTEND_BUILD   -I. -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -c UTILS_IO_Tools.c
g++     -O2 -g  -DNOCROSS_BUILD -D__STDC_FORMAT_MACROS -DFRONTEND_BUILD   -I. -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -c otf2profile.cpp
g++     -O2 -g  -I. -c trace2profile.cpp
In file included from otf2profile.cpp:564:0:
otf2_print_inc.c: In function ‘OTF2_GlobalDefReaderCallbacks* otf2_print_create_global_def_callbacks()’:
otf2_print_inc.c:1470:79: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_pointer( def_callbacks, "Create global definition callback handle." );
                                                                               ^
In file included from otf2profile.cpp:564:0:
otf2_print_inc.c: In function ‘OTF2_GlobalEvtReaderCallbacks* otf2_print_create_global_evt_callbacks()’:
otf2_print_inc.c:4175:68: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_pointer( evt_callbacks, "Create event reader callbacks." );
                                                                    ^
otf2_print_inc.c: In function ‘OTF2_GlobalSnapReaderCallbacks* otf2_print_create_global_snap_callbacks()’:
otf2_print_inc.c:4244:72: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_pointer( snap_callbacks, "Create snapshot reader callbacks." );
                                                                        ^
otf2profile.cpp: In function ‘int ReadTraceFile(int, char**)’:
otf2profile.cpp:610:56: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_pointer( reader, "Create new reader handle." );
                                                        ^
otf2profile.cpp:613:46: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_status( status, "Set serial mode." );
                                              ^
otf2profile.cpp:619:57: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_status( status, "Setting global-reader hint." );
                                                         ^
otf2profile.cpp:638:61: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
         check_status( OTF2_SUCCESS, "Delete reader handle." );
                                                             ^
otf2profile.cpp:639:57: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
         check_status( OTF2_SUCCESS, "Program finished." );
                                                         ^
otf2profile.cpp:647:55: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_status( status, "Read number of snapshots." );
                                                       ^
otf2profile.cpp:666:33: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
                   num_locations );
                                 ^
otf2profile.cpp:708:81: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_pointer( global_def_reader, "Create global definition reader handle." );
                                                                                 ^
otf2profile.cpp:713:67: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_status( status, "Register global definition callbacks." );
                                                                   ^
otf2profile.cpp:720:36: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
                   definitions_read );
                                    ^
otf2profile.cpp:730:31: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
                   defs_anchor );
                               ^
otf2profile.cpp:735:100: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
                       "Number of global definitions read and defined in anchor file do not match!" );
                                                                                                    ^
otf2profile.cpp:741:99: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
         check_condition( otf2_LOCAL_FOUND, "Find location definitions in global definition file." );
                                                                                                   ^
otf2profile.cpp:745:85: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
         check_condition( otf2_LOCAL_FOUND, "Find event file for selected location." );
                                                                                     ^
otf2profile.cpp:749:79: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_pointer( def_callbacks, "Create global definition callback handle." );
                                                                               ^
otf2profile.cpp:773:58: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
         check_status( status, "Select location to read." );
                                                          ^
otf2profile.cpp:788:74: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
         check_status( status, "Open local definition files for reading." );
                                                                          ^
otf2profile.cpp:793:63: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
         check_status( status, "Open event files for reading." );
                                                               ^
otf2profile.cpp:806:47: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
                            locationIdentifier );
                                               ^
otf2profile.cpp:814:47: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
                            locationIdentifier );
                                               ^
otf2profile.cpp:836:82: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
                     check_status( status, "Register local definition callbacks." );
                                                                                  ^
otf2profile.cpp:859:50: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
                               locationIdentifier );
                                                  ^
otf2profile.cpp:863:72: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
                 check_status( status, "Close local definition reader." );
                                                                        ^
otf2profile.cpp:871:75: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
         check_status( status, "Close local definition files for reading." );
                                                                           ^
otf2profile.cpp:889:61: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
         check_status( OTF2_SUCCESS, "Delete reader handle." );
                                                             ^
otf2profile.cpp:890:57: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
         check_status( OTF2_SUCCESS, "Program finished." );
                                                         ^
otf2profile.cpp:900:61: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
         check_status( OTF2_SUCCESS, "Delete reader handle." );
                                                             ^
otf2profile.cpp:901:57: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
         check_status( OTF2_SUCCESS, "Program finished." );
                                                         ^
otf2profile.cpp:923:69: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_pointer( global_evt_reader, "Create global event reader." );
                                                                     ^
otf2profile.cpp:933:66: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
         check_status( status, "Register global event callbacks." );
                                                                  ^
otf2profile.cpp:954:71: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
         check_status( status, "Read %" PRIu64 " events.", events_read );
                                                                       ^
otf2profile.cpp:965:61: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_status( status, "Close global definition reader." );
                                                             ^
otf2profile.cpp:967:60: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_status( status, "Close event files for reading." );
                                                            ^
otf2profile.cpp:986:78: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
         check_pointer( global_snap_reader, "Create global snapshots reader." );
                                                                              ^
otf2profile.cpp:996:74: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
             check_status( status, "Register global snapshots callbacks." );
                                                                          ^
otf2profile.cpp:1016:86: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
             check_status( status, "Read %" PRIu64 " snapshot records.", records_read );
                                                                                      ^
otf2profile.cpp:1030:57: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_status( OTF2_SUCCESS, "Delete reader handle." );
                                                         ^
otf2profile.cpp:1031:53: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_status( OTF2_SUCCESS, "Program finished." );
                                                     ^
otf2profile.cpp: In function ‘void otf2_print_anchor_file_information(OTF2_Reader*)’:
otf2profile.cpp:1320:43: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_status( status, "Read version." );
                                           ^
otf2profile.cpp:1332:46: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_status( status, "Read chunk size." );
                                              ^
otf2profile.cpp:1343:50: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_status( status, "Read file substrate." );
                                                  ^
otf2profile.cpp:1352:52: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_status( status, "Read compression mode." );
                                                    ^
otf2profile.cpp:1369:55: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_status( status, "Read number of locations." );
                                                       ^
otf2profile.cpp:1379:64: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_status( status, "Read number of global definitions." );
                                                                ^
otf2profile.cpp:1387:48: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_status( status, "Read machine name." );
                                                ^
otf2profile.cpp:1395:43: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_status( status, "Read creator." );
                                           ^
otf2profile.cpp:1403:47: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_status( status, "Read description." );
                                               ^
otf2profile.cpp:1413:55: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_status( status, "Read names of properties." );
                                                       ^
otf2profile.cpp:1426:57: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
         check_status( status, "Read value of property." );
                                                         ^
otf2profile.cpp:1437:52: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_status( status, "Read trace identifier." );
                                                    ^
otf2profile.cpp:1445:55: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_status( status, "Read number of snapshots." );
                                                       ^
otf2profile.cpp:1452:56: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_status( status, "Read Number of thumbnails." );
                                                        ^
otf2profile.cpp: In function ‘void otf2_print_thumbnails(OTF2_Reader*)’:
otf2profile.cpp:1495:59: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
         check_status( status, "Reading thumbnail header." );
                                                           ^
otf2profile.cpp:1533:63: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
         check_pointer( one_sample, "Allocating sample array." );
                                                               ^
otf2profile.cpp:1542:63: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
             check_status( status, "Reading thumbnail sample." );
                                                               ^
otf2profile.cpp: In function ‘void otf2_print_add_string(otf2_hash_table*, OTF2_StringRef64, size_t, const char*, ...)’:
otf2profile.cpp:1799:75: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_pointer( new_string, "Allocating memory for String definition." );
                                                                           ^
otf2profile.cpp: In function ‘void otf2_print_add_def64_name(const char*, otf2_hash_table*, otf2_hash_table*, uint64_t, OTF2_StringRef64)’:
otf2profile.cpp:1859:78: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_pointer( new_def, "Allocating memory for %s definition.", defClass );
                                                                              ^
otf2profile.cpp: In function ‘void otf2_print_add_metric(otf2_hash_table*, OTF2_MetricRef, OTF2_MetricRef, uint8_t, const OTF2_MetricMemberRef*)’:
otf2profile.cpp:1933:72: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_pointer( new_def, "Allocating memory for Metric definition." );
                                                                        ^
otf2profile.cpp: In function ‘void otf2_print_add_group(otf2_print_data*, OTF2_GroupRef, OTF2_StringRef, OTF2_GroupType, OTF2_Paradigm, OTF2_GroupFlag, uint32_t, const uint64_t*)’:
otf2profile.cpp:2001:71: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_pointer( new_def, "Allocating memory for Group definition." );
                                                                       ^
otf2profile.cpp: In function ‘void otf2_print_add_comm(otf2_print_data*, OTF2_CommRef, OTF2_StringRef, OTF2_GroupRef, OTF2_CommRef)’:
otf2profile.cpp:2145:70: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_pointer( new_def, "Allocating memory for Comm definition." );
                                                                      ^
otf2profile.cpp: In function ‘void otf2_print_add_rma_win(otf2_print_data*, OTF2_RmaWinRef, OTF2_StringRef, OTF2_CommRef)’:
otf2profile.cpp:2264:72: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_pointer( new_def, "Allocating memory for RmaWin definition." );
                                                                        ^
otf2profile.cpp: In function ‘void otf2_print_add_cart_topology(otf2_print_data*, OTF2_CartTopologyRef, OTF2_StringRef, OTF2_CommRef)’:
otf2profile.cpp:2350:78: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_pointer( new_def, "Allocating memory for CartTopology definition." );
                                                                              ^
otf2profile.cpp: In function ‘void otf2_print_add_calling_context(otf2_print_data*, OTF2_CallingContextRef, OTF2_RegionRef, OTF2_SourceCodeLocationRef, OTF2_CallingContextRef)’:
otf2profile.cpp:2470:78: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_pointer( new_def, "Out of memory for a CallingContext definition." );
                                                                              ^
otf2profile.cpp: In function ‘void otf2_print_add_calling_context_property(otf2_print_defs*, OTF2_CallingContextRef, OTF2_StringRef, OTF2_Type, OTF2_AttributeValue)’:
otf2profile.cpp:2529:88: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_pointer( property, "Out of memory for an CallingContextProperty definition." );
                                                                                        ^
otf2profile.cpp: In function ‘void otf2_print_add_paradigm_name(otf2_print_data*, OTF2_Paradigm, OTF2_StringRef, OTF2_ParadigmClass)’:
otf2profile.cpp:2778:79: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     check_pointer( new_paradigm, "Allocating memory for Paradigm definition." );
                                                                               ^
otf2profile.cpp: In function ‘void map_traverse_dense(uint64_t, uint64_t, void*)’:
otf2profile.cpp:6727:27: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     *( char** )userData = ",";
                           ^~~
otf2profile.cpp: In function ‘void map_traverse_sparse(uint64_t, uint64_t, void*)’:
otf2profile.cpp:6737:27: warning: ISO C++ forbids converting a string constant to ‘char*’ [-Wwrite-strings]
     *( char** )userData = ",";
                           ^~~
g++     -O2 -g  -I. -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -o otf2profile otf2_hash_table.o  otf2profile.o trace2profile.o handlers.o otf2_vector.o UTILS_Error.o UTILS_IO_Tools.o  -L/home/users/khuck/src/tau2/x86_64/otf2-gcc/lib -lotf2 -lrt  
/bin/cp otf2profile /home/users/khuck/src/tau2/x86_64/bin
make[1]: Leaving directory `/storage/users/khuck/src/tau2/utils/otf2profile'
*** COMPILING plugins DIRECTORY
make[1]: Entering directory `/storage/users/khuck/src/tau2/plugins'
*** COMPILING testplugins DIRECTORY
make[2]: Entering directory `/storage/users/khuck/src/tau2/plugins/testplugins'
g++    -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -O2 -g -fPIC   -fPIC -c Tau_plugin_phases.cpp -o tau_plugin_phases.o
g++    -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -O2 -g -fPIC   -fPIC -c Tau_plugin_function_registration_complete.cpp -o tau_plugin_function_registration_complete.o
g++    -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -O2 -g -fPIC   -fPIC -c Tau_plugin_atomic_event_trigger.cpp -o tau_plugin_atomic_event_trigger.o
g++    -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -O2 -g -fPIC   -fPIC -c Tau_plugin_atomic_event_registration_complete.cpp -o tau_plugin_atomic_event_registration_complete.o
g++    -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -O2 -g -fPIC   -fPIC -c Tau_plugin_end_of_execution.cpp -o tau_plugin_end_of_execution.o
g++    -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -O2 -g -fPIC   -fPIC -c Tau_plugin_interrupt_trigger.cpp -o tau_plugin_interrupt_trigger.o
g++    -shared  	         -o libtau_plugin_atomic_event_trigger.so tau_plugin_atomic_event_trigger.o
g++    -shared  	         -o libtau_plugin_function_registration_complete.so tau_plugin_function_registration_complete.o
g++    -shared  	         -o libtau_plugin_end_of_execution.so tau_plugin_end_of_execution.o
g++    -shared  	         -o libtau_plugin_atomic_event_registration_complete.so tau_plugin_atomic_event_registration_complete.o
g++    -shared  	         -o libtau_plugin_interrupt_trigger.so tau_plugin_interrupt_trigger.o
g++    -shared  	         -o libtau_plugin_phases.so tau_plugin_phases.o
/bin/cp libtau_plugin_phases.so libtau_plugin_function_registration_complete.so libtau_plugin_atomic_event_trigger.so libtau_plugin_atomic_event_registration_complete.so libtau_plugin_end_of_execution.so libtau_plugin_interrupt_trigger.so /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread/test_plugins
make[2]: Leaving directory `/storage/users/khuck/src/tau2/plugins/testplugins'
*** COMPILING examples DIRECTORY
make[2]: Entering directory `/storage/users/khuck/src/tau2/plugins/examples'
g++   -std=c++11 -DTAU_USE_STDCXX11   -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -O2 -g -fPIC   -fPIC -I. -g  -c Tau_plugin_example_memory_usage_async.cpp -o tau_plugin_example_memory_usage_async.o
g++   -std=c++11 -DTAU_USE_STDCXX11   -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -O2 -g -fPIC   -fPIC -I. -g  -c Tau_plugin_example_emulate_profile_snapshots_analysis_async.cpp -o tau_plugin_example_emulate_profile_snapshots_analysis_async.o
g++   -std=c++11 -DTAU_USE_STDCXX11   -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -O2 -g -fPIC   -fPIC -I. -g  -c Tau_plugin_example_load_balance_async.cpp -o tau_plugin_example_load_balance_async.o
g++    -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -O2 -g -fPIC   -fPIC -I. -g  -c Tau_plugin_example_analyze_node_profile_snapshots.cpp -o tau_plugin_example_analyze_node_profile_snapshots.o
g++   -std=c++11 -DTAU_USE_STDCXX11   -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -O2 -g -fPIC   -fPIC -I. -g  -c Tau_plugin_example_analyze_node_profile_snapshots_async.cpp -o tau_plugin_example_analyze_node_profile_snapshots_async.o
g++    -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -O2 -g -fPIC   -fPIC -I. -g  -c Tau_plugin_example_disable_instrumentation_runtime.cpp -o tau_plugin_example_disable_instrumentation_runtime.o
g++    -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -O2 -g -fPIC   -fPIC -I. -g  -c Tau_plugin_example_mpit_recommend_sharp_usage.cpp -o tau_plugin_example_mpit_recommend_sharp_usage.o
g++    -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -O2 -g -fPIC   -fPIC -I. -g  -c Tau_plugin_example_mpit_mvapich_free_unused_vbufs.cpp -o tau_plugin_example_free_unused_vbufs.o
g++    -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -O2 -g -fPIC   -fPIC -I. -g  -c Tau_plugin_sos.cpp -o tau_plugin_sos.o
g++    -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -O2 -g -fPIC   -fPIC -I. -g  -c TauSOS.cpp -o TauSOS.o
g++    -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -O2 -g -fPIC   -fPIC -I. -g  -std=c++11 -DTAU_USE_STDCXX11  -c Tau_plugin_thread_summary.cpp -o tau_plugin_thread_summary.o
g++    -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -O2 -g -fPIC   -fPIC -I. -g  -c Tau_plugin_example_selective_tracing.cpp -o tau_plugin_example_selective_tracing.o
g++    -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -O2 -g -fPIC   -fPIC -I. -g  -c Tau_plugin_example_profile_snapshot_trigger.cpp -o tau_plugin_example_profile_snapshot_trigger.o 
g++    -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -O2 -g -fPIC   -fPIC -I. -g  -c Tau_plugin_example_mpit_exchange_pvar_data.cpp -o tau_plugin_example_mpit_exchange_pvar_data.o
g++    -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -O2 -g -fPIC   -fPIC -I. -g  -c Tau_plugin_example_analyze_profile_snapshots.cpp -o tau_plugin_example_analyze_profile_snapshots.o
g++    -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -O2 -g -fPIC   -fPIC -I. -g  -c Tau_plugin_example_load_balance.cpp -o tau_plugin_example_load_balance.o
g++    -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -O2 -g -fPIC   -fPIC -I. -g   -c Tau_plugin_adios2.cpp -o tau_plugin_adios2.o
g++   -std=c++11 -DTAU_USE_STDCXX11   -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -O2 -g -fPIC   -fPIC -I. -g   -c Tau_sockets.cpp -o tau_sockets.o
g++   -std=c++11 -DTAU_USE_STDCXX11   -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -O2 -g -fPIC   -fPIC -I. -g   -c Tau_plugin_adios2_trace.cpp -o tau_plugin_adios2_trace.o
g++    -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -O2 -g -fPIC   -fPIC -I. -g  -c Tau_plugin_example_atomic_trigger.cpp -o tau_plugin_example_atomic_trigger.o
g++   -std=c++11 -DTAU_USE_STDCXX11   -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -O2 -g -fPIC   -fPIC -I. -g   -c Tau_plugin_example_null.cpp -o tau_plugin_example_null.o
g++   -std=c++11 -DTAU_USE_STDCXX11   -I/home/users/khuck/src/tau2/include -DPROFILING_ON            -DTAU_PAPI -I/packages/papi/5.7.0/include             -DTAU_GNU -DTAU_DOT_H_LESS_HEADERS      -DPTHREADS -DTAU_PTHREAD_PRELOAD -DTAU_UNIFY                -DTAU_LINUX_TIMERS                                 -DTAU_LARGEFILE -D_LARGEFILE64_SOURCE                    -DTAU_BFD   -DHAVE_GNU_DEMANGLE   -DHAVE_TR1_HASH_MAP    -DTAU_SS_ALLOC_SUPPORT  -DEBS_CLOCK_RES=1  -DTAU_STRSIGNAL_OK -DTAU_UNWIND -DTAU_USE_LIBUNWIND -I/home/users/khuck/src/tau2/x86_64/libunwind-1.3.1-gcc/include    -DTAU_TRACK_LD_LOADER        -DTAU_USE_TLS     -DTAU_PAPI_PERF_RAPL                     -I/home/users/khuck/src/tau2/x86_64/otf2-gcc/include -DTAU_OTF2    -DTAU_ELF_BFD  -DTAU_DWARF  -I/home/users/khuck/src/tau2/x86_64/libdwarf-gcc/include  -O2 -g -fPIC   -fPIC -I. -g   -c Tau_plugin_papi_components.cpp -o tau_plugin_papi_components.o
g++    -shared  	         -o libTAU-mpit-mvapich-free_unused_vbufs.so tau_plugin_example_free_unused_vbufs.o
g++    -shared  	         -o libTAU-mpit-recommend-sharp-usage-plugin.so  tau_plugin_example_mpit_recommend_sharp_usage.o
g++   tau_plugin_sos.o TauSOS.o  -shared  	         -o libTAU-sos-plugin.so
g++   -std=c++11 -DTAU_USE_STDCXX11  tau_plugin_adios2_trace.o   -shared  	         -o libTAU-adios2-trace-plugin.so
g++    -shared  	         -o libTAU-mpit-exchange-data.so tau_plugin_example_mpit_exchange_pvar_data.o
g++    -shared  	         -o libTAU-snapshot-trigger.so tau_plugin_example_profile_snapshot_trigger.o
g++    -shared  	         -o libTAU-load-balance.so tau_plugin_example_load_balance.o
g++   -std=c++11 -DTAU_USE_STDCXX11   -shared  	         -o  libTAU-memory-usage-async.so tau_plugin_example_memory_usage_async.o
g++   -std=c++11 -DTAU_USE_STDCXX11   -shared  	         -o libTAU-emulate-profiles-analysis-async.so tau_plugin_example_emulate_profile_snapshots_analysis_async.o
g++   -std=c++11 -DTAU_USE_STDCXX11  tau_plugin_example_null.o   -shared  	         -o libTAU-null-plugin.so
g++    -shared  	         -o libTAU-atomic-trigger.so tau_plugin_example_atomic_trigger.o
g++   -std=c++11 -DTAU_USE_STDCXX11   -shared  	         -o libTAU-analyze-node-profiles-async.so tau_plugin_example_analyze_node_profile_snapshots_async.o
g++    -shared  	         -o libTAU-selective-tracing.so tau_plugin_example_selective_tracing.o
g++   -std=c++11 -DTAU_USE_STDCXX11   -shared  	         -o libTAU-load-balance-async.so tau_plugin_example_load_balance_async.o
g++    -shared  	         -o libTAU-analyze-node-profiles.so tau_plugin_example_analyze_node_profile_snapshots.o
g++    -shared  	         -o libTAU-analyze-profiles.so tau_plugin_example_analyze_profile_snapshots.o 
g++    -shared  	         -o libTAU-thread-summary-plugin.so tau_plugin_thread_summary.o
g++   tau_plugin_adios2.o tau_sockets.o   -shared  	         -o libTAU-adios2-plugin.so
g++    -shared  	         -o libTAU-filter-plugin.so tau_plugin_example_disable_instrumentation_runtime.o 
g++   -std=c++11 -DTAU_USE_STDCXX11  tau_plugin_papi_components.o -L/packages/papi/5.7.0/lib/ -L/packages/papi/5.7.0/lib64/ -lpapi   -shared  	         -o libTAU-papi-components-plugin.so
/bin/cp libTAU-memory-usage-async.so libTAU-emulate-profiles-analysis-async.so libTAU-load-balance-async.so libTAU-analyze-node-profiles.so libTAU-analyze-node-profiles-async.so libTAU-filter-plugin.so libTAU-mpit-recommend-sharp-usage-plugin.so libTAU-mpit-mvapich-free_unused_vbufs.so libTAU-sos-plugin.so libTAU-thread-summary-plugin.so libTAU-selective-tracing.so libTAU-snapshot-trigger.so libTAU-mpit-exchange-data.so libTAU-analyze-profiles.so libTAU-load-balance.so libTAU-adios2-plugin.so libTAU-adios2-trace-plugin.so libTAU-atomic-trigger.so libTAU-null-plugin.so libTAU-papi-components-plugin.so /home/users/khuck/src/tau2/x86_64/lib/shared-papi-pthread
make[2]: Leaving directory `/storage/users/khuck/src/tau2/plugins/examples'
make[1]: Leaving directory `/storage/users/khuck/src/tau2/plugins'
 
Built /home/users/khuck/src/tau2/x86_64/lib/Makefile.tau-papi-pthread
***************** DONE ************************
[khuck@delphi tau2]$ cd examples/papi_component_plugin/
[khuck@delphi papi_component_plugin]$ ls
components.json  matmult.80s-160871,delphi.btr  matmult.c             reader.py            tau.conf
go.sh            matmult.80s-181370,delphi.btr  matmult_initialize.c  README               vg.log
log              matmult.80s-41730,delphi.btr   matmult_initialize.h  sockets.ppk
Makefile         matmult.80s-44751,delphi.btr   matmult_initialize.o  sourceme.sh
matmult          matmult.80s-50576,delphi.btr   matmult.o             tau_components.json
[khuck@delphi papi_component_plugin]$ more go.sh 
#!/bin/bash -e

rm -f core.*
rm -rf profile.* MULTI__*

# launch the program with the plugin
echo "With PAPI component plugin environment variables"
T="$(date +%s)"
export TAU_PLUGINS=libTAU-papi-components-plugin.so
export TAU_PLUGINS_PATH=../../x86_64/lib/shared-papi-mpi-pthread
mpirun -np 4 ./matmult
A="$(($(date +%s)-T))"
printf "Time to run tau: %02d hours %02d minutes %02d seconds.\n" "$((A/3600))" "$((A/60%60))" "$((A%60))"
unset TAU_PLUGINS
unset TAU_PLUGINS_PATH

#kill -INT $$

rm -f core.*
rm -rf profile.* MULTI__*

# launch the program with tau_exec
echo "With PAPI component plugin tau_exec"
T="$(date +%s)"
mpirun -np 4 tau_exec -T papi,mpi,pthread -papi_components ./matmult
A="$(($(date +%s)-T))"
printf "Time to run tau: %02d hours %02d minutes %02d seconds.\n" "$((A/3600))" "$((A/60%60))" "$((A%60))"


[khuck@delphi papi_component_plugin]$ tau_exec -T papi,serial,pthread -papi_components ./matmult
Iteration 0
Iteration 1
Iteration 2
Iteration 3
Iteration 4
Iteration 5
Iteration 6
Iteration 7
Iteration 8
Iteration 9
Iteration 10
Iteration 11
Iteration 12
Iteration 13
Iteration 14
Iteration 15
Iteration 16
Iteration 17
Iteration 18
Iteration 19
Iteration 20
Iteration 21
Iteration 22
Iteration 23
Iteration 24
Iteration 25
Iteration 26
Iteration 27
Iteration 28
Iteration 29
Iteration 30
Iteration 31
Iteration 32
Iteration 33
Iteration 34
Iteration 35
Iteration 36
Iteration 37
Iteration 38
Iteration 39
Iteration 40
Iteration 41
Iteration 42
Iteration 43
Iteration 44
Iteration 45
Iteration 46
Iteration 47
Iteration 48
Iteration 49
Iteration 50
Iteration 51
Iteration 52
Iteration 53
Iteration 54
Iteration 55
Iteration 56
Iteration 57
Iteration 58
Iteration 59
Iteration 60
Iteration 61
Iteration 62
Iteration 63
Iteration 64
Iteration 65
Iteration 66
Iteration 67
Iteration 68
Iteration 69
Iteration 70
Iteration 71
Iteration 72
Iteration 73
Iteration 74
Iteration 75
Iteration 76
Iteration 77
Iteration 78
Iteration 79
Iteration 80
Iteration 81
Iteration 82
Iteration 83
Iteration 84
Iteration 85
Iteration 86
Iteration 87
Iteration 88
Iteration 89
Iteration 90
Iteration 91
Iteration 92
Iteration 93
Iteration 94
Iteration 95
Iteration 96
Iteration 97
Iteration 98
Iteration 99
Done.
[khuck@delphi papi_component_plugin]$ pprof
Reading Profile files in profile.*

NODE 0;CONTEXT 0;THREAD 0:
---------------------------------------------------------------------------------------
%Time    Exclusive    Inclusive       #Call      #Subrs  Inclusive Name
              msec   total msec                          usec/call 
---------------------------------------------------------------------------------------
100.0        1,198        5,492           1           6    5492183 .TAU application
 78.1          758        4,291           1         104    4291249 main 
 63.7            2        3,497         100        1100      34978 do_work 
 49.1        2,697        2,697         100           0      26973 compute 
 14.2          777          777         100           0       7777 compute_interchange 
  0.6           35           35           2           0      17602 pthread_join
  0.2           10           10         300           0         33 initialize 
  0.1            7            7         300           0         26 allocateMatrix 
  0.0            2            2         300           0          9 freeMatrix 
  0.0            1            1           1           0       1797 read_cpu_stats
  0.0        0.315        0.315           4           0         79 pthread_create
  0.0        0.005        0.005           1           0          5 read_net_stats
  0.0        0.004        0.004           1           0          4 read_io_stats
---------------------------------------------------------------------------------------

USER EVENTS Profile :NODE 0, CONTEXT 0, THREAD 0
---------------------------------------------------------------------------------------
NumSamples   MaxValue   MinValue  MeanValue  Std. Dev.  Event Name
---------------------------------------------------------------------------------------
         5  2.418E+04  1.086E+04  2.099E+04       5160  Heap Memory Used (KB)
         5  4.382E+04  2.364E+04  3.874E+04       7768  Memory Footprint (VmRSS) (KB)
         5  4.386E+04  2.364E+04  3.972E+04       8039  Peak Memory Usage Resident Set Size (VmHWM) (KB)
         5       7.04       6.55      6.844       0.24  System load
         5          0          0          0          0  cpu: Guest %
         5      1.502          0     0.3334     0.5854  cpu: I/O Wait %
         5          0          0          0          0  cpu: IRQ %
         5      96.15      91.98      93.96      1.712  cpu: Idle %
         5          0          0          0          0  cpu: Nice %
         5          0          0          0          0  cpu: Steal %
         5      4.097     0.9807      2.006      1.096  cpu: System %
         5      5.237      2.117      3.639      1.329  cpu: User %
         5     0.3005          0    0.06285     0.1189  cpu: soft IRQ %
         5  9.759E+06       6000  2.496E+06   3.68E+06  eno1:rx:bytes
         5          0          0          0          0  eno1:rx:compressed
         5          0          0          0          0  eno1:rx:drops
         5          0          0          0          0  eno1:rx:errors
         5          0          0          0          0  eno1:rx:fifo
         5          0          0          0          0  eno1:rx:frames
         5          0          0          0          0  eno1:rx:multicast
         5       8000        100       3640       3459  eno1:rx:packets
         5  1.666E+06          0  5.828E+05  5.783E+05  eno1:tx:bytes
         5          0          0          0          0  eno1:tx:carrier
         5          0          0          0          0  eno1:tx:collisions
         5          0          0          0          0  eno1:tx:compressed
         5          0          0          0          0  eno1:tx:drops
         5          0          0          0          0  eno1:tx:errors
         5          0          0          0          0  eno1:tx:fifo
         5       9100          0       3260       3235  eno1:tx:packets
         5          0          0          0          0  io:cancelled_write_bytes
         5  3.307E+08  1.482E+06  7.946E+07  1.278E+08  io:rchar
         5  7.373E+06          0  1.802E+06  2.857E+06  io:read_bytes
         5   2.52E+04       2600       8100       8717  io:syscr
         5   1.33E+04          0       4520       4554  io:syscw
         5   4.59E+05          0  1.191E+05  1.711E+05  io:wchar
         5          0          0          0          0  io:write_bytes
         5  8.534E+04  8.522E+04  8.525E+04         41  meminfo:MemAvailable (MB)
         5  1.536E+04  1.464E+04  1.498E+04      261.1  meminfo:MemFree (MB)
         5  1.316E+05  1.316E+05  1.316E+05          0  meminfo:MemTotal (MB)
         5  1.258E+06  1.207E+06  1.248E+06   2.03E+04  program size (kB)
         4      52.73       34.8      46.76      7.011  rapl::RAPL_ENERGY_PKG (CPU Socket Power in Watts)
         5  1.096E+04       5962       9702       1926  resident set size (kB)
         5       4029       1921       3397        843  resident shared pages
---------------------------------------------------------------------------------------

NODE 0;CONTEXT 0;THREAD 1:
---------------------------------------------------------------------------------------
%Time    Exclusive    Inclusive       #Call      #Subrs  Inclusive Name
              msec   total msec                          usec/call 
---------------------------------------------------------------------------------------
100.0            2        4,376           1           1    4376289 .TAU application
100.0        4,374        4,374           1           0    4374225 addr=<0x7f2f66b5dac0> 

NODE 0;CONTEXT 0;THREAD 2:
---------------------------------------------------------------------------------------
%Time    Exclusive    Inclusive       #Call      #Subrs  Inclusive Name
              msec   total msec                          usec/call 
---------------------------------------------------------------------------------------
100.0           56        4,310           1           1    4310667 .TAU application
 98.7        4,254        4,254           1          45    4254505 Tau_papi_component_plugin_threaded_function(void*) 
  0.0        0.095        0.095           5           0         19 read_papi_components
  0.0        0.046        0.046           5           0          9 read_io_stats
  0.0        0.045        0.045           5           0          9 read_cpu_stats
  0.0        0.032        0.032           5           0          6 update_net_stats
  0.0         0.03         0.03           5           0          6 parse_proc_meminfo
  0.0         0.03         0.03           5           0          6 update_cpu_stats
  0.0        0.028        0.028           5           0          6 read_net_stats
  0.0        0.028        0.028           5           0          6 update_io_stats
  0.0        0.026        0.026           5           0          5 parse_proc_self_statm

NODE 0;CONTEXT 0;THREAD 3:
---------------------------------------------------------------------------------------
%Time    Exclusive    Inclusive       #Call      #Subrs  Inclusive Name
              msec   total msec                          usec/call 
---------------------------------------------------------------------------------------
100.0            2        3,791           1           1    3791771 .TAU application
 99.9        3,789        3,789           1           0    3789040 progress_engine 

NODE 0;CONTEXT 0;THREAD 4:
---------------------------------------------------------------------------------------
%Time    Exclusive    Inclusive       #Call      #Subrs  Inclusive Name
              msec   total msec                          usec/call 
---------------------------------------------------------------------------------------
100.0        -19.8        3,764           1           2    3764726 .TAU application
100.0        3,764        3,764           1           0    3764253 progress_engine 
  0.5           20           20           1           0      20270 pthread_join

FUNCTION SUMMARY (total):
---------------------------------------------------------------------------------------
%Time    Exclusive    Inclusive       #Call      #Subrs  Inclusive Name
              msec   total msec                          usec/call 
---------------------------------------------------------------------------------------
100.0        1,240       21,735           5          11    4347127 .TAU application
 34.8        7,553        7,553           2           0    3776646 progress_engine 
 20.1        4,374        4,374           1           0    4374225 addr=<0x7f2f66b5dac0> 
 19.7          758        4,291           1         104    4291249 main 
 19.6        4,254        4,254           1          45    4254505 Tau_papi_component_plugin_threaded_function(void*) 
 16.1            2        3,497         100        1100      34978 do_work 
 12.4        2,697        2,697         100           0      26973 compute 
  3.6          777          777         100           0       7777 compute_interchange 
  0.3           55           55           3           0      18491 pthread_join
  0.0           10           10         300           0         33 initialize 
  0.0            7            7         300           0         26 allocateMatrix 
  0.0            2            2         300           0          9 freeMatrix 
  0.0            1            1           6           0        307 read_cpu_stats
  0.0        0.315        0.315           4           0         79 pthread_create
  0.0        0.095        0.095           5           0         19 read_papi_components
  0.0         0.05         0.05           6           0          8 read_io_stats
  0.0        0.033        0.033           6           0          6 read_net_stats
  0.0        0.032        0.032           5           0          6 update_net_stats
  0.0         0.03         0.03           5           0          6 parse_proc_meminfo
  0.0         0.03         0.03           5           0          6 update_cpu_stats
  0.0        0.028        0.028           5           0          6 update_io_stats
  0.0        0.026        0.026           5           0          5 parse_proc_self_statm

FUNCTION SUMMARY (mean):
---------------------------------------------------------------------------------------
%Time    Exclusive    Inclusive       #Call      #Subrs  Inclusive Name
              msec   total msec                          usec/call 
---------------------------------------------------------------------------------------
100.0          248        4,347           1         2.2    4347127 .TAU application
 34.8        1,510        1,510         0.4           0    3776646 progress_engine 
 20.1          874          874         0.2           0    4374225 addr=<0x7f2f66b5dac0> 
 19.7          151          858         0.2        20.8    4291249 main 
 19.6          850          850         0.2           9    4254505 Tau_papi_component_plugin_threaded_function(void*) 
 16.1        0.445          699          20         220      34978 do_work 
 12.4          539          539          20           0      26973 compute 
  3.6          155          155          20           0       7777 compute_interchange 
  0.3           11           11         0.6           0      18491 pthread_join
  0.0            2            2          60           0         33 initialize 
  0.0            1            1          60           0         26 allocateMatrix 
  0.0        0.534        0.534          60           0          9 freeMatrix 
  0.0        0.368        0.368         1.2           0        307 read_cpu_stats
  0.0        0.063        0.063         0.8           0         79 pthread_create
  0.0        0.019        0.019           1           0         19 read_papi_components
  0.0         0.01         0.01         1.2           0          8 read_io_stats
  0.0       0.0066       0.0066         1.2           0          6 read_net_stats
  0.0       0.0064       0.0064           1           0          6 update_net_stats
  0.0        0.006        0.006           1           0          6 parse_proc_meminfo
  0.0        0.006        0.006           1           0          6 update_cpu_stats
  0.0       0.0056       0.0056           1           0          6 update_io_stats
  0.0       0.0052       0.0052           1           0          5 parse_proc_self_statm
[khuck@delphi papi_component_plugin]$ mv tau_components.json foo.json
[khuck@delphi papi_component_plugin]$ tau_exec -T papi,serial,pthread -papi_components ./matmult
Iteration 0
Iteration 1
Iteration 2
Iteration 3
Iteration 4
Iteration 5
Iteration 6
Iteration 7
Iteration 8
Iteration 9
Iteration 10
Iteration 11
Iteration 12
Iteration 13
Iteration 14
Iteration 15
Iteration 16
Iteration 17
Iteration 18
Iteration 19
Iteration 20
Iteration 21
Iteration 22
Iteration 23
Iteration 24
Iteration 25
Iteration 26
Iteration 27
Iteration 28
Iteration 29
Iteration 30
Iteration 31
Iteration 32
Iteration 33
Iteration 34
Iteration 35
Iteration 36
Iteration 37
Iteration 38
Iteration 39
Iteration 40
Iteration 41
Iteration 42
Iteration 43
Iteration 44
Iteration 45
Iteration 46
Iteration 47
Iteration 48
Iteration 49
Iteration 50
Iteration 51
Iteration 52
Iteration 53
Iteration 54
Iteration 55
Iteration 56
Iteration 57
Iteration 58
Iteration 59
Iteration 60
Iteration 61
Iteration 62
Iteration 63
Iteration 64
Iteration 65
Iteration 66
Iteration 67
Iteration 68
Iteration 69
Iteration 70
Iteration 71
Iteration 72
Iteration 73
Iteration 74
Iteration 75
Iteration 76
Iteration 77
Iteration 78
Iteration 79
Iteration 80
Iteration 81
Iteration 82
Iteration 83
Iteration 84
Iteration 85
Iteration 86
Iteration 87
Iteration 88
Iteration 89
Iteration 90
Iteration 91
Iteration 92
Iteration 93
Iteration 94
Iteration 95
Iteration 96
Iteration 97
Iteration 98
Iteration 99
Done.
[khuck@delphi papi_component_plugin]$ pprof
Reading Profile files in profile.*

NODE 0;CONTEXT 0;THREAD 0:
---------------------------------------------------------------------------------------
%Time    Exclusive    Inclusive       #Call      #Subrs  Inclusive Name
              msec   total msec                          usec/call 
---------------------------------------------------------------------------------------
100.0        1,037        5,313           1           6    5313967 .TAU application
 80.5          903        4,276           1         104    4276426 main 
 62.9            1        3,343         100        1100      33436 do_work 
 48.6        2,581        2,581         100           0      25818 compute 
 13.9          740          740         100           0       7403 compute_interchange 
  0.5           29           29           2           0      14518 pthread_join
  0.2            9            9         300           0         32 initialize 
  0.1            7            7         300           0         25 allocateMatrix 
  0.0            2            2         300           0          8 freeMatrix 
  0.0        0.271        0.271           4           0         68 pthread_create
  0.0        0.006        0.006           1           0          6 read_cpu_stats
  0.0        0.003        0.003           1           0          3 read_io_stats
  0.0        0.003        0.003           1           0          3 read_net_stats
---------------------------------------------------------------------------------------

USER EVENTS Profile :NODE 0, CONTEXT 0, THREAD 0
---------------------------------------------------------------------------------------
NumSamples   MaxValue   MinValue  MeanValue  Std. Dev.  Event Name
---------------------------------------------------------------------------------------
         5  3.231E+04   1.37E+04   2.76E+04       7209  Heap Memory Used (KB)
         5  5.205E+04  2.707E+04  4.593E+04       9655  Memory Footprint (VmRSS) (KB)
         5  5.208E+04  2.707E+04  4.702E+04       9975  Peak Memory Usage Resident Set Size (VmHWM) (KB)
         5       9.19       5.55      6.278      1.456  System load
         5          0          0          0          0  cpu0: Guest %
         5          0          0          0          0  cpu0: I/O Wait %
         5          0          0          0          0  cpu0: IRQ %
         5        100         88      95.49      5.179  cpu0: Idle %
         5          0          0          0          0  cpu0: Nice %
         5          0          0          0          0  cpu0: Steal %
         5          9          0      2.385      3.383  cpu0: System %
         5          3          0     0.7905      1.165  cpu0: User %
         5      6.667          0      1.333      2.667  cpu0: soft IRQ %
         5          0          0          0          0  cpu10: Guest %
         5          0          0          0          0  cpu10: I/O Wait %
         5          0          0          0          0  cpu10: IRQ %
         5        100       90.2      95.28      4.195  cpu10: Idle %
         5          0          0          0          0  cpu10: Nice %
         5          0          0          0          0  cpu10: Steal %
         5      6.931          0      2.955      2.723  cpu10: System %
         5      6.863          0      1.769       2.66  cpu10: User %
         5          0          0          0          0  cpu10: soft IRQ %
         5          0          0          0          0  cpu11: Guest %
         5     0.9804          0     0.1961     0.3922  cpu11: I/O Wait %
         5          0          0          0          0  cpu11: IRQ %
         5      99.03      85.71      95.18      5.254  cpu11: Idle %
         5          0          0          0          0  cpu11: Nice %
         5          0          0          0          0  cpu11: Steal %
         5      5.882          0      1.373      2.287  cpu11: System %
         5      14.29          0      3.249      5.536  cpu11: User %
         5          0          0          0          0  cpu11: soft IRQ %
         5          0          0          0          0  cpu12: Guest %
         5          0          0          0          0  cpu12: I/O Wait %
         5          0          0          0          0  cpu12: IRQ %
         5        100       93.2      97.85      2.565  cpu12: Idle %
         5          0          0          0          0  cpu12: Nice %
         5          0          0          0          0  cpu12: Steal %
         5      5.825          0      1.363      2.264  cpu12: System %
         5       1.98          0     0.7844     0.7389  cpu12: User %
         5          0          0          0          0  cpu12: soft IRQ %
         5          0          0          0          0  cpu13: Guest %
         5          0          0          0          0  cpu13: I/O Wait %
         5          0          0          0          0  cpu13: IRQ %
         5        100      84.31      93.92      5.631  cpu13: Idle %
         5          0          0          0          0  cpu13: Nice %
         5          0          0          0          0  cpu13: Steal %
         5      10.78          0      4.318      3.855  cpu13: System %
         5      4.902          0      1.761      1.903  cpu13: User %
         5          0          0          0          0  cpu13: soft IRQ %
         5          0          0          0          0  cpu14: Guest %
         5          0          0          0          0  cpu14: I/O Wait %
         5          0          0          0          0  cpu14: IRQ %
         5      83.33          0      30.44      30.71  cpu14: Idle %
         5          0          0          0          0  cpu14: Nice %
         5          0          0          0          0  cpu14: Steal %
         5      16.67          0      3.718      6.517  cpu14: System %
         5        100          0      65.84      36.67  cpu14: User %
         5          0          0          0          0  cpu14: soft IRQ %
         5          0          0          0          0  cpu15: Guest %
         5       40.4          0      8.281      16.07  cpu15: I/O Wait %
         5          0          0          0          0  cpu15: IRQ %
         5      99.02      45.45      83.88       19.7  cpu15: Idle %
         5          0          0          0          0  cpu15: Nice %
         5          0          0          0          0  cpu15: Steal %
         5      11.11          0      3.388       4.07  cpu15: System %
         5      14.29          0      3.849      5.421  cpu15: User %
         5       3.03          0     0.6061      1.212  cpu15: soft IRQ %
         5          0          0          0          0  cpu16: Guest %
         5      4.902          0     0.9804      1.961  cpu16: I/O Wait %
         5          0          0          0          0  cpu16: IRQ %
         5      99.02      85.71      93.62      5.198  cpu16: Idle %
         5          0          0          0          0  cpu16: Nice %
         5          0          0          0          0  cpu16: Steal %
         5      5.882          0      1.761      2.095  cpu16: System %
         5      14.29          0      3.634      5.396  cpu16: User %
         5          0          0          0          0  cpu16: soft IRQ %
         5          0          0          0          0  cpu17: Guest %
         5          0          0          0          0  cpu17: I/O Wait %
         5          0          0          0          0  cpu17: IRQ %
         5      99.02      71.43      91.93      10.34  cpu17: Idle %
         5          0          0          0          0  cpu17: Nice %
         5          0          0          0          0  cpu17: Steal %
         5      14.29     0.9709      3.838      5.238  cpu17: System %
         5      14.29          0      4.234      5.155  cpu17: User %
         5          0          0          0          0  cpu17: soft IRQ %
         5          0          0          0          0  cpu18: Guest %
         5       1.01          0      0.202      0.404  cpu18: I/O Wait %
         5          0          0          0          0  cpu18: IRQ %
         5        100      85.86      93.44      4.758  cpu18: Idle %
         5          0          0          0          0  cpu18: Nice %
         5          0          0          0          0  cpu18: Steal %
         5      8.824          0      3.551       2.95  cpu18: System %
         5      9.091          0      2.804      3.463  cpu18: User %
         5          0          0          0          0  cpu18: soft IRQ %
         5          0          0          0          0  cpu19: Guest %
         5          0          0          0          0  cpu19: I/O Wait %
         5          0          0          0          0  cpu19: IRQ %
         5        100      42.86      79.01      20.48  cpu19: Idle %
         5          0          0          0          0  cpu19: Nice %
         5          0          0          0          0  cpu19: Steal %
         5      42.86          0      12.66      16.01  cpu19: System %
         5      19.61          0      8.332      7.396  cpu19: User %
         5          0          0          0          0  cpu19: soft IRQ %
         5          0          0          0          0  cpu1: Guest %
         5          0          0          0          0  cpu1: I/O Wait %
         5          0          0          0          0  cpu1: IRQ %
         5        100      94.06      96.88      2.423  cpu1: Idle %
         5          0          0          0          0  cpu1: Nice %
         5          0          0          0          0  cpu1: Steal %
         5      5.941          0      1.577      2.225  cpu1: System %
         5      3.846          0      1.356      1.442  cpu1: User %
         5     0.9615          0     0.1923     0.3846  cpu1: soft IRQ %
         5          0          0          0          0  cpu20: Guest %
         5     0.9709          0     0.1942     0.3883  cpu20: I/O Wait %
         5          0          0          0          0  cpu20: IRQ %
         5      98.04      79.41      91.08      7.367  cpu20: Idle %
         5          0          0          0          0  cpu20: Nice %
         5          0          0          0          0  cpu20: Steal %
         5      3.922          0      1.173      1.567  cpu20: System %
         5      16.67      1.961      7.557      6.519  cpu20: User %
         5          0          0          0          0  cpu20: soft IRQ %
         5          0          0          0          0  cpu21: Guest %
         5          0          0          0          0  cpu21: I/O Wait %
         5          0          0          0          0  cpu21: IRQ %
         5      99.03       62.5      90.52      14.08  cpu21: Idle %
         5          0          0          0          0  cpu21: Nice %
         5          0          0          0          0  cpu21: Steal %
         5       12.5          0      3.094       4.76  cpu21: System %
         5         25     0.9709      6.382      9.338  cpu21: User %
         5          0          0          0          0  cpu21: soft IRQ %
         5          0          0          0          0  cpu22: Guest %
         5          0          0          0          0  cpu22: I/O Wait %
         5          0          0          0          0  cpu22: IRQ %
         5        100      97.09      98.83      1.132  cpu22: Idle %
         5          0          0          0          0  cpu22: Nice %
         5          0          0          0          0  cpu22: Steal %
         5     0.9804          0     0.3903      0.478  cpu22: System %
         5      1.942          0     0.7767     0.9513  cpu22: User %
         5          0          0          0          0  cpu22: soft IRQ %
         5          0          0          0          0  cpu23: Guest %
         5          0          0          0          0  cpu23: I/O Wait %
         5          0          0          0          0  cpu23: IRQ %
         5        100      97.06      98.63     0.9983  cpu23: Idle %
         5          0          0          0          0  cpu23: Nice %
         5          0          0          0          0  cpu23: Steal %
         5     0.9804          0     0.3922     0.4803  cpu23: System %
         5      1.961          0     0.9747     0.8727  cpu23: User %
         5          0          0          0          0  cpu23: soft IRQ %
         5          0          0          0          0  cpu24: Guest %
         5     0.9709          0     0.1942     0.3883  cpu24: I/O Wait %
         5          0          0          0          0  cpu24: IRQ %
         5        100      78.57      91.85      7.981  cpu24: Idle %
         5          0          0          0          0  cpu24: Nice %
         5          0          0          0          0  cpu24: Steal %
         5      5.102          0      1.411      1.897  cpu24: System %
         5      16.33          0      6.542      6.692  cpu24: User %
         5          0          0          0          0  cpu24: soft IRQ %
         5          0          0          0          0  cpu25: Guest %
         5     0.9615          0     0.1923     0.3846  cpu25: I/O Wait %
         5          0          0          0          0  cpu25: IRQ %
         5        100      81.44       92.2      6.812  cpu25: Idle %
         5          0          0          0          0  cpu25: Nice %
         5          0          0          0          0  cpu25: Steal %
         5      16.49          0      5.452      5.907  cpu25: System %
         5      5.769          0       2.16      2.146  cpu25: User %
         5          0          0          0          0  cpu25: soft IRQ %
         5          0          0          0          0  cpu26: Guest %
         5          0          0          0          0  cpu26: I/O Wait %
         5          0          0          0          0  cpu26: IRQ %
         5        100      85.71      96.36      5.357  cpu26: Idle %
         5          0          0          0          0  cpu26: Nice %
         5          0          0          0          0  cpu26: Steal %
         5     0.9804          0     0.3903      0.478  cpu26: System %
         5      14.29          0      3.251      5.535  cpu26: User %
         5          0          0          0          0  cpu26: soft IRQ %
         5          0          0          0          0  cpu27: Guest %
         5          0          0          0          0  cpu27: I/O Wait %
         5          0          0          0          0  cpu27: IRQ %
         5        100      64.71      91.17      13.38  cpu27: Idle %
         5          0          0          0          0  cpu27: Nice %
         5          0          0          0          0  cpu27: Steal %
         5      7.843          0      2.549      3.257  cpu27: System %
         5      27.45          0      6.278       10.6  cpu27: User %
         5          0          0          0          0  cpu27: soft IRQ %
         5          0          0          0          0  cpu28: Guest %
         5     0.9804          0     0.1961     0.3922  cpu28: I/O Wait %
         5          0          0          0          0  cpu28: IRQ %
         5        100      88.24      96.87      4.403  cpu28: Idle %
         5          0          0          0          0  cpu28: Nice %
         5          0          0          0          0  cpu28: Steal %
         5      2.941          0     0.7805      1.143  cpu28: System %
         5      7.843          0      2.157      2.936  cpu28: User %
         5          0          0          0          0  cpu28: soft IRQ %
         5          0          0          0          0  cpu29: Guest %
         5          0          0          0          0  cpu29: I/O Wait %
         5          0          0          0          0  cpu29: IRQ %
         5        100       87.5      96.91      4.762  cpu29: Idle %
         5          0          0          0          0  cpu29: Nice %
         5          0          0          0          0  cpu29: Steal %
         5          0          0          0          0  cpu29: System %
         5       12.5          0      3.088      4.762  cpu29: User %
         5          0          0          0          0  cpu29: soft IRQ %
         5          0          0          0          0  cpu2: Guest %
         5          0          0          0          0  cpu2: I/O Wait %
         5          0          0          0          0  cpu2: IRQ %
         5        100      89.11      95.87      4.214  cpu2: Idle %
         5          0          0          0          0  cpu2: Nice %
         5          0          0          0          0  cpu2: Steal %
         5      9.901          0       2.37       3.79  cpu2: System %
         5      5.882          0      1.763      2.182  cpu2: User %
         5          0          0          0          0  cpu2: soft IRQ %
         5          0          0          0          0  cpu30: Guest %
         5     0.9709          0     0.1942     0.3883  cpu30: I/O Wait %
         5          0          0          0          0  cpu30: IRQ %
         5        100       90.1      95.88      4.657  cpu30: Idle %
         5          0          0          0          0  cpu30: Nice %
         5          0          0          0          0  cpu30: Steal %
         5       2.97          0      1.178       1.15  cpu30: System %
         5      6.931          0      2.745      3.363  cpu30: User %
         5          0          0          0          0  cpu30: soft IRQ %
         5          0          0          0          0  cpu31: Guest %
         5      17.82          0      3.564      7.129  cpu31: I/O Wait %
         5          0          0          0          0  cpu31: IRQ %
         5        100      78.22      93.08      8.219  cpu31: Idle %
         5          0          0          0          0  cpu31: Nice %
         5          0          0          0          0  cpu31: Steal %
         5      5.941          0      1.578      2.224  cpu31: System %
         5       3.96          0      1.776      1.458  cpu31: User %
         5          0          0          0          0  cpu31: soft IRQ %
         5          0          0          0          0  cpu32: Guest %
         5       3.96          0     0.7921      1.584  cpu32: I/O Wait %
         5          0          0          0          0  cpu32: IRQ %
         5        100      78.43      90.58      8.052  cpu32: Idle %
         5          0          0          0          0  cpu32: Nice %
         5          0          0          0          0  cpu32: Steal %
         5      12.75          0      4.314      4.497  cpu32: System %
         5      10.78          0      4.314       4.54  cpu32: User %
         5          0          0          0          0  cpu32: soft IRQ %
         5          0          0          0          0  cpu33: Guest %
         5          0          0          0          0  cpu33: I/O Wait %
         5          0          0          0          0  cpu33: IRQ %
         5        100      85.71      95.39      5.228  cpu33: Idle %
         5          0          0          0          0  cpu33: Nice %
         5          0          0          0          0  cpu33: Steal %
         5     0.9804          0     0.5844     0.4772  cpu33: System %
         5      14.29          0      4.022      5.435  cpu33: User %
         5          0          0          0          0  cpu33: soft IRQ %
         5          0          0          0          0  cpu34: Guest %
         5          0          0          0          0  cpu34: I/O Wait %
         5          0          0          0          0  cpu34: IRQ %
         5      99.02      83.33       95.1      5.981  cpu34: Idle %
         5          0          0          0          0  cpu34: Nice %
         5          0          0          0          0  cpu34: Steal %
         5     0.9804          0     0.5863     0.4788  cpu34: System %
         5      16.67          0      4.312      6.251  cpu34: User %
         5          0          0          0          0  cpu34: soft IRQ %
         5          0          0          0          0  cpu35: Guest %
         5     0.9804          0     0.1961     0.3922  cpu35: I/O Wait %
         5          0          0          0          0  cpu35: IRQ %
         5        100      90.29      96.49      3.719  cpu35: Idle %
         5          0          0          0          0  cpu35: Nice %
         5          0          0          0          0  cpu35: Steal %
         5      5.825          0      1.559      2.178  cpu35: System %
         5      3.922          0      1.755      1.789  cpu35: User %
         5          0          0          0          0  cpu35: soft IRQ %
         5          0          0          0          0  cpu36: Guest %
         5          0          0          0          0  cpu36: I/O Wait %
         5          0          0          0          0  cpu36: IRQ %
         5        100      93.07      98.23      2.685  cpu36: Idle %
         5          0          0          0          0  cpu36: Nice %
         5          0          0          0          0  cpu36: Steal %
         5       1.98          0     0.5883     0.7893  cpu36: System %
         5       4.95          0      1.182       1.92  cpu36: User %
         5          0          0          0          0  cpu36: soft IRQ %
         5          0          0          0          0  cpu37: Guest %
         5          0          0          0          0  cpu37: I/O Wait %
         5          0          0          0          0  cpu37: IRQ %
         5      99.02      42.86      86.41       21.8  cpu37: Idle %
         5          0          0          0          0  cpu37: Nice %
         5          0          0          0          0  cpu37: Steal %
         5      42.86     0.9804      10.54      16.19  cpu37: System %
         5      14.29          0      3.051       5.63  cpu37: User %
         5          0          0          0          0  cpu37: soft IRQ %
         5          0          0          0          0  cpu38: Guest %
         5          0          0          0          0  cpu38: I/O Wait %
         5          0          0          0          0  cpu38: IRQ %
         5      98.04      85.71       94.4      4.544  cpu38: Idle %
         5          0          0          0          0  cpu38: Nice %
         5          0          0          0          0  cpu38: Steal %
         5      14.29     0.9804      5.018      4.939  cpu38: System %
         5     0.9804          0     0.5844     0.4772  cpu38: User %
         5          0          0          0          0  cpu38: soft IRQ %
         5          0          0          0          0  cpu39: Guest %
         5          0          0          0          0  cpu39: I/O Wait %
         5          0          0          0          0  cpu39: IRQ %
         5        100      94.17      97.85      2.335  cpu39: Idle %
         5          0          0          0          0  cpu39: Nice %
         5          0          0          0          0  cpu39: Steal %
         5      4.854          0      1.167      1.882  cpu39: System %
         5      2.941          0     0.9785      1.074  cpu39: User %
         5          0          0          0          0  cpu39: soft IRQ %
         5          0          0          0          0  cpu3: Guest %
         5       3.03          0     0.6061      1.212  cpu3: I/O Wait %
         5          0          0          0          0  cpu3: IRQ %
         5      99.03      57.14      85.43      16.11  cpu3: Idle %
         5          0          0          0          0  cpu3: Nice %
         5          0          0          0          0  cpu3: Steal %
         5      19.19          0      7.472       7.78  cpu3: System %
         5      28.57          0      6.495      11.07  cpu3: User %
         5          0          0          0          0  cpu3: soft IRQ %
         5          0          0          0          0  cpu40: Guest %
         5          0          0          0          0  cpu40: I/O Wait %
         5          0          0          0          0  cpu40: IRQ %
         5        100      91.26      98.06      3.419  cpu40: Idle %
         5          0          0          0          0  cpu40: Nice %
         5          0          0          0          0  cpu40: Steal %
         5      1.942          0     0.3883     0.7767  cpu40: System %
         5      6.796          0      1.553      2.648  cpu40: User %
         5          0          0          0          0  cpu40: soft IRQ %
         5          0          0          0          0  cpu41: Guest %
         5          0          0          0          0  cpu41: I/O Wait %
         5          0          0          0          0  cpu41: IRQ %
         5        100      93.14      98.24      2.588  cpu41: Idle %
         5          0          0          0          0  cpu41: Nice %
         5          0          0          0          0  cpu41: Steal %
         5      5.882          0      1.371      2.287  cpu41: System %
         5     0.9804          0     0.3903      0.478  cpu41: User %
         5          0          0          0          0  cpu41: soft IRQ %
         5          0          0          0          0  cpu42: Guest %
         5          0          0          0          0  cpu42: I/O Wait %
         5          0          0          0          0  cpu42: IRQ %
         5        100      99.04      99.81     0.3846  cpu42: Idle %
         5          0          0          0          0  cpu42: Nice %
         5          0          0          0          0  cpu42: Steal %
         5          0          0          0          0  cpu42: System %
         5     0.9615          0     0.1923     0.3846  cpu42: User %
         5          0          0          0          0  cpu42: soft IRQ %
         5          0          0          0          0  cpu43: Guest %
         5      1.042          0     0.2083     0.4167  cpu43: I/O Wait %
         5          0          0          0          0  cpu43: IRQ %
         5      98.06      79.17      89.78      6.551  cpu43: Idle %
         5          0          0          0          0  cpu43: Nice %
         5          0          0          0          0  cpu43: Steal %
         5       4.95          0      2.414      1.876  cpu43: System %
         5      15.62          0      7.601      6.194  cpu43: User %
         5          0          0          0          0  cpu43: soft IRQ %
         5          0          0          0          0  cpu44: Guest %
         5          0          0          0          0  cpu44: I/O Wait %
         5          0          0          0          0  cpu44: IRQ %
         5        100       87.5      95.74      4.404  cpu44: Idle %
         5          0          0          0          0  cpu44: Nice %
         5          0          0          0          0  cpu44: Steal %
         5      3.883          0     0.7767      1.553  cpu44: System %
         5       12.5          0      3.478      4.569  cpu44: User %
         5          0          0          0          0  cpu44: soft IRQ %
         5          0          0          0          0  cpu45: Guest %
         5          0          0          0          0  cpu45: I/O Wait %
         5          0          0          0          0  cpu45: IRQ %
         5        100      98.06      99.42     0.7767  cpu45: Idle %
         5          0          0          0          0  cpu45: Nice %
         5          0          0          0          0  cpu45: Steal %
         5     0.9709          0     0.1942     0.3883  cpu45: System %
         5      1.942          0     0.3883     0.7767  cpu45: User %
         5          0          0          0          0  cpu45: soft IRQ %
         5          0          0          0          0  cpu46: Guest %
         5     0.9901          0      0.396      0.485  cpu46: I/O Wait %
         5          0          0          0          0  cpu46: IRQ %
         5      99.02       87.5      94.74       4.64  cpu46: Idle %
         5          0          0          0          0  cpu46: Nice %
         5          0          0          0          0  cpu46: Steal %
         5       1.98          0     0.5921     0.7911  cpu46: System %
         5       12.5          0      4.276      4.581  cpu46: User %
         5          0          0          0          0  cpu46: soft IRQ %
         5          0          0          0          0  cpu47: Guest %
         5          0          0          0          0  cpu47: I/O Wait %
         5          0          0          0          0  cpu47: IRQ %
         5        100      98.06      99.22     0.9513  cpu47: Idle %
         5          0          0          0          0  cpu47: Nice %
         5          0          0          0          0  cpu47: Steal %
         5          0          0          0          0  cpu47: System %
         5      1.942          0     0.7767     0.9513  cpu47: User %
         5          0          0          0          0  cpu47: soft IRQ %
         5          0          0          0          0  cpu48: Guest %
         5          0          0          0          0  cpu48: I/O Wait %
         5          0          0          0          0  cpu48: IRQ %
         5        100      87.25      93.39      5.258  cpu48: Idle %
         5          0          0          0          0  cpu48: Nice %
         5          0          0          0          0  cpu48: Steal %
         5      4.854          0      1.559      2.003  cpu48: System %
         5       12.5          0      5.047      5.095  cpu48: User %
         5          0          0          0          0  cpu48: soft IRQ %
         5          0          0          0          0  cpu49: Guest %
         5     0.9804          0     0.1961     0.3922  cpu49: I/O Wait %
         5          0          0          0          0  cpu49: IRQ %
         5      99.03      85.29      92.39      5.303  cpu49: Idle %
         5          0          0          0          0  cpu49: Nice %
         5          0          0          0          0  cpu49: Steal %
         5      6.931          0      2.365      2.475  cpu49: System %
         5       12.5          0      5.049      5.458  cpu49: User %
         5          0          0          0          0  cpu49: soft IRQ %
         5          0          0          0          0  cpu4: Guest %
         5     0.9709          0     0.1942     0.3883  cpu4: I/O Wait %
         5          0          0          0          0  cpu4: IRQ %
         5      97.06      81.55      90.32      5.759  cpu4: Idle %
         5          0          0          0          0  cpu4: Nice %
         5          0          0          0          0  cpu4: Steal %
         5      15.53          0      4.087      5.836  cpu4: System %
         5      14.29      1.942      5.402      4.502  cpu4: User %
         5          0          0          0          0  cpu4: soft IRQ %
         5          0          0          0          0  cpu50: Guest %
         5          0          0          0          0  cpu50: I/O Wait %
         5          0          0          0          0  cpu50: IRQ %
         5        100      98.04      99.22     0.7332  cpu50: Idle %
         5          0          0          0          0  cpu50: Nice %
         5          0          0          0          0  cpu50: Steal %
         5          0          0          0          0  cpu50: System %
         5      1.961          0     0.7824     0.7332  cpu50: User %
         5          0          0          0          0  cpu50: soft IRQ %
         5          0          0          0          0  cpu51: Guest %
         5     0.9804          0     0.1961     0.3922  cpu51: I/O Wait %
         5          0          0          0          0  cpu51: IRQ %
         5        100       12.5      79.18      33.55  cpu51: Idle %
         5          0          0          0          0  cpu51: Nice %
         5          0          0          0          0  cpu51: Steal %
         5         25          0      7.142       9.37  cpu51: System %
         5       62.5          0      13.48      24.55  cpu51: User %
         5          0          0          0          0  cpu51: soft IRQ %
         5          0          0          0          0  cpu52: Guest %
         5          0          0          0          0  cpu52: I/O Wait %
         5          0          0          0          0  cpu52: IRQ %
         5        100      92.23      96.67      3.368  cpu52: Idle %
         5          0          0          0          0  cpu52: Nice %
         5          0          0          0          0  cpu52: Steal %
         5      6.796          0      1.755      2.635  cpu52: System %
         5       4.95          0      1.576      1.837  cpu52: User %
         5          0          0          0          0  cpu52: soft IRQ %
         5          0          0          0          0  cpu53: Guest %
         5          0          0          0          0  cpu53: I/O Wait %
         5          0          0          0          0  cpu53: IRQ %
         5        100         75      93.63      9.466  cpu53: Idle %
         5          0          0          0          0  cpu53: Nice %
         5          0          0          0          0  cpu53: Steal %
         5       12.5          0       3.48      4.893  cpu53: System %
         5       12.5          0       2.89      4.825  cpu53: User %
         5          0          0          0          0  cpu53: soft IRQ %
         5          0          0          0          0  cpu54: Guest %
         5     0.9804          0     0.1961     0.3922  cpu54: I/O Wait %
         5          0          0          0          0  cpu54: IRQ %
         5       95.1      71.43      88.81      8.844  cpu54: Idle %
         5          0          0          0          0  cpu54: Nice %
         5          0          0          0          0  cpu54: Steal %
         5      14.29          0      5.598      5.497  cpu54: System %
         5      14.29          0      5.399      4.751  cpu54: User %
         5          0          0          0          0  cpu54: soft IRQ %
         5          0          0          0          0  cpu55: Guest %
         5          0          0          0          0  cpu55: I/O Wait %
         5          0          0          0          0  cpu55: IRQ %
         5        100      65.69      92.55      13.48  cpu55: Idle %
         5          0          0          0          0  cpu55: Nice %
         5          0          0          0          0  cpu55: Steal %
         5      6.863          0      1.373      2.745  cpu55: System %
         5      27.45          0      6.078      10.75  cpu55: User %
         5          0          0          0          0  cpu55: soft IRQ %
         5          0          0          0          0  cpu56: Guest %
         5          0          0          0          0  cpu56: I/O Wait %
         5          0          0          0          0  cpu56: IRQ %
         5        100      82.83      92.83      6.973  cpu56: Idle %
         5          0          0          0          0  cpu56: Nice %
         5          0          0          0          0  cpu56: Steal %
         5      12.12          0      4.001      4.426  cpu56: System %
         5      9.804          0      3.165      3.807  cpu56: User %
         5          0          0          0          0  cpu56: soft IRQ %
         5          0          0          0          0  cpu57: Guest %
         5          0          0          0          0  cpu57: I/O Wait %
         5          0          0          0          0  cpu57: IRQ %
         5        100      77.67      94.56      8.497  cpu57: Idle %
         5          0          0          0          0  cpu57: Nice %
         5          0          0          0          0  cpu57: Steal %
         5      6.796          0      1.751       2.56  cpu57: System %
         5      15.53          0      3.693      5.965  cpu57: User %
         5          0          0          0          0  cpu57: soft IRQ %
         5          0          0          0          0  cpu58: Guest %
         5          0          0          0          0  cpu58: I/O Wait %
         5          0          0          0          0  cpu58: IRQ %
         5        100      98.04      99.41     0.7834  cpu58: Idle %
         5          0          0          0          0  cpu58: Nice %
         5          0          0          0          0  cpu58: Steal %
         5     0.9804          0     0.1961     0.3922  cpu58: System %
         5     0.9804          0     0.3903      0.478  cpu58: User %
         5          0          0          0          0  cpu58: soft IRQ %
         5          0          0          0          0  cpu59: Guest %
         5          0          0          0          0  cpu59: I/O Wait %
         5          0          0          0          0  cpu59: IRQ %
         5        100      97.06      99.02      1.074  cpu59: Idle %
         5          0          0          0          0  cpu59: Nice %
         5          0          0          0          0  cpu59: Steal %
         5      1.961          0     0.5882     0.7843  cpu59: System %
         5     0.9804          0     0.3903      0.478  cpu59: User %
         5          0          0          0          0  cpu59: soft IRQ %
         5          0          0          0          0  cpu5: Guest %
         5     0.9709          0     0.1942     0.3883  cpu5: I/O Wait %
         5          0          0          0          0  cpu5: IRQ %
         5        100         84      94.27       6.18  cpu5: Idle %
         5          0          0          0          0  cpu5: Nice %
         5          0          0          0          0  cpu5: Steal %
         5          9          0      2.581      3.326  cpu5: System %
         5          7          0      2.953      3.241  cpu5: User %
         5          0          0          0          0  cpu5: soft IRQ %
         5          0          0          0          0  cpu60: Guest %
         5          0          0          0          0  cpu60: I/O Wait %
         5          0          0          0          0  cpu60: IRQ %
         5        100      96.04      98.24      1.571  cpu60: Idle %
         5          0          0          0          0  cpu60: Nice %
         5          0          0          0          0  cpu60: Steal %
         5       3.96          0     0.9844      1.534  cpu60: System %
         5      1.942          0      0.773     0.9467  cpu60: User %
         5          0          0          0          0  cpu60: soft IRQ %
         5          0          0          0          0  cpu61: Guest %
         5          0          0          0          0  cpu61: I/O Wait %
         5          0          0          0          0  cpu61: IRQ %
         5        100      95.15      98.25      1.669  cpu61: Idle %
         5          0          0          0          0  cpu61: Nice %
         5          0          0          0          0  cpu61: Steal %
         5      4.854          0     0.9709      1.942  cpu61: System %
         5      1.942          0     0.7786     0.7271  cpu61: User %
         5          0          0          0          0  cpu61: soft IRQ %
         5          0          0          0          0  cpu62: Guest %
         5          0          0          0          0  cpu62: I/O Wait %
         5          0          0          0          0  cpu62: IRQ %
         5        100       87.5      96.72      4.732  cpu62: Idle %
         5          0          0          0          0  cpu62: Nice %
         5          0          0          0          0  cpu62: Steal %
         5     0.9804          0     0.1961     0.3922  cpu62: System %
         5       12.5          0      3.083      4.842  cpu62: User %
         5          0          0          0          0  cpu62: soft IRQ %
         5          0          0          0          0  cpu63: Guest %
         5          0          0          0          0  cpu63: I/O Wait %
         5          0          0          0          0  cpu63: IRQ %
         5        100      91.18      97.25      3.362  cpu63: Idle %
         5          0          0          0          0  cpu63: Nice %
         5          0          0          0          0  cpu63: Steal %
         5      3.922          0      1.373      1.709  cpu63: System %
         5      5.882          0      1.373      2.287  cpu63: User %
         5          0          0          0          0  cpu63: soft IRQ %
         5          0          0          0          0  cpu64: Guest %
         5          0          0          0          0  cpu64: I/O Wait %
         5          0          0          0          0  cpu64: IRQ %
         5        100      83.33      93.95      6.532  cpu64: Idle %
         5          0          0          0          0  cpu64: Nice %
         5          0          0          0          0  cpu64: Steal %
         5      2.913          0     0.7786      1.133  cpu64: System %
         5      16.67          0      5.275      6.368  cpu64: User %
         5          0          0          0          0  cpu64: soft IRQ %
         5          0          0          0          0  cpu65: Guest %
         5          1          0        0.2        0.4  cpu65: I/O Wait %
         5          0          0          0          0  cpu65: IRQ %
         5        100         86      96.81      5.423  cpu65: Idle %
         5          0          0          0          0  cpu65: Nice %
         5          0          0          0          0  cpu65: Steal %
         5          3          0     0.7961      1.166  cpu65: System %
         5         10          0      2.192      3.922  cpu65: User %
         5          0          0          0          0  cpu65: soft IRQ %
         5          0          0          0          0  cpu66: Guest %
         5      27.45          0       5.49      10.98  cpu66: I/O Wait %
         5          0          0          0          0  cpu66: IRQ %
         5        100      67.65      92.54      12.53  cpu66: Idle %
         5          0          0          0          0  cpu66: Nice %
         5          0          0          0          0  cpu66: Steal %
         5       1.98          0     0.5921     0.7911  cpu66: System %
         5      3.922          0      1.375      1.469  cpu66: User %
         5          0          0          0          0  cpu66: soft IRQ %
         5          0          0          0          0  cpu67: Guest %
         5          0          0          0          0  cpu67: I/O Wait %
         5          0          0          0          0  cpu67: IRQ %
         5        100      98.04      99.22     0.7332  cpu67: Idle %
         5          0          0          0          0  cpu67: Nice %
         5          0          0          0          0  cpu67: Steal %
         5     0.9804          0     0.1961     0.3922  cpu67: System %
         5      1.961          0     0.5863     0.7834  cpu67: User %
         5          0          0          0          0  cpu67: soft IRQ %
         5          0          0          0          0  cpu68: Guest %
         5          0          0          0          0  cpu68: I/O Wait %
         5          0          0          0          0  cpu68: IRQ %
         5        100       95.1      98.83      1.901  cpu68: Idle %
         5          0          0          0          0  cpu68: Nice %
         5          0          0          0          0  cpu68: Steal %
         5      4.902          0     0.9804      1.961  cpu68: System %
         5     0.9615          0     0.1923     0.3846  cpu68: User %
         5          0          0          0          0  cpu68: soft IRQ %
         5          0          0          0          0  cpu69: Guest %
         5     0.9615          0     0.1923     0.3846  cpu69: I/O Wait %
         5          0          0          0          0  cpu69: IRQ %
         5        100      71.43      92.74      10.84  cpu69: Idle %
         5          0          0          0          0  cpu69: Nice %
         5          0          0          0          0  cpu69: Steal %
         5     0.9615          0     0.1923     0.3846  cpu69: System %
         5      28.57          0      6.876      10.92  cpu69: User %
         5          0          0          0          0  cpu69: soft IRQ %
         5          0          0          0          0  cpu6: Guest %
         5     0.9709          0     0.1942     0.3883  cpu6: I/O Wait %
         5          0          0          0          0  cpu6: IRQ %
         5      98.06       87.5      93.11      3.937  cpu6: Idle %
         5          0          0          0          0  cpu6: Nice %
         5          0          0          0          0  cpu6: Steal %
         5      3.061          0      1.591      1.035  cpu6: System %
         5       12.5          0      5.101      4.498  cpu6: User %
         5          0          0          0          0  cpu6: soft IRQ %
         5          0          0          0          0  cpu70: Guest %
         5     0.9615          0     0.1923     0.3846  cpu70: I/O Wait %
         5          0          0          0          0  cpu70: IRQ %
         5        100      92.31      97.88      2.877  cpu70: Idle %
         5          0          0          0          0  cpu70: Nice %
         5          0          0          0          0  cpu70: Steal %
         5      1.923          0     0.3846     0.7692  cpu70: System %
         5      4.808          0      1.548      1.784  cpu70: User %
         5          0          0          0          0  cpu70: soft IRQ %
         5          0          0          0          0  cpu71: Guest %
         5          0          0          0          0  cpu71: I/O Wait %
         5          0          0          0          0  cpu71: IRQ %
         5        100      91.26      97.86      3.386  cpu71: Idle %
         5          0          0          0          0  cpu71: Nice %
         5          0          0          0          0  cpu71: Steal %
         5      6.796          0      1.359      2.718  cpu71: System %
         5      1.942          0     0.7767     0.9513  cpu71: User %
         5          0          0          0          0  cpu71: soft IRQ %
         5          0          0          0          0  cpu7: Guest %
         5          0          0          0          0  cpu7: I/O Wait %
         5          0          0          0          0  cpu7: IRQ %
         5        100         75      93.24      9.252  cpu7: Idle %
         5          0          0          0          0  cpu7: Nice %
         5          0          0          0          0  cpu7: Steal %
         5       12.5          0      3.484      4.736  cpu7: System %
         5       12.5          0      3.275      4.731  cpu7: User %
         5          0          0          0          0  cpu7: soft IRQ %
         5          0          0          0          0  cpu8: Guest %
         5      15.69          0      3.137      6.275  cpu8: I/O Wait %
         5          0          0          0          0  cpu8: IRQ %
         5      99.02      77.45      90.79       8.72  cpu8: Idle %
         5          0          0          0          0  cpu8: Nice %
         5          0          0          0          0  cpu8: Steal %
         5      5.882          0      1.567      2.201  cpu8: System %
         5      16.67          0      4.506      6.159  cpu8: User %
         5          0          0          0          0  cpu8: soft IRQ %
         5          0          0          0          0  cpu9: Guest %
         5      1.961          0     0.3922     0.7843  cpu9: I/O Wait %
         5          0          0          0          0  cpu9: IRQ %
         5        100      88.35      94.13       3.74  cpu9: Idle %
         5          0          0          0          0  cpu9: Nice %
         5          0          0          0          0  cpu9: Steal %
         5      2.913          0      1.371     0.9932  cpu9: System %
         5      8.738          0       4.11      2.843  cpu9: User %
         5          0          0          0          0  cpu9: soft IRQ %
         5          0          0          0          0  cpu: Guest %
         5      1.609          0     0.3735     0.6193  cpu: I/O Wait %
         5          0          0          0          0  cpu: IRQ %
         5      95.67      89.45      93.34      2.118  cpu: Idle %
         5          0          0          0          0  cpu: Nice %
         5          0          0          0          0  cpu: Steal %
         5      3.516      1.089      2.228     0.9735  cpu: System %
         5      7.031      1.759       4.03       1.77  cpu: User %
         5     0.1227          0    0.02997    0.04756  cpu: soft IRQ %
         5          0          0          0          0  docker0:rx:bytes
         5          0          0          0          0  docker0:rx:compressed
         5          0          0          0          0  docker0:rx:drops
         5          0          0          0          0  docker0:rx:errors
         5          0          0          0          0  docker0:rx:fifo
         5          0          0          0          0  docker0:rx:frames
         5          0          0          0          0  docker0:rx:multicast
         5          0          0          0          0  docker0:rx:packets
         5          0          0          0          0  docker0:tx:bytes
         5          0          0          0          0  docker0:tx:carrier
         5          0          0          0          0  docker0:tx:collisions
         5          0          0          0          0  docker0:tx:compressed
         5          0          0          0          0  docker0:tx:drops
         5          0          0          0          0  docker0:tx:errors
         5          0          0          0          0  docker0:tx:fifo
         5          0          0          0          0  docker0:tx:packets
         5  2.674E+06       6000  5.896E+05  1.044E+06  eno1:rx:bytes
         5          0          0          0          0  eno1:rx:compressed
         5          0          0          0          0  eno1:rx:drops
         5          0          0          0          0  eno1:rx:errors
         5          0          0          0          0  eno1:rx:fifo
         5          0          0          0          0  eno1:rx:frames
         5          0          0          0          0  eno1:rx:multicast
         5   1.46E+04        100       3260       5680  eno1:rx:packets
         5  3.229E+06          0  7.372E+05   1.25E+06  eno1:tx:bytes
         5          0          0          0          0  eno1:tx:carrier
         5          0          0          0          0  eno1:tx:collisions
         5          0          0          0          0  eno1:tx:compressed
         5          0          0          0          0  eno1:tx:drops
         5          0          0          0          0  eno1:tx:errors
         5          0          0          0          0  eno1:tx:fifo
         5   1.65E+04          0       3760       6391  eno1:tx:packets
         5  4.374E+05    2.4E+04  3.164E+05  1.517E+05  eno2:rx:bytes
         5          0          0          0          0  eno2:rx:compressed
         5          0          0          0          0  eno2:rx:drops
         5          0          0          0          0  eno2:rx:errors
         5          0          0          0          0  eno2:rx:fifo
         5          0          0          0          0  eno2:rx:frames
         5        300          0        120        147  eno2:rx:multicast
         5       6400        400       4500       2116  eno2:rx:packets
         5  7.538E+05          0  4.682E+05   2.61E+05  eno2:tx:bytes
         5          0          0          0          0  eno2:tx:carrier
         5          0          0          0          0  eno2:tx:collisions
         5          0          0          0          0  eno2:tx:compressed
         5          0          0          0          0  eno2:tx:drops
         5          0          0          0          0  eno2:tx:errors
         5          0          0          0          0  eno2:tx:fifo
         5       4300          0       2760       1451  eno2:tx:packets
         5          0          0          0          0  ib0:rx:bytes
         5          0          0          0          0  ib0:rx:compressed
         5          0          0          0          0  ib0:rx:drops
         5          0          0          0          0  ib0:rx:errors
         5          0          0          0          0  ib0:rx:fifo
         5          0          0          0          0  ib0:rx:frames
         5          0          0          0          0  ib0:rx:multicast
         5          0          0          0          0  ib0:rx:packets
         5          0          0          0          0  ib0:tx:bytes
         5          0          0          0          0  ib0:tx:carrier
         5          0          0          0          0  ib0:tx:collisions
         5          0          0          0          0  ib0:tx:compressed
         5          0          0          0          0  ib0:tx:drops
         5          0          0          0          0  ib0:tx:errors
         5          0          0          0          0  ib0:tx:fifo
         5          0          0          0          0  ib0:tx:packets
         5          0          0          0          0  io:cancelled_write_bytes
         5  3.393E+08  1.683E+06  7.963E+07  1.314E+08  io:rchar
         5          0          0          0          0  io:read_bytes
         5   3.23E+04   1.57E+04  2.072E+04       5899  io:syscr
         5   1.36E+04          0       4760       4621  io:syscw
         5  4.629E+05          0  1.289E+05    1.7E+05  io:wchar
         5          0          0          0          0  io:write_bytes
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 0.temp2_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0000.Core 0.temp2_crit_alarm
         5    5.7E+04    5.6E+04   5.66E+04      489.9  lm_sensors:::coretemp-isa-0000.Core 0.temp2_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 0.temp2_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 1.temp3_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0000.Core 1.temp3_crit_alarm
         5    5.9E+04    5.7E+04   5.78E+04      748.3  lm_sensors:::coretemp-isa-0000.Core 1.temp3_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 1.temp3_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 10.temp12_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0000.Core 10.temp12_crit_alarm
         5    6.1E+04    5.8E+04   5.96E+04       1020  lm_sensors:::coretemp-isa-0000.Core 10.temp12_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 10.temp12_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 11.temp13_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0000.Core 11.temp13_crit_alarm
         5    5.9E+04    5.7E+04   5.84E+04        800  lm_sensors:::coretemp-isa-0000.Core 11.temp13_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 11.temp13_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 16.temp18_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0000.Core 16.temp18_crit_alarm
         5      6E+04    5.7E+04   5.86E+04       1020  lm_sensors:::coretemp-isa-0000.Core 16.temp18_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 16.temp18_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 17.temp19_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0000.Core 17.temp19_crit_alarm
         5      6E+04    5.8E+04   5.88E+04      748.3  lm_sensors:::coretemp-isa-0000.Core 17.temp19_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 17.temp19_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 18.temp20_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0000.Core 18.temp20_crit_alarm
         5    5.9E+04    5.7E+04   5.78E+04      748.3  lm_sensors:::coretemp-isa-0000.Core 18.temp20_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 18.temp20_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 19.temp21_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0000.Core 19.temp21_crit_alarm
         5    5.8E+04    5.6E+04   5.74E+04        800  lm_sensors:::coretemp-isa-0000.Core 19.temp21_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 19.temp21_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 2.temp4_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0000.Core 2.temp4_crit_alarm
         5    5.9E+04    5.8E+04   5.86E+04      489.9  lm_sensors:::coretemp-isa-0000.Core 2.temp4_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 2.temp4_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 20.temp22_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0000.Core 20.temp22_crit_alarm
         5    5.7E+04    5.6E+04   5.62E+04        400  lm_sensors:::coretemp-isa-0000.Core 20.temp22_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 20.temp22_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 24.temp26_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0000.Core 24.temp26_crit_alarm
         5    6.4E+04    5.8E+04    6.1E+04       2280  lm_sensors:::coretemp-isa-0000.Core 24.temp26_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 24.temp26_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 25.temp27_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0000.Core 25.temp27_crit_alarm
         5    5.9E+04    5.8E+04   5.86E+04      489.9  lm_sensors:::coretemp-isa-0000.Core 25.temp27_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 25.temp27_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 26.temp28_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0000.Core 26.temp28_crit_alarm
         5    5.9E+04    5.7E+04   5.78E+04      748.3  lm_sensors:::coretemp-isa-0000.Core 26.temp28_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 26.temp28_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 27.temp29_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0000.Core 27.temp29_crit_alarm
         5    5.7E+04    5.7E+04    5.7E+04          0  lm_sensors:::coretemp-isa-0000.Core 27.temp29_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 27.temp29_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 3.temp5_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0000.Core 3.temp5_crit_alarm
         5      6E+04    5.7E+04   5.86E+04       1020  lm_sensors:::coretemp-isa-0000.Core 3.temp5_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 3.temp5_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 4.temp6_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0000.Core 4.temp6_crit_alarm
         5    5.8E+04    5.7E+04   5.74E+04      489.9  lm_sensors:::coretemp-isa-0000.Core 4.temp6_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 4.temp6_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 8.temp10_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0000.Core 8.temp10_crit_alarm
         5    5.9E+04    5.7E+04   5.76E+04        800  lm_sensors:::coretemp-isa-0000.Core 8.temp10_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 8.temp10_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 9.temp11_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0000.Core 9.temp11_crit_alarm
         5    5.9E+04    5.8E+04   5.82E+04        400  lm_sensors:::coretemp-isa-0000.Core 9.temp11_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0000.Core 9.temp11_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0000.Physical id 0.temp1_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0000.Physical id 0.temp1_crit_alarm
         5    6.5E+04    6.4E+04   6.42E+04        400  lm_sensors:::coretemp-isa-0000.Physical id 0.temp1_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0000.Physical id 0.temp1_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 0.temp2_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0001.Core 0.temp2_crit_alarm
         5    6.1E+04    5.9E+04      6E+04      632.5  lm_sensors:::coretemp-isa-0001.Core 0.temp2_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 0.temp2_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 1.temp3_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0001.Core 1.temp3_crit_alarm
         5    6.4E+04      6E+04   6.16E+04       1356  lm_sensors:::coretemp-isa-0001.Core 1.temp3_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 1.temp3_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 10.temp12_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0001.Core 10.temp12_crit_alarm
         5    6.3E+04    6.1E+04    6.2E+04      632.5  lm_sensors:::coretemp-isa-0001.Core 10.temp12_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 10.temp12_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 11.temp13_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0001.Core 11.temp13_crit_alarm
         5    6.1E+04      6E+04   6.06E+04      489.9  lm_sensors:::coretemp-isa-0001.Core 11.temp13_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 11.temp13_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 16.temp18_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0001.Core 16.temp18_crit_alarm
         5    6.2E+04    5.9E+04   6.06E+04       1020  lm_sensors:::coretemp-isa-0001.Core 16.temp18_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 16.temp18_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 17.temp19_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0001.Core 17.temp19_crit_alarm
         5    6.1E+04      6E+04   6.02E+04        400  lm_sensors:::coretemp-isa-0001.Core 17.temp19_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 17.temp19_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 18.temp20_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0001.Core 18.temp20_crit_alarm
         5      6E+04    5.9E+04   5.96E+04      489.9  lm_sensors:::coretemp-isa-0001.Core 18.temp20_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 18.temp20_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 19.temp21_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0001.Core 19.temp21_crit_alarm
         5      6E+04    5.9E+04   5.94E+04      489.9  lm_sensors:::coretemp-isa-0001.Core 19.temp21_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 19.temp21_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 2.temp4_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0001.Core 2.temp4_crit_alarm
         5    6.3E+04      6E+04    6.1E+04       1265  lm_sensors:::coretemp-isa-0001.Core 2.temp4_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 2.temp4_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 20.temp22_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0001.Core 20.temp22_crit_alarm
         5    6.1E+04      6E+04   6.02E+04        400  lm_sensors:::coretemp-isa-0001.Core 20.temp22_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 20.temp22_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 24.temp26_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0001.Core 24.temp26_crit_alarm
         5    6.1E+04      6E+04   6.06E+04      489.9  lm_sensors:::coretemp-isa-0001.Core 24.temp26_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 24.temp26_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 25.temp27_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0001.Core 25.temp27_crit_alarm
         5    6.1E+04      6E+04   6.02E+04        400  lm_sensors:::coretemp-isa-0001.Core 25.temp27_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 25.temp27_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 26.temp28_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0001.Core 26.temp28_crit_alarm
         5    6.1E+04      6E+04   6.02E+04        400  lm_sensors:::coretemp-isa-0001.Core 26.temp28_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 26.temp28_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 27.temp29_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0001.Core 27.temp29_crit_alarm
         5    6.1E+04      6E+04   6.04E+04      489.9  lm_sensors:::coretemp-isa-0001.Core 27.temp29_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 27.temp29_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 3.temp5_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0001.Core 3.temp5_crit_alarm
         5    6.1E+04      6E+04   6.06E+04      489.9  lm_sensors:::coretemp-isa-0001.Core 3.temp5_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 3.temp5_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 4.temp6_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0001.Core 4.temp6_crit_alarm
         5    6.1E+04      6E+04   6.02E+04        400  lm_sensors:::coretemp-isa-0001.Core 4.temp6_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 4.temp6_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 8.temp10_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0001.Core 8.temp10_crit_alarm
         5    6.1E+04      6E+04   6.04E+04      489.9  lm_sensors:::coretemp-isa-0001.Core 8.temp10_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 8.temp10_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 9.temp11_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0001.Core 9.temp11_crit_alarm
         5    6.2E+04    6.1E+04   6.18E+04        400  lm_sensors:::coretemp-isa-0001.Core 9.temp11_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0001.Core 9.temp11_max
         5    9.8E+04    9.8E+04    9.8E+04          0  lm_sensors:::coretemp-isa-0001.Physical id 1.temp1_crit
         5          0          0          0          0  lm_sensors:::coretemp-isa-0001.Physical id 1.temp1_crit_alarm
         5    6.7E+04    6.6E+04   6.62E+04        400  lm_sensors:::coretemp-isa-0001.Physical id 1.temp1_input
         5    8.8E+04    8.8E+04    8.8E+04          0  lm_sensors:::coretemp-isa-0001.Physical id 1.temp1_max
         5   2.56E+05   2.07E+05   2.31E+05  1.552E+04  lm_sensors:::power_meter-acpi-0.power1.power1_average
         5       1000       1000       1000          0  lm_sensors:::power_meter-acpi-0.power1.power1_average_interval
         5      1E+04          0       4000       4899  lo:rx:bytes
         5          0          0          0          0  lo:rx:compressed
         5          0          0          0          0  lo:rx:drops
         5          0          0          0          0  lo:rx:errors
         5          0          0          0          0  lo:rx:fifo
         5          0          0          0          0  lo:rx:frames
         5          0          0          0          0  lo:rx:multicast
         5        200          0         80      97.98  lo:rx:packets
         5      1E+04          0       4000       4899  lo:tx:bytes
         5          0          0          0          0  lo:tx:carrier
         5          0          0          0          0  lo:tx:collisions
         5          0          0          0          0  lo:tx:compressed
         5          0          0          0          0  lo:tx:drops
         5          0          0          0          0  lo:tx:errors
         5          0          0          0          0  lo:tx:fifo
         5        200          0         80      97.98  lo:tx:packets
         5  4.338E+04  4.297E+04  4.307E+04      156.4  meminfo:Active (MB)
         5  3.086E+04  3.081E+04  3.083E+04      16.73  meminfo:Active(anon) (MB)
         5  1.252E+04  1.216E+04  1.223E+04      143.6  meminfo:Active(file) (MB)
         5      112.6      112.6      112.6  1.907E-06  meminfo:AnonHugePages (MB)
         5      697.1      654.2      672.6       16.4  meminfo:AnonPages (MB)
         5          0          0          0          0  meminfo:Bounce (kB)
         5       1344       1344       1344          0  meminfo:Buffers (kB)
         5  1.148E+05  1.144E+05  1.146E+05      170.6  meminfo:Cached (MB)
         5          0          0          0          0  meminfo:CmaFree (kB)
         5          0          0          0          0  meminfo:CmaTotal (kB)
         5      7E+04      7E+04      7E+04  0.0009766  meminfo:CommitLimit (MB)
         5  5.102E+04  5.081E+04   5.09E+04      86.29  meminfo:Committed_AS (MB)
         5       3146       3146       3146          0  meminfo:DirectMap1G (MB)
         5  1.004E+05  1.004E+05  1.004E+05          0  meminfo:DirectMap2M (MB)
         5  3.255E+04  3.255E+04  3.255E+04  0.0003453  meminfo:DirectMap4k (MB)
         5       1105      649.4      915.9      150.5  meminfo:Dirty (MB)
         5          0          0          0          0  meminfo:HardwareCorrupted (kB)
         5          0          0          0          0  meminfo:HugePages_Free
         5          0          0          0          0  meminfo:HugePages_Rsvd
         5          0          0          0          0  meminfo:HugePages_Surp
         5          0          0          0          0  meminfo:HugePages_Total
         5       2048       2048       2048          0  meminfo:Hugepagesize (kB)
         5  7.245E+04  7.205E+04   7.22E+04      136.3  meminfo:Inactive (MB)
         5  1.194E+04  1.194E+04  1.194E+04      1.819  meminfo:Inactive(anon) (MB)
         5   6.05E+04  6.011E+04  6.026E+04      134.9  meminfo:Inactive(file) (MB)
         5      24.91      24.24      24.44     0.2467  meminfo:KernelStack (MB)
         5      139.6      120.4      135.5      7.555  meminfo:Mapped (MB)
         5  8.526E+04  8.519E+04  8.523E+04       26.9  meminfo:MemAvailable (MB)
         5  1.146E+04  1.093E+04   1.12E+04        195  meminfo:MemFree (MB)
         5  1.316E+05  1.316E+05  1.316E+05          0  meminfo:MemTotal (MB)
         5          0          0          0          0  meminfo:Mlocked (kB)
         5          0          0          0          0  meminfo:NFS_Unstable (kB)
         5       31.7       30.7      31.25     0.4508  meminfo:PageTables (MB)
         5       2174       2159       2167      6.021  meminfo:SReclaimable (MB)
         5      942.3      911.3      919.6      11.48  meminfo:SUnreclaim (MB)
         5  4.209E+04  4.208E+04  4.209E+04      1.895  meminfo:Shmem (MB)
         5       3116       3070       3087      16.19  meminfo:Slab (MB)
         5      16.35      16.35      16.35          0  meminfo:SwapCached (MB)
         5         20         20         20          0  meminfo:SwapFree (kB)
         5       4194       4194       4194          0  meminfo:SwapTotal (MB)
         5          0          0          0          0  meminfo:Unevictable (kB)
         5  3.429E+07  3.429E+07  3.429E+07          0  meminfo:VmallocChunk (MB)
         5  3.436E+07  3.436E+07  3.436E+07          0  meminfo:VmallocTotal (MB)
         5      735.4      730.7      734.5      1.872  meminfo:VmallocUsed (MB)
         1      232.5      232.5      232.5          0  meminfo:Writeback (MB)
         4        192          0         48      83.14  meminfo:Writeback (kB)
         5          0          0          0          0  meminfo:WritebackTmp (kB)
         5          0          0          0          0  net:::docker0:rx:bytes
         5          0          0          0          0  net:::docker0:rx:compressed
         5          0          0          0          0  net:::docker0:rx:dropped
         5          0          0          0          0  net:::docker0:rx:errors
         5          0          0          0          0  net:::docker0:rx:fifo
         5          0          0          0          0  net:::docker0:rx:frame
         5          0          0          0          0  net:::docker0:rx:multicast
         5          0          0          0          0  net:::docker0:rx:packets
         5          0          0          0          0  net:::docker0:tx:bytes
         5          0          0          0          0  net:::docker0:tx:carrier
         5          0          0          0          0  net:::docker0:tx:colls
         5          0          0          0          0  net:::docker0:tx:compressed
         5          0          0          0          0  net:::docker0:tx:dropped
         5          0          0          0          0  net:::docker0:tx:errors
         5          0          0          0          0  net:::docker0:tx:fifo
         5          0          0          0          0  net:::docker0:tx:packets
         5  2.948E+04          0       7501  1.104E+04  net:::eno1:rx:bytes
         5          0          0          0          0  net:::eno1:rx:compressed
         5          0          0          0          0  net:::eno1:rx:dropped
         5          0          0          0          0  net:::eno1:rx:errors
         5          0          0          0          0  net:::eno1:rx:fifo
         5          0          0          0          0  net:::eno1:rx:frame
         5          0          0          0          0  net:::eno1:rx:multicast
         5        163          0       42.2      60.72  net:::eno1:rx:packets
         5  3.686E+04          0  1.011E+04  1.349E+04  net:::eno1:tx:bytes
         5          0          0          0          0  net:::eno1:tx:carrier
         5          0          0          0          0  net:::eno1:tx:colls
         5          0          0          0          0  net:::eno1:tx:compressed
         5          0          0          0          0  net:::eno1:tx:dropped
         5          0          0          0          0  net:::eno1:tx:errors
         5          0          0          0          0  net:::eno1:tx:fifo
         5        188          0       51.4      68.88  net:::eno1:tx:packets
         5  1.565E+04          0       8223       5519  net:::eno2:rx:bytes
         5          0          0          0          0  net:::eno2:rx:compressed
         5          0          0          0          0  net:::eno2:rx:dropped
         5          0          0          0          0  net:::eno2:rx:errors
         5          0          0          0          0  net:::eno2:rx:fifo
         5          0          0          0          0  net:::eno2:rx:frame
         5          6          0        2.4      2.245  net:::eno2:rx:multicast
         5        223          0      116.8      79.49  net:::eno2:rx:packets
         5  2.331E+04          0  1.211E+04       8245  net:::eno2:tx:bytes
         5          0          0          0          0  net:::eno2:tx:carrier
         5          0          0          0          0  net:::eno2:tx:colls
         5          0          0          0          0  net:::eno2:tx:compressed
         5          0          0          0          0  net:::eno2:tx:dropped
         5          0          0          0          0  net:::eno2:tx:errors
         5          0          0          0          0  net:::eno2:tx:fifo
         5        137          0         69      49.57  net:::eno2:tx:packets
         5          0          0          0          0  net:::ib0:rx:bytes
         5          0          0          0          0  net:::ib0:rx:compressed
         5          0          0          0          0  net:::ib0:rx:dropped
         5          0          0          0          0  net:::ib0:rx:errors
         5          0          0          0          0  net:::ib0:rx:fifo
         5          0          0          0          0  net:::ib0:rx:frame
         5          0          0          0          0  net:::ib0:rx:multicast
         5          0          0          0          0  net:::ib0:rx:packets
         5          0          0          0          0  net:::ib0:tx:bytes
         5          0          0          0          0  net:::ib0:tx:carrier
         5          0          0          0          0  net:::ib0:tx:colls
         5          0          0          0          0  net:::ib0:tx:compressed
         5          0          0          0          0  net:::ib0:tx:dropped
         5          0          0          0          0  net:::ib0:tx:errors
         5          0          0          0          0  net:::ib0:tx:fifo
         5          0          0          0          0  net:::ib0:tx:packets
         5        200          0        100      63.25  net:::lo:rx:bytes
         5          0          0          0          0  net:::lo:rx:compressed
         5          0          0          0          0  net:::lo:rx:dropped
         5          0          0          0          0  net:::lo:rx:errors
         5          0          0          0          0  net:::lo:rx:fifo
         5          0          0          0          0  net:::lo:rx:frame
         5          0          0          0          0  net:::lo:rx:multicast
         5          4          0          2      1.265  net:::lo:rx:packets
         5        200          0        100      63.25  net:::lo:tx:bytes
         5          0          0          0          0  net:::lo:tx:carrier
         5          0          0          0          0  net:::lo:tx:colls
         5          0          0          0          0  net:::lo:tx:compressed
         5          0          0          0          0  net:::lo:tx:dropped
         5          0          0          0          0  net:::lo:tx:errors
         5          0          0          0          0  net:::lo:tx:fifo
         5          4          0          2      1.265  net:::lo:tx:packets
         5          0          0          0          0  net:::vethee1a8f2:rx:bytes
         5          0          0          0          0  net:::vethee1a8f2:rx:compressed
         5          0          0          0          0  net:::vethee1a8f2:rx:dropped
         5          0          0          0          0  net:::vethee1a8f2:rx:errors
         5          0          0          0          0  net:::vethee1a8f2:rx:fifo
         5          0          0          0          0  net:::vethee1a8f2:rx:frame
         5          0          0          0          0  net:::vethee1a8f2:rx:multicast
         5          0          0          0          0  net:::vethee1a8f2:rx:packets
         5          0          0          0          0  net:::vethee1a8f2:tx:bytes
         5          0          0          0          0  net:::vethee1a8f2:tx:carrier
         5          0          0          0          0  net:::vethee1a8f2:tx:colls
         5          0          0          0          0  net:::vethee1a8f2:tx:compressed
         5          0          0          0          0  net:::vethee1a8f2:tx:dropped
         5          0          0          0          0  net:::vethee1a8f2:tx:errors
         5          0          0          0          0  net:::vethee1a8f2:tx:fifo
         5          0          0          0          0  net:::vethee1a8f2:tx:packets
         5          0          0          0          0  net:::virbr0-nic:rx:bytes
         5          0          0          0          0  net:::virbr0-nic:rx:compressed
         5          0          0          0          0  net:::virbr0-nic:rx:dropped
         5          0          0          0          0  net:::virbr0-nic:rx:errors
         5          0          0          0          0  net:::virbr0-nic:rx:fifo
         5          0          0          0          0  net:::virbr0-nic:rx:frame
         5          0          0          0          0  net:::virbr0-nic:rx:multicast
         5          0          0          0          0  net:::virbr0-nic:rx:packets
         5          0          0          0          0  net:::virbr0-nic:tx:bytes
         5          0          0          0          0  net:::virbr0-nic:tx:carrier
         5          0          0          0          0  net:::virbr0-nic:tx:colls
         5          0          0          0          0  net:::virbr0-nic:tx:compressed
         5          0          0          0          0  net:::virbr0-nic:tx:dropped
         5          0          0          0          0  net:::virbr0-nic:tx:errors
         5          0          0          0          0  net:::virbr0-nic:tx:fifo
         5          0          0          0          0  net:::virbr0-nic:tx:packets
         5          0          0          0          0  net:::virbr0:rx:bytes
         5          0          0          0          0  net:::virbr0:rx:compressed
         5          0          0          0          0  net:::virbr0:rx:dropped
         5          0          0          0          0  net:::virbr0:rx:errors
         5          0          0          0          0  net:::virbr0:rx:fifo
         5          0          0          0          0  net:::virbr0:rx:frame
         5          0          0          0          0  net:::virbr0:rx:multicast
         5          0          0          0          0  net:::virbr0:rx:packets
         5          0          0          0          0  net:::virbr0:tx:bytes
         5          0          0          0          0  net:::virbr0:tx:carrier
         5          0          0          0          0  net:::virbr0:tx:colls
         5          0          0          0          0  net:::virbr0:tx:compressed
         5          0          0          0          0  net:::virbr0:tx:dropped
         5          0          0          0          0  net:::virbr0:tx:errors
         5          0          0          0          0  net:::virbr0:tx:fifo
         5          0          0          0          0  net:::virbr0:tx:packets
         5  1.108E+07  1.108E+07  1.108E+07          0  nvml:::Quadro_GV100:device_0:allocated_memory
         5         46         44         45     0.8944  nvml:::Quadro_GV100:device_0:fan_speed
         5          6          0        1.2        2.4  nvml:::Quadro_GV100:device_0:gpu_utilization
         5       1132       1132       1132          0  nvml:::Quadro_GV100:device_0:graphics_clock
         5       1132       1132       1132          0  nvml:::Quadro_GV100:device_0:graphics_max_clock
         5        850        850        850          0  nvml:::Quadro_GV100:device_0:memory_clock
         5        850        850        850          0  nvml:::Quadro_GV100:device_0:memory_max_clock
         5          0          0          0          0  nvml:::Quadro_GV100:device_0:memory_utilization
         5      40.92      40.44      40.66      0.196  nvml:::Quadro_GV100:device_0:power (W)
         5        250        250        250          0  nvml:::Quadro_GV100:device_0:power_management_limit (W)
         5        250        250        250          0  nvml:::Quadro_GV100:device_0:power_management_limit_constraint_max (W)
         5        100        100        100          0  nvml:::Quadro_GV100:device_0:power_management_limit_constraint_min (W)
         5          0          0          0          0  nvml:::Quadro_GV100:device_0:pstate
         5       1132       1132       1132          0  nvml:::Quadro_GV100:device_0:sm_clock
         5       1132       1132       1132          0  nvml:::Quadro_GV100:device_0:sm_max_clock
         5         55         54       54.8        0.4  nvml:::Quadro_GV100:device_0:temperature
         5  3.406E+10  3.406E+10  3.406E+10          0  nvml:::Quadro_GV100:device_0:total_memory
         5  3.404E+10  3.404E+10  3.404E+10          0  nvml:::Quadro_GV100:device_0:unallocated_memory
         5  1.258E+06  1.207E+06  1.248E+06  2.023E+04  program size (kB)
         4      51.59      37.44      47.11      5.778  rapl::RAPL_ENERGY_PKG (CPU Socket Power in Watts)
         5  1.301E+04       6803  1.149E+04       2400  resident set size (kB)
         5       4042       2081       3437      793.5  resident shared pages
         5          0          0          0          0  vethee1a8f2:rx:bytes
         5          0          0          0          0  vethee1a8f2:rx:compressed
         5          0          0          0          0  vethee1a8f2:rx:drops
         5          0          0          0          0  vethee1a8f2:rx:errors
         5          0          0          0          0  vethee1a8f2:rx:fifo
         5          0          0          0          0  vethee1a8f2:rx:frames
         5          0          0          0          0  vethee1a8f2:rx:multicast
         5          0          0          0          0  vethee1a8f2:rx:packets
         5          0          0          0          0  vethee1a8f2:tx:bytes
         5          0          0          0          0  vethee1a8f2:tx:carrier
         5          0          0          0          0  vethee1a8f2:tx:collisions
         5          0          0          0          0  vethee1a8f2:tx:compressed
         5          0          0          0          0  vethee1a8f2:tx:drops
         5          0          0          0          0  vethee1a8f2:tx:errors
         5          0          0          0          0  vethee1a8f2:tx:fifo
         5          0          0          0          0  vethee1a8f2:tx:packets
         5          0          0          0          0  virbr0-nic:rx:bytes
         5          0          0          0          0  virbr0-nic:rx:compressed
         5          0          0          0          0  virbr0-nic:rx:drops
         5          0          0          0          0  virbr0-nic:rx:errors
         5          0          0          0          0  virbr0-nic:rx:fifo
         5          0          0          0          0  virbr0-nic:rx:frames
         5          0          0          0          0  virbr0-nic:rx:multicast
         5          0          0          0          0  virbr0-nic:rx:packets
         5          0          0          0          0  virbr0-nic:tx:bytes
         5          0          0          0          0  virbr0-nic:tx:carrier
         5          0          0          0          0  virbr0-nic:tx:collisions
         5          0          0          0          0  virbr0-nic:tx:compressed
         5          0          0          0          0  virbr0-nic:tx:drops
         5          0          0          0          0  virbr0-nic:tx:errors
         5          0          0          0          0  virbr0-nic:tx:fifo
         5          0          0          0          0  virbr0-nic:tx:packets
         5          0          0          0          0  virbr0:rx:bytes
         5          0          0          0          0  virbr0:rx:compressed
         5          0          0          0          0  virbr0:rx:drops
         5          0          0          0          0  virbr0:rx:errors
         5          0          0          0          0  virbr0:rx:fifo
         5          0          0          0          0  virbr0:rx:frames
         5          0          0          0          0  virbr0:rx:multicast
         5          0          0          0          0  virbr0:rx:packets
         5          0          0          0          0  virbr0:tx:bytes
         5          0          0          0          0  virbr0:tx:carrier
         5          0          0          0          0  virbr0:tx:collisions
         5          0          0          0          0  virbr0:tx:compressed
         5          0          0          0          0  virbr0:tx:drops
         5          0          0          0          0  virbr0:tx:errors
         5          0          0          0          0  virbr0:tx:fifo
         5          0          0          0          0  virbr0:tx:packets
---------------------------------------------------------------------------------------
```