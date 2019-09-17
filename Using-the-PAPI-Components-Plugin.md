# Overview

TAU includes a plugin for performing asynchronous, periodic measurement of hardware and Operating System metrics in order to measure the utilization of the machine.  This page gives an overview of how to install and use this functionality on Summit, a POWER9 system at ORNL.

This plugin will use whatever components have been configured with PAPI (see https://icl.cs.utk.edu/papi/docs/d3/d76/group__papi__components.html for details and examples).  On Summit, the interesting components are lmsensors, nvml and net.  Regardless of whether PAPI is even configured with TAU, the plugin will also read from various /proc virtual files, including (but not limited to) `/proc/stat`, `/proc/net/dev`, `/proc/self/io`, `/proc/meminfo`, `/proc/self/statm`.  Support for these might be migrated into PAPI in the near future.

## Installation

## Usage

## Filtering

## Example output