(This page is under construction).

Installation:

Raijin has most of the software we'd want already installed, as modules:

    module load intel-cc/17.0.1.132
    module load intel-mpi/2017.0.098
    module load vtk/6.3.0
    module load cmake/3.6.2

Queues:
Each node is usually 16 threads.

normal: largest number of requestable CPUs.  Processor-hours cost 1 credit each.
express: shorter queue.  Processor-hours cost 3 credits each.
copyq: the only queue that has internet access.  Restricted to 1 CPU and walltime <= 10 hours.  1 credit per processor-hour.

There are other specialized queues; see https://opus.nci.org.au/display/Help/Raijin+User+Guide

The home directory has a tiny 2GB quota.  However, there is a shared drive under /short/ws55 with 72GB quota.  

The Petsc module lacks Hypre; Libmesh complains about this.  I'm currently trying to build a working installation.
I'll see if I can make a shared installation of Petsc/Anaconda etc.  I'll use the Intel compilers; They're probably a bit faster since the CPUs are Sandy Bridge/Broadwell-E.